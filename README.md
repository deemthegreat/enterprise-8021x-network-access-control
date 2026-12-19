# From Unauthorized to Authorized — IEEE 802.1X Network Access Control

**Deploying IEEE 802.1X wired network access control on enterprise switching hardware**

December 18, 2026 • Public portfolio edition

```mermaid
flowchart TD
    G["Existing gateway"] --- C["Cisco SG220-50 · Layer 2"]
    C --- U["Ubuntu · FreeRADIUS"]
    C --- D["Dell PowerConnect 6248 · Authenticator"]
    D --- T["ThinkPad · management / TFTP"]
    D ---|802.1X · g7| F["Fedora · supplicant"]
    D ---|802.1X · g8| B["Debian · supplicant"]
    D -.->|RADIUS UDP 1812| U
```

> **Key finding:** Outcome: Fedora and Debian independently authenticated through the Dell switch against FreeRADIUS. Both protected ports were shown as Automode / Authorized in the switch CLI and management interface.

This case study follows an initially small side lab through an extended troubleshooting incident, a controlled firmware migration, and a second-client rollout. It includes the command sequence, observed failures, recovery actions, and final proof. The lab used physical switches rather than a simulated topology.

**Publication note:** All network addresses and sensitive identifiers have been replaced with documentation examples or role placeholders. All 33 source images are represented by cropped or irreversibly redacted PNG excerpts. This is a technical case study, not a complete production configuration export.

## Contents

- [Design and baseline](#01--design-and-baseline)
- [Initial deployment](#02--initial-deployment)
- [First attempt, recovery and trust](#03--first-attempt-recovery-and-trust)
- [The investigation](#04--the-investigation)
- [Firmware change management](#05--firmware-change-management)
- [Successful rollout](#06--successful-rollout)
- [Management and graphical verification](#07--management-and-graphical-verification)
- [Closeout](#08--closeout)
- [Appendices](#appendices)
- [Final reflection](#final-reflection)
- [All 33 exhibits](docs/evidence-index.md)

## The investigation at a glance

| Chapter | What happened |
| --- | --- |
| 01 \| Scope and baseline | Inventory, addressing, authentication path and isolation |
| 02 \| Initial deployment | FreeRADIUS, Dell AAA, safe port selection |
| 03 \| First failure | Fedora profile, timeouts, LAN recovery, CA rebuild |
| 04 \| Diagnostic investigation | Firewall, EAP transactions, packet evidence, shared-key precedence, service conflict |
| 05 \| Change management | Firmware download, backup, TFTP, bootcode and validation |
| 06 \| Successful rollout | Fedora success and Debian replication |
| 07 \| Management visibility | Clock synchronization, certificates, legacy TLS, graphical evidence |
| 08 \| Closeout | Acceptance matrix, root cause, residual risks and public audit |

#### How to read the commands

Commands are grouped by machine and workflow. Repeated checks and repeated unsuccessful retries are consolidated. Terminal outputs are normalized excerpts, not unmodified transcripts. Exact private values and commands that would expose secrets or weaken management security are replaced with placeholders or described instead. Some commands and clicks were consolidated where repeated; not every mistyped command is reprinted. The screenshots maintain the real troubleshooting sequence.

Evidence labels distinguish an observed result from a proposed or recommended action. Do not copy the examples onto a different switch without validating firmware and syntax. The addresses from 192.0.2.0/24 are illustrative only; substitute authorized local values in a private deployment.

#### Source material

Private lab archive: full and cleaned session transcript (24,525 and 18,068 lines) and 33 original images. Dell firmware package and readme for PC6200 release 3.3.18.1 A43, and the included 3.x upgrade procedure were consulted during the lab. Original sensitive material is not included in this public edition.

## 01 — Design and baseline

### A small lab with a large purpose

I wanted a side project that required the features built into managed physical switching hardware and translated well into enterprise IT support and network engineering. IEEE 802.1X was selected because authentication affects the actual Ethernet access port rather than just a login to a server. The intended session was 3–6 hours, with the majority reserved for testing; in practice troubleshooting extended the deployment.

| Component | Purpose / illustrative address |
| --- | --- |
| Dell PowerConnect 6248 | Layer 3-capable switch; 802.1X authenticator; 192.0.2.23 |
| Cisco SG220-50 | Layer 2 upstream switch; connectivity for lab services; 192.0.2.22 |
| Lab gateway | Existing VLAN 1 gateway; 192.0.2.21 |
| Ubuntu server | FreeRADIUS 3.2.5; 192.0.2.31 |
| Fedora laptop | Wired supplicant, enp1s0; 192.0.2.32 |
| Debian 13 desktop | Second wired supplicant, ens33; 192.0.2.33 |
| Windows ThinkPad T480 | Administrative workstation and TFTP host; 192.0.2.50 |
| Other lab services | Remain on existing LAN; no configuration changes |

#### Architecture and scope



Existing VLAN 1 and the IPv4 /24 subnet were retained. No new routing, VLAN segmentation, or authentication of the upstream link was required. The project was limited to two physically connected access ports. Management and the upstream path remained available during testing.

### What 802.1X actually controls

The Dell switch is the authenticator, not the RADIUS server. Fedora and Debian are supplicants. Ubuntu is the authentication server. Initially a controlled access port blocks ordinary network traffic; the supplicant can exchange EAP over LAN (EAPOL). The switch forwards the EAP conversation to the authentication server through RADIUS.

| Stage | Expected exchange |
| --- | --- |
| 1. Link up | Ethernet carrier is up; controlled port is not yet authorized. |
| 2. Identity | Supplicant and switch exchange EAPOL / EAP identity. |
| 3. RADIUS | Dell sends Access-Request to Ubuntu UDP 1812; server returns Access-Challenge messages. |
| 4. PEAP tunnel | Endpoint validates server certificate; TLS protects the inner MSCHAPv2 exchange. |
| 5. Decision | Server sends Access-Accept or Access-Reject. Switch opens only an accepted controlled port. |
| 6. Data plane | The existing IPv4 address, gateway, DNS and application connectivity are available. |

> **Key finding:** Proof standard: physical link Up is not enough. A successful local radtest is not enough. The meaningful result is an actual test port with Admin Mode auto and Oper Mode Authorized, plus the authenticated-users table.

#### Pre-change checks and constraints

**Dell CLI (privileged exec)**

```text
show version
show boot-version
show switch
show interfaces status
show dot1x
show radius-servers
show bridge address-table
```

Firmware and boot image were originally 3.2.1.3. Dell management was reachable. The uplink used 1/g1, ThinkPad 1/g3, and Fedora 1/g7 once connected. Each active management/uplink path was kept out of the test scope. Port 1/g7 linked at 100 Mb/s; the physical link was functional even when authorization failed.

## 02 — Initial deployment

### Building the RADIUS service

Ubuntu was the central authentication host. I installed FreeRADIUS and the client utilities, then defined one NAS (the Dell) and one disposable lab identity. The RADIUS shared secret authenticates NAS-to-server messages; it is not the endpoint account password.

**Ubuntu**

```bash
sudo apt update
sudo apt install -y freeradius freeradius-utils
sudo nano /etc/freeradius/3.0/clients.conf
sudo nano /etc/freeradius/3.0/mods-config/files/authorize
```

**Illustrative file entries; use distinct randomly generated values privately**

```text
client access-switch {
    ipaddr = 192.0.2.23
    secret = <RADIUS_SHARED_SECRET>
    shortname = access-switch
    require_message_authenticator = yes
}

<LAB_IDENTITY> Cleartext-Password := "<LAB_ACCOUNT_PASSWORD>"
```

The files module supplied the test identity for the local lab. The identity password was intentionally not exported. The RADIUS client IP had to match the actual source address of the Dell. Message-Authenticator checks remained enabled.

**Validation (placeholder values must not be pasted as literals)**

```bash
sudo freeradius -XC
sudo systemctl restart freeradius
sudo systemctl is-active freeradius
sudo ss -lunp | grep ":1812"
radtest <LAB_IDENTITY> <LAB_ACCOUNT_PASSWORD> 127.0.0.1 0 <LOCAL_TEST_SECRET>
```

> **Key finding:** Observed: Access-Accept returned from localhost. The account and basic RADIUS PAP test worked. This did not validate EAPOL, PEAP, certificate validation, the Dell shared key or a physical port decision.

The authentication server remained on the upstream LAN. RADIUS accounting on UDP 1813 was not configured for the side lab.

### Enabling the Dell authenticator

The switch initially displayed global dot1x Administrative Mode Disabled. Most ports were force-authorized, while the intended test interface was auto. Before enabling global authentication, every non-test link was checked to avoid an accidental lab-wide lockout; the four expansion interfaces were corrected to the baseline state.

**Dell CLI: isolate the test interface**

```text
configure
interface ethernet 1/g7
dot1x port-control auto
exit
exit
show dot1x
```

During the actual configuration, the baseline was applied to other interfaces, including individually checking the four expansion interfaces. The repetitive non-test interface statements are omitted from the public export to avoid publishing the full port access policy. The safe rollback for the one test port is shown in Chapter 3.

**Dell CLI: RADIUS and global 802.1X**

```text
configure
radius-server key "<RADIUS_SHARED_SECRET>"
radius-server host auth 192.0.2.31
name "Default-RADIUS-Server"
exit
aaa authentication dot1x default radius
dot1x system-auth-control
exit
show radius-servers
show dot1x ethernet 1/g7
```

| Check | Observed immediately after enabling |
| --- | --- |
| Global administrative mode | Enabled |
| RADIUS server | Authentication server, UDP 1812 |
| Test interface 1/g7 | auto / Unauthorized |
| Existing connected paths | Stayed authorized; management remained reachable |

The initial server settings were global timeout 15 seconds, retransmits 3; there was no accounting server. The Unauthorized state before successful endpoint authentication was expected, not a cable failure.

## 03 — First attempt, recovery and trust

### Fedora: the first locked door

Fedora had NetworkManager and a wired connection. I cloned the ordinary profile rather than changing the IP addressing scheme. The 802.1X profile used PEAP, MSCHAPv2 and the test identity. The initial certificate was the server self-signed snakeoil certificate; that later became a separate troubleshooting item.

**Fedora local console; enter the endpoint password interactively**

```bash
nmcli device status
nmcli connection show
sudo nmcli connection clone "Wired connection 1" "8021X-LAB"
sudo nmcli connection modify "8021X-LAB" \
  802-1x.eap peap 802-1x.identity "<LAB_IDENTITY>" \
  802-1x.phase2-auth mschapv2 \
  802-1x.ca-cert /etc/pki/tls/certs/radius-server.pem \
  802-1x.domain-suffix-match "<RADIUS_SERVER_NAME>"
sudo nmcli --ask connection up "8021X-LAB"
```

Activating the connection repeatedly produced timeout or secrets-required errors. The link was up, yet the port remained Unauthorized. Dell showed Authenticator PAE Connecting or Held and backend Idle. The Fedora UI could display an incorrect-password message, even though that alone did not establish a bad credential.

![Exhibit 001: Baseline: NetworkManager shows the ordinary wired Ethernet connection active; addresses and profile IDs removed.](images/001.png)

*Exhibit 001 — Baseline: NetworkManager shows the ordinary wired Ethernet connection active; addresses and profile IDs removed.*

![Exhibit 002: First graphical authentication dialog for the lab profile; the password input is empty.](images/002.png)

*Exhibit 002 — First graphical authentication dialog for the lab profile; the password input is empty.*

![Exhibit 003: The wired interface waits for authentication, then loses connectivity; combined crops from the same photograph.](images/003.png)

*Exhibit 003 — The wired interface waits for authentication, then loses connectivity; combined crops from the same photograph.*

![Exhibit 004: A repeated attempt still shows connecting (need authentication).](images/004.png)

*Exhibit 004 — A repeated attempt still shows connecting (need authentication).*

**Switch and Fedora diagnostic checks**

```bash
show interfaces status
show dot1x ethernet 1/g7
sudo journalctl -u NetworkManager -b --no-pager -n 150 | \
  grep -Ei "802.1x|eap|tls|certificate|supplicant|failed|error"
```

#### Interpretation

Physical connectivity, client identity, certificates, backend reachability and EAP session establishment all needed separate verification rather than repeatedly changing the password.

### Restore connectivity before investigating

While the controlled port was unauthorized, ordinary Ethernet traffic and SSH to Fedora were unavailable. I temporarily relaxed only the test port using an independent administrative session, then restored a non-802.1X profile. This was an explicit rollback, not the final authentication result. A recovery profile prevented the ordinary wired profile from accidentally competing with the lab profile.

**Dell rollback only, during controlled maintenance**

```text
configure
interface ethernet 1/g7
dot1x port-control force-authorized
exit
exit
show dot1x ethernet 1/g7
```

**Fedora console: recovery profile; actual addresses omitted**

```bash
sudo nmcli connection add type ethernet ifname enp1s0 \
  con-name LAN-RECOVERY ipv4.method manual \
  ipv4.addresses 192.0.2.32/24 ipv4.gateway 192.0.2.21 \
  ipv4.dns "<AUTHORIZED_DNS>" connection.autoconnect no
sudo nmcli connection up "LAN-RECOVERY"
ip -br addr
ip route
ping -c 4 192.0.2.31
```

The initial multiline command had formatting/property errors. I re-entered the command cleanly and confirmed activation and successful ping. The switch stayed accessible when Fedora lost authentication because management was on the ThinkPad. This recovery pattern was reused during later retries. The following exhibits retain the original error and recovery evidence.

![Exhibit 005: Early recovery command syntax errors, including invalid setting/property names; live network operands excluded.](images/005.png)

*Exhibit 005 — Early recovery command syntax errors, including invalid setting/property names; live network operands excluded.*

![Exhibit 006: Recovery profile successfully activated and ping returned zero packet loss; separate excerpts from the same source.](images/006.png)

*Exhibit 006 — Recovery profile successfully activated and ping returned zero packet loss; separate excerpts from the same source.*

![Exhibit 007: Original secrets-required error excerpt; interactive prompts and identifiers removed.](images/007.png)

*Exhibit 007 — Original secrets-required error excerpt; interactive prompts and identifiers removed.*

#### A disciplined retry loop

1. Confirm server active and capture ready. 2. Set only the test port to auto. 3. Start the saved lab profile locally with an interactive credential prompt. 4. Record the port and server state. 5. If it fails, return the test port to the maintenance state and activate LAN-RECOVERY.

> **Key finding:** Recovery proved that the physical link and ordinary IP path worked. Force Authorized is not proof of 802.1X and must not be left as an unintended access bypass.

### Replacing an unsuitable certificate

The original server certificate had a self-issued subject/issuer, DNS SAN and Basic Constraints CA:FALSE. It was not a dedicated CA for validating a PEAP server certificate. I replaced it with a small private lab PKI: one CA certificate and a separate server certificate with serverAuth EKU and a DNS SAN. Only the public CA certificate was distributed to endpoints.

**Initial certificate inspection**

```bash
openssl x509 -in /etc/ssl/certs/ssl-cert-snakeoil.pem \
  -noout -subject -issuer -ext subjectAltName
openssl x509 -in /etc/pki/tls/certs/radius-server.pem -noout -text | \
  grep -A3 -E "Basic Constraints|Extended Key Usage|Key Usage"
```

**Sanitized OpenSSL sequence; CA private key remains restricted**

```bash
sudo -i
DIR=/etc/freeradius/3.0/certs/8021x-lab
install -d -m 750 "$DIR"
openssl req -x509 -newkey rsa:3072 -sha256 -nodes \
  -days 365 -keyout "$DIR/ca.key" -out "$DIR/ca.pem" \
  -subj "/CN=Lab NAC CA" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
openssl req -new -newkey rsa:3072 -sha256 -nodes \
  -keyout "$DIR/server.key" -out "$DIR/server.csr" \
  -subj "/CN=<RADIUS_SERVER_NAME>"
```

The server certificate extension file specified CA:FALSE, digitalSignature/keyEncipherment, serverAuth, and the server DNS SAN. The CSR was signed by the CA. The FreeRADIUS EAP TLS configuration was updated to reference the new server certificate, restricted server key, and CA, with privileges limited to the service where needed.

**Ubuntu; extension file is described above**

```bash
openssl x509 -req -in "$DIR/server.csr" -CA "$DIR/ca.pem" \
  -CAkey "$DIR/ca.key" -CAcreateserial -days 365 -sha256 \
  -extfile "$DIR/server.ext" -out "$DIR/server.pem"
openssl verify -CAfile "$DIR/ca.pem" "$DIR/server.pem"
freeradius -XC
systemctl restart freeradius
systemctl is-active freeradius
```

> **Key finding:** Observed: server certificate verification returned OK and FreeRADIUS was active. This resolved the trust configuration issue, but not the entire authentication failure.

### Getting the public CA onto the endpoint

The first SCP attempt on Fedora targeted the protected FreeRADIUS directory directly and returned No such file or directory from the unprivileged remote account. It was a file-access problem, not a missing server certificate. I exported only the public CA into a temporary readable file; the private CA and server material stayed on Ubuntu.

**Ubuntu**

```bash
sudo install -m 644 \
  /etc/freeradius/3.0/certs/8021x-lab/ca.pem /tmp/8021x-ca.pem
openssl x509 -in /tmp/8021x-ca.pem -noout -subject -ext basicConstraints
```

**Fedora**

```bash
scp <AUTHORIZED_USER>@192.0.2.31:/tmp/8021x-ca.pem /tmp/8021x-ca.pem
sudo install -m 644 /tmp/8021x-ca.pem /etc/pki/tls/certs/8021x-ca.pem
sudo nmcli connection modify "8021X-LAB" \
  802-1x.ca-cert /etc/pki/tls/certs/8021x-ca.pem \
  802-1x.domain-suffix-match "<RADIUS_SERVER_NAME>" \
  802-1x.system-ca-certs no
openssl x509 -in /etc/pki/tls/certs/8021x-ca.pem \
  -noout -subject -issuer -dates -ext basicConstraints
nmcli -f 802-1x.ca-cert,802-1x.domain-suffix-match \
  connection show "8021X-LAB"
```

The CA was confirmed CA:TRUE and the profile pointed to the copied CA and intended server domain. The CA had a one-year validity period. A further execution with the test port in auto still timed out; the switch entered Held.

#### What I learned

Certificate authentication is not equivalent to user authentication. The certificate chain and server identity establish trust before PEAP can carry the inner password exchange. A trusted CA did not fix a stalled exchange between the switch and the RADIUS backend.

## 04 — The investigation

### Follow the packets, not the error dialog

The next suspect was the RADIUS path. The firewall needed an explicitly scoped exception for UDP authentication traffic from the switch, and the service had to actually listen. I added the narrow rule and started the daemon, then checked both the service and the listening sockets.

**Ubuntu**

```bash
sudo ufw allow from 192.0.2.23 to 192.0.2.31 port 1812 proto udp \
  comment "Lab switch RADIUS"
sudo systemctl start freeradius
sudo systemctl is-active freeradius
sudo ss -lunp | grep ":1812"
sudo ufw status | grep 1812
```

The RADIUS service was active and listening on UDP 1812, with the local inner-tunnel test port also present. On the Dell side, show radius-servers showed the configured server. Fedora still failed: the switch entered Authenticating / Response, then Held / Idle.

**Ubuntu; packet capture kept private**

```bash
sudo journalctl -u freeradius --since "15 minutes ago" --no-pager | tail -100
sudo tail -80 /var/log/freeradius/radius.log
sudo apt install tshark
sudo tshark -i <LAN_BRIDGE> -a duration:60 \
  -f "host 192.0.2.23 and udp port 1812" -w /tmp/lab-radius.pcapng
```

![Exhibit 008: An activation attempt timed out after 90 seconds; all surrounding credentials and identifiers removed.](images/008.png)

*Exhibit 008 — An activation attempt timed out after 90 seconds; all surrounding credentials and identifiers removed.*

![Exhibit 009: A subsequent activation reported that secrets were required but not provided.](images/009.png)

*Exhibit 009 — A subsequent activation reported that secrets were required but not provided.*

![Exhibit 010: NetworkManager records an association timeout, a request for new secrets and failure.](images/010.png)

*Exhibit 010 — NetworkManager records an association timeout, a request for new secrets and failure.*

![Exhibit 011: NetworkManager records PEAP, inner MSCHAPv2 and the CA path followed by another association timeout.](images/011.png)

*Exhibit 011 — NetworkManager records PEAP, inner MSCHAPv2 and the CA path followed by another association timeout.*

![Exhibit 012: wpa_supplicant indicates EAP authentication began, selected PEAP, and failed.](images/012.png)

*Exhibit 012 — wpa_supplicant indicates EAP authentication began, selected PEAP, and failed.*

![Exhibit 013: Repeated EAP start, proposed method, PEAP selection and authentication failure.](images/013.png)

*Exhibit 013 — Repeated EAP start, proposed method, PEAP selection and authentication failure.*

![Exhibit 014: Repeated EAP authentication failures; only the diagnostic-message column is retained.](images/014.png)

*Exhibit 014 — Repeated EAP authentication failures; only the diagnostic-message column is retained.*

![Exhibit 015: The wpa_supplicant service is active and running; process and invocation identifiers excluded.](images/015.png)

*Exhibit 015 — The wpa_supplicant service is active and running; process and invocation identifiers excluded.*

![Exhibit 016: NetworkManager again records the timeout, no available agent and activation failure.](images/016.png)

*Exhibit 016 — NetworkManager again records the timeout, no available agent and activation failure.*

The endpoint-side capture also independently verified EAPOL traffic on the physical interface. This preceded the server-side RADIUS capture. The recorded EAP packet exchange contained repeated requests and responses; no completed success was established in this capture.

**Fedora local console; original capture kept private**

```bash
sudo timeout 90 tcpdump -ni enp1s0 -s 0 -w /tmp/lab-eapol.pcap ether proto 0x888e
sudo tcpdump -nn -vv -r /tmp/lab-eapol.pcap
```

![Exhibit 017: EAPOL packet-capture excerpt: 21 packets captured, zero dropped by kernel; EAP request/response fragment types retained, identity and IDs excluded.](images/017.png)

*Exhibit 017 — EAPOL packet-capture excerpt: 21 packets captured, zero dropped by kernel; EAP request/response fragment types retained, identity and IDs excluded.*

![Exhibit 018: Wireshark package installation prompt. Non-root capture authorization was not required; keep least privilege.](images/018.png)

*Exhibit 018 — Wireshark package installation prompt. Non-root capture authorization was not required; keep least privilege.*

Packet capture isolated RADIUS on the server LAN interface. For public evidence, only RADIUS message types/counts are reproduced, not packet contents, identifiers, cryptographic fields or capture files.

### The PEAP exchange stalled

A bounded FreeRADIUS debug session captured the actual conversation. In debug mode it read the configuration and processed requests that reached the server. The output showed server TLS handshake packets followed by EAP fragmentation and acknowledgment of fragments. It did not show a completed inner MSCHAPv2 exchange.

**Controlled local debug; do not publish the raw log**

```bash
sudo systemctl stop freeradius
sudo timeout 90 freeradius -X > /tmp/lab-radius-debug.log 2>&1
# After debug exits, confirm the listener is released before restarting.
sudo systemctl start freeradius
sudo systemctl is-active freeradius
```

**Review privately: matching lines may include sensitive details**

```text
sudo grep -Ei "Access-Reject|Access-Accept|MS-CHAP|TLS Alert|handshake|failed|error" \
  /tmp/lab-radius-debug.log | tail -100
```

| Observed stage | Evidence |
| --- | --- |
| PEAP method | Server selected EAP PEAP and emitted TLS ServerHello and Certificate. |
| Fragments | Server sent challenge fragments; peer acknowledged earlier fragments. |
| Stalled session | Later request referenced an EAP state no longer matching an active session. |
| Server decision | Access-Reject followed; no Access-Accept for that attempt. |

**Normalized observed excerpt, not a raw packet trace**

```text
eap: Peer sent packet with method EAP PEAP (25)
eap_peap: (TLS) Peer ACKed our handshake fragment
eap: No EAP session matching state [OMITTED]
eap: Either EAP-request timed out OR EAP-response to an unknown EAP-request
Sent Access-Reject [DETAILS OMITTED]
```

This was a protocol state/timeout symptom. It did not establish a wrong user password; authentication had not progressed far enough to prove that.

### Packet-level validation narrowed the search

I inspected the capture using tshark. One run contained 20 RADIUS packets: 10 requests, 8 challenges and 2 rejects. Several request IDs were reused in retransmissions. Challenge replies were sent by Ubuntu, so a total firewall failure could no longer explain this run.

**Packet metadata; real IDs, directions and values withheld**

```bash
sudo tshark -r /tmp/lab-radius.pcapng -Y radius -T fields \
  -e frame.number -e radius.code -e radius.id
tshark -G currentprefs | grep -Ei "radius\.(shared_secret|validate_authenticator)"
tshark -G fields | grep -Ei "radius\..*(message_authenticator|authenticator.*valid)"
```

| RADIUS message type | Count |
| --- | --- |
| Access-Request (1) | 10 |
| Access-Challenge (11) | 8 |
| Access-Reject (3) | 2 |
| Access-Accept (2) | 0 |

Using the Ubuntu shared key privately in the analyzer, the returned challenge/reject authenticators validated. This showed that the recorded responses were consistent with the server-side key, not that the Dell had necessarily selected the same effective key.

After changing the key, a new 60-second capture contained only eight Access-Requests and no server replies. A separate private HMAC verification script checked the request Message-Authenticator using the configured client secret: zero of eight verified. The requests also shared one repeated Request Authenticator. The repetition was suspicious, but not conclusive vendor-defect evidence.

**Reproduction of the metadata workflow**

```bash
sudo capinfos /tmp/lab-radius-fresh.pcap
sudo tshark -r /tmp/lab-radius-fresh.pcap -T fields \
  -e frame.number -e udp.srcport -e udp.dstport -e radius.code
# Private diagnostic: verify Message-Authenticator with the effective NAS key.
# Never publish key material, digests or packet payloads.
```

> **Key finding:** Result: investigate the actual effective switch secret and RADIUS process state, rather than resetting the endpoint password again.

### Repairing the service and key precedence

The debug process introduced a second incident: the systemd service repeatedly failed to start because another FreeRADIUS process already held UDP 1812. Its configuration pre-check was successful, so the problem was socket ownership rather than a configuration syntax failure.

**Ubuntu private diagnostics**

```bash
sudo systemctl status freeradius --no-pager -l
sudo journalctl -u freeradius -n 50 --no-pager
sudo ss -lunp | grep -E ":1812|:1813|:18120"
sudo tail -50 /tmp/lab-radius-debug.log
```

**Normalized observed error**

```text
Failed binding to auth address * port 1812: Address already in use
Configuration appears to be OK
```

I identified the leftover debug process, stopped the conflicting instance, and restarted the managed service. Current process IDs and kill commands are not fixed reproducible values; verify ownership before terminating anything. The service again reported active. A later authentication log still showed No EAP session matching state.

#### The switch had two potential shared keys

A private configuration inspection exposed a global RADIUS key and a separate host-specific key. The host-specific key could override the global value. The two disagreed after rotation. I updated the host-specific key to the same value and verified the subsequent configuration no longer displayed a separate override; the remaining global setting corresponded to the authorized Ubuntu client entry without disclosing the values.

**Dell; host-context key correction, verified by subsequent config inspection**

```text
show running-config
show radius-servers
# Inspect only in a private management session.
configure
radius-server host auth 192.0.2.31
key "<RADIUS_SHARED_SECRET>"
exit
exit
show radius-servers
```

A fresh matching key was configured privately on both sides, FreeRADIUS was restarted, and capture validation was repeated. The key mismatch was a real configuration problem identified in the process. The authentication still failed after it was corrected; the key change alone was not the final resolution.

### Testing the credentials and GUI profiles

After the unsuccessful terminal activations, I tried the Fedora graphical network settings. The ordinary Wired connection 1 had accidentally retained 802.1X settings as well as the dedicated profile, so the two configurations were separated. The recovery connection contained no 802.1X settings.

![Exhibit 019: Ordinary profile had 802.1X enabled before cleanup.](images/019.png)

*Exhibit 019 — Ordinary profile had 802.1X enabled before cleanup.*

![Exhibit 020: Dedicated profile: PEAP, CA file and MSCHAPv2; account fields removed.](images/020.png)

*Exhibit 020 — Dedicated profile: PEAP, CA file and MSCHAPv2; account fields removed.*

#### Clicks performed in Fedora KDE

Open System Settings > Wi-Fi & Networking > Wired connection 1 > 802.1X Security. Uncheck Use 802.1X security for this connection and Apply. Select 8021X-LAB > 802.1X Security. Check Use 802.1X security, choose Protected EAP (PEAP), leave PEAP version Automatic, select the trusted CA certificate, choose MSCHAPv2, populate the lab account privately, set the server domain, and Apply. Select the lab wired connection to attempt authentication.

**Sanitized profile inspection and activation; no password printed**

```text
nmcli -f 802-1x.eap,802-1x.identity,802-1x.phase2-auth,802-1x.ca-cert,\
802-1x.domain-suffix-match,802-1x.password-flags connection show "8021X-LAB"
sudo nmcli connection modify "8021X-LAB" 802-1x.password-flags 0
sudo nmcli --ask connection up "8021X-LAB"
```

I privately checked the original account entry in the files authorize configuration; the intended password was the same one used earlier. A stored credential was confirmed without printing it; the first awk expression used to report its presence failed, then a parenthesized expression worked. The latest logs instead indicated a roughly 25-second association timeout followed by no available secret agent.

> **Key finding:** The GUI incorrectly suggested a password issue again. The repeated protocol timeout and prior server-state evidence made that message insufficient for root-cause attribution.

## 05 — Firmware change management

### A turning point: firmware

After hours of retries, I checked the platform inventory instead of changing the endpoint again. The switch and both flash images were running old firmware 3.2.1.3. Dell offered a later 6200 Series package, version 3.3.18.1 A43, released February 25, 2019. I downloaded the model-compatible package and read its included instructions for upgrading from 3.x, not 2.x.

![Exhibit 021: Dell 6200 series firmware product page; checksum portion excluded.](images/021.png)

*Exhibit 021 — Dell 6200 series firmware product page; checksum portion excluded.*

![Exhibit 022: PowerConnect 6248 selected in the vendor download flow.](images/022.png)

*Exhibit 022 — PowerConnect 6248 selected in the vendor download flow.*

![Exhibit 023: Vendor package detail: release 3.3.18.1 and distinct upgrade guides.](images/023.png)

*Exhibit 023 — Vendor package detail: release 3.3.18.1 and distinct upgrade guides.*

**Dell pre-upgrade inventory and controlled save**

```text
show version
show boot-version
show switch
copy running-config startup-config
```

| Pre-upgrade item | Observed |
| --- | --- |
| Switch model / stack | PCT6248; one management unit; OK |
| Current active / next active | image1 / image1 |
| Image1 / image2 | 3.2.1.3 / 3.2.1.3 |
| Boot image | 3.2.1.3 |

Plan: preserve a startup configuration backup, stage the firmware in the inactive flash image, confirm the next boot image, update bootcode following the vendor procedure, and verify management and both image versions after reset. A serial console was available as recovery access.

### The backup that would not transfer

A Windows ThinkPad was used as the temporary TFTP host. The first Dell startup-config upload reported 0 bytes transferred. The ThinkPad could ping the Dell, but the Dell initially could not ping the ThinkPad. I corrected the narrowly scoped Windows inbound reachability rule, confirmed the ping reply in both directions, and investigated TFTP rather than treating ICMP success as proof of file transfer.

**ThinkPad PowerShell**

```powershell
ping 192.0.2.23
Get-NetUDPEndpoint -LocalPort 69 -ErrorAction SilentlyContinue |
    Select-Object LocalAddress,LocalPort,OwningProcess
New-Item -ItemType Directory -Path "C:\TFTP-Root" -Force
```

The initial UDP endpoint query found no UDP 69 listener. I launched Tftpd64, selected the TFTP Server tab, chose the authorized LAN interface, and verified a listener appeared. The firewall rule was restricted to the TFTP program and the lab switch source; firewall-wide disablement was not required.

![Exhibit 024: Tftpd64 application before transfer; network adapter address excluded.](images/024.png)

*Exhibit 024 — Tftpd64 application before transfer; network adapter address excluded.*

![Exhibit 025: Settings > TFTP: base directory and Standard mode.](images/025.png)

*Exhibit 025 — Settings > TFTP: base directory and Standard mode.*

**Create an empty authorized backup target for Standard TFTP mode**

```text
Get-NetUDPEndpoint -LocalPort 69 |
    Select-Object LocalAddress,LocalPort,OwningProcess
New-Item -ItemType File -Path "C:\TFTP-Root\dell6248-preupgrade.cfg"
```

The TFTP server root was changed to C:\TFTP-Root, Standard security remained selected and the existing empty destination file was used. Only the temporary local transfer scope was permitted. TFTP is unencrypted; the resulting backup contains sensitive configuration and is not a public artifact.

### Staging and validating the inactive image

**Dell CLI; authorized isolated maintenance only**

```text
copy startup-config tftp://192.0.2.50/dell6248-preupgrade.cfg
# Confirm y when prompted.
```

**ThinkPad**

```powershell
Get-Item "C:\TFTP-Root\dell6248-preupgrade.cfg" |
    Select-Object Name,Length,LastWriteTime
Get-ChildItem "C:\TFTP-Root" | Select-Object Name,Length
```

The backup was successful: 4,070 bytes. I checked the configuration locally for the management and RADIUS server statements without embedding the file. The extracted firmware file was not initially in the root directory, so I moved the correct .stk from the extracted Dell package into the TFTP root and verified its name and byte count.

![Exhibit 026: Extracted package: firmware, 3.x/2.x upgrade guides, release notes and MIB archive. Personal sidebar excluded.](images/026.png)

*Exhibit 026 — Extracted package: firmware, 3.x/2.x upgrade guides, release notes and MIB archive. Personal sidebar excluded.*

**Dell CLI; stage to inactive image and inspect flash**

```text
copy tftp://192.0.2.50/PC6200v3.3.18.1.stk image
show version
```

| Artifact / field | Verified value |
| --- | --- |
| Startup configuration backup | 4,070 bytes |
| PC6200v3.3.18.1.stk | 9,732,700 bytes |
| Image 1 | 3.2.1.3 (still active) |
| Image 2 | 3.3.18.1 (staged) |

The fact that the new image was visible in inactive flash did not mean the switch had booted it. The currently running and next-active images needed separate verification.

### The reboot and the serial safety net

The next-active image was changed to image2. I issued the bootcode update from SSH and acknowledged the reset prompt. The switch validated the bootcode CRC before the update. Rebooting enterprise network gear interrupts active management and forwarding; it was essential not to power cycle the device during flash writes.

**Dell CLI; executed as a scheduled lab change**

```text
boot system image2
show version
update bootcode
# Confirm Y to update bootcode and reset.
```

Because the upgrade had begun over SSH, I connected the serial cable as a recovery path. On the ThinkPad I opened PuTTY, selected Serial, selected the recognized COM port, configured the serial settings and opened the console. The console prompt returned after the update; no power interruption was used.

![Exhibit 027: Actual PuTTY serial console, cropped to the terminal window.](images/027.png)

*Exhibit 027 — Actual PuTTY serial console, cropped to the terminal window.*

**After reboot: verify software, boot image and health**

```text
enable
show version
show boot-version
show switch
```

| Post-upgrade field | Observed |
| --- | --- |
| Active and next-active | image2 / image2 |
| Image1 | 3.2.1.3 retained |
| Image2 / running software | 3.3.18.1 |
| Boot image | 3.3.18.1 |
| Unit status | OK |

I inspected link/authentication status, temporarily restored only the Fedora test port for ordinary connectivity, and saved the known working baseline. The retained old image and private config backup were useful rollback assets, but bootcode compatibility must be checked before any downgrade.

## 06 — Successful rollout

### The first successful authentication

Following the firmware and bootcode upgrade, I verified that the Dell RADIUS settings remained present, that FreeRADIUS was active, and that Fedora still had the trusted CA file and correctly defined 802.1X connection. I checked the profile names and confirmed the recovery profile had no EAP settings. The normal wired connection was working before the final transition.

**Post-upgrade preflight**

```text
show radius
show dot1x ethernet 1/g7
# Ubuntu
sudo systemctl is-active freeradius
# Fedora
nmcli -f NAME,TYPE,DEVICE connection show
nmcli -f connection.id,802-1x.eap,802-1x.identity,802-1x.phase2-auth,\
802-1x.ca-cert,802-1x.password-flags connection show "8021X-LAB"
sudo test -s /etc/pki/tls/certs/8021x-ca.pem && echo "CA certificate exists"
openssl x509 -in /etc/pki/tls/certs/8021x-ca.pem -noout -subject -issuer -dates
```

**Final test**

```text
configure
interface ethernet 1/g7
dot1x port-control auto
exit
exit
# Fedora local console
sudo nmcli --ask connection up "8021X-LAB" ifname enp1s0
```

![Exhibit 028: Original terminal success message, isolated from prior credential prompts.](images/028.png)

*Exhibit 028 — Original terminal success message, isolated from prior credential prompts.*

**Observed switch output, normalized**

```text
Administrative Mode............... Enabled
Port      Admin Mode    Oper Mode
1/g7      auto          Authorized
```

> **Key finding:** Breakthrough: the endpoint connection successfully activated and port 1/g7 was auto / Authorized. This was not the temporary Force Authorized rollback state.

The firmware upgrade was the strongest observed turning point. Earlier service, certificate and effective-key corrections also contributed to the conditions of the successful test, so the specific firmware defect cannot be established from these logs alone.

### A second client: move Debian to the Dell

The next step was to prove the result was repeatable instead of limited to Fedora. Debian 13 was connected to the Cisco switch. I confirmed it was a physical machine (not a VM), used NetworkManager, and had wpasupplicant installed. Its wired interface was ens33 and the link was rated 100 Mb/s. The user lacked sudo privileges, so I used the existing authorized root console rather than adding new administrative access.

**Debian, authorized local terminal**

```bash
cat /etc/os-release | head -5
ip -br addr
ip route
systemctl is-active NetworkManager
systemctl is-active systemd-networkd
systemd-detect-virt
dpkg -l network-manager wpasupplicant | grep "^ii"
su -
ethtool ens33 | grep -E "Speed:|Link detected:"
```

**Dell, before and after moving the Debian cable**

```bash
show bridge address-table
show interfaces status
```

The first MAC table showed Debian’s learned address on the Cisco-facing uplink. I moved its cable from Cisco to spare Dell port 1/g8. The learned address moved to 1/g8; the real hardware identifier is omitted. Debian kept its original static address and gateway, and reachability was confirmed before adding 802.1X.

**Debian baseline checks; observed 0% packet loss**

```bash
ip -br addr
ping -c 4 192.0.2.21
ping -c 4 192.0.2.31
```

| Check | Observed |
| --- | --- |
| Operating system | Debian GNU/Linux 13 (trixie) |
| Network manager | NetworkManager active; systemd-networkd inactive |
| Supplicant package | wpasupplicant installed |
| Physical change | Learned address moved to lab port 1/g8 |
| Reachability | Gateway and Ubuntu responded |

### Repeat the trust and endpoint configuration

A direct SCP of the CA from Fedora to Debian failed because Fedora required public-key SSH access and Debian did not have the appropriate authorized credential. Instead of relaxing SSH authentication, I used the ThinkPad to relay only the public CA certificate via existing authorized SSH access. The file was first copied into the normal user home directory; root installed it into the certificate location.

**ThinkPad PowerShell**

```powershell
scp <AUTHORIZED_USER>@192.0.2.32:/etc/pki/tls/certs/8021x-ca.pem `
  "$env:USERPROFILE\Downloads\8021x-ca.pem"
scp "$env:USERPROFILE\Downloads\8021x-ca.pem" `
  <AUTHORIZED_USER>@192.0.2.33:~/
```

**Debian root console; password not saved**

```bash
install -o root -g root -m 0644 <USER_HOME>/8021x-ca.pem \
  /etc/ssl/certs/homelab-8021x-ca.pem
openssl x509 -in /etc/ssl/certs/homelab-8021x-ca.pem \
  -noout -subject -issuer -dates
nmcli connection clone "Wired connection 1" "DEBIAN-8021X"
nmcli connection modify "DEBIAN-8021X" \
  connection.interface-name ens33 connection.autoconnect no \
  ipv4.method manual ipv4.addresses 192.0.2.33/24 ipv4.gateway 192.0.2.21 \
  802-1x.eap peap 802-1x.identity "<LAB_IDENTITY>" \
  802-1x.phase2-auth mschapv2 \
  802-1x.ca-cert /etc/ssl/certs/homelab-8021x-ca.pem \
  802-1x.password-flags 2
```

The verification output showed manual IPv4, correct gateway, PEAP, MSCHAPv2, the copied CA and password-flags 2 (not saved). The same disposable lab identity was reused for this proof of concept. Distinct identities and server-name validation should be applied in production; the Debian server-name constraint was not independently captured in the final output.

**Debian: inspect, without showing secrets**

```bash
nmcli -f connection.id,ipv4.method,ipv4.addresses,ipv4.gateway,802-1x.eap,\
802-1x.identity,802-1x.phase2-auth,802-1x.ca-cert,802-1x.password-flags \
  connection show "DEBIAN-8021X"
```

### Two protected ports, one shared backend

I placed only the newly connected Debian lab port into auto and activated DEBIAN-8021X with the endpoint password entered interactively. It completed far faster than the first Fedora deployment. Checking both switch interfaces rather than relying on the desktop UI gave independent confirmation.

**Final second-client test**

```text
configure
interface ethernet 1/g8
dot1x port-control auto
exit
exit
# Debian local console
nmcli --ask connection up "DEBIAN-8021X" ifname ens33
# Dell
show dot1x
show dot1x ethernet 1/g7
show dot1x ethernet 1/g8
```

**Normalized observed CLI result**

```text
Administrative Mode............... Enabled
Port      Admin Mode    Oper Mode
1/g7      auto          Authorized
1/g8      auto          Authorized
```

![Exhibit 029: Original archive repeats Exhibit 017 verbatim. This is the same earlier EAPOL capture, not a second-client result. Retained to account for every archived image.](images/029.png)

*Exhibit 029 — Original archive repeats Exhibit 017 verbatim. This is the same earlier EAPOL capture, not a second-client result. Retained to account for every archived image.*

The second authorized port confirmed parallel physical supplicants could authenticate through the same central service. A separate deliberately incorrect-password exercise was proposed but declined after earlier genuine failures. Those early failures demonstrated access denial and recovery, but are not a controlled negative test specifically isolating a wrong password.

> **Key finding:** Acceptance milestone: two distinct physical Ethernet ports were in automatic 802.1X control, and both had authorized sessions. The infrastructure outside the test remained available.

## 07 — Management and graphical verification

### The extra requirement: graphical proof

I wanted visual confirmation from the Dell OpenManage Switch Administrator, not only the CLI. HTTPS was not initially accessible. I generated a self-signed management certificate, discovered that the HTTPS command belongs in global configuration rather than certificate submode, and regenerated the certificate when activation initially failed.

**Dell CLI**

```text
configure
crypto certificate 1 generate
key-generate 2048
# Confirm overwrite only for the authorized certificate if prompted.
exit
ip https certificate 1
ip https server
exit
show ip http
show ip https
show clock
```

The first management certificate showed a validity interval in 2007–2008: the switch clock was in 2007 with no time source. HTTP was disabled and HTTPS was listening on port 443, yet modern browsers could not connect. The ThinkPad confirmed TCP 443 was reachable.

**ThinkPad PowerShell**

```powershell
Test-NetConnection 192.0.2.23 -Port 443
```

**Dell: clock command discovery and SNTP inspection**

```text
clock ?
show clock
show sntp configuration
show sntp status
```

The clock command options did not expose the expected manual clock-set syntax. Instead I enabled SNTP unicast and pointed the switch at an approved public time source. The initial sync attempt had no successful response; ping to the gateway and Ubuntu succeeded, so I explored an internal time server.

Time synchronization was an unplanned additional infrastructure-management task: correct timestamps matter for certificates, logs and incident correlation. The next chapter distinguishes NTP service deployment from proof of synchronization.

### Standing up an internal NTP source

Ubuntu was already synchronized using systemd-timesyncd, a client rather than a network time server. I installed Chrony so the switch could use the Ubuntu host as a local NTP server, backed up its configuration, and allowed only the authorized switch address to query it.

**Ubuntu**

```bash
timedatectl status
systemctl is-active chrony
systemctl is-active systemd-timesyncd
sudo apt install chrony
sudo cp /etc/chrony/chrony.conf /etc/chrony/chrony.conf.backup
echo "allow 192.0.2.23/32" | sudo tee -a /etc/chrony/chrony.conf
sudo systemctl restart chrony
chronyc tracking
chronyc sources -v
sudo ss -lunp | grep ":123"
sudo systemctl is-active chrony freeradius
```

Chrony and FreeRADIUS were both active, and Chrony was listening on UDP 123. Initially the Chrony tracking status was Not synchronised while upstream samples accumulated. A source entered on the Dell was the public time server; the Ubuntu server was then added as a second option.

**Dell**

```text
configure
sntp unicast client enable
sntp server <APPROVED_PUBLIC_NTP>
sntp server 192.0.2.31
exit
show sntp status
show clock
```

| Time source / check | Observed |
| --- | --- |
| Public SNTP source | Success; last update Dec 18, 2026 |
| Internal Ubuntu SNTP source | Other; no successful response recorded at capture time |
| Switch clock | Correct UTC date in 2026; time source SNTP |
| Ubuntu Chrony | Active and listening; subsequent sync from Dell not proved |

> **Key finding:** Internal NTP infrastructure was configured, but the recorded successful switch synchronization came from the public source. A later successful query to Ubuntu and sustained synchronization would complete independent internal NTP acceptance.

### A correct certificate still did not fix HTTPS

After time sync, I disabled HTTPS before regenerating the management certificate. The switch required that prerequisite. I then regenerated, activated and re-enabled HTTPS. The new certificate was valid from December 18, 2026 to December 18, 2027. Even with a correct clock and valid dates, the browser continued rejecting the connection.

**Dell**

```text
configure
no ip https server
crypto certificate 1 generate
key-generate 2048
exit
ip https certificate 1
ip https server
exit
show ip https
show clock
```

![Exhibit 030: Modern browser rejected the switch HTTPS protocol/cipher; management address removed.](images/030.png)

*Exhibit 030 — Modern browser rejected the switch HTTPS protocol/cipher; management address removed.*

**ThinkPad / Ubuntu diagnostics**

```powershell
curl.exe -vk --connect-timeout 5 https://192.0.2.23/
openssl version
# Isolated protocol diagnostic only; legacy options omitted for public safety.
# Test TLS negotiation against the management interface using OpenSSL.
```

| Diagnostic | Observed finding |
| --- | --- |
| TCP port test | Port 443 reachable |
| Windows curl / Schannel | SEC_E_ALGORITHM_MISMATCH |
| OpenSSL TLS 1.2 / 1.1 | Unsupported protocol |
| TLS 1.0 compatibility diagnostic | Handshake possible only under intentionally legacy, scoped test settings |

The diagnostic negotiated TLS 1.0 with DHE-RSA-AES256-SHA, a 1024-bit ephemeral DH key and legacy signing; secure renegotiation was not supported. Certificate verification also failed. No browser or OS-wide crypto settings were relaxed. The older firmware management stack is incompatible with current security requirements.

### Graphical confirmation, finally

A temporary HTTP management session on the isolated lab management path was used solely to inspect the switch GUI. This is not equivalent to secure HTTPS and should not be a permanent configuration. The exact enablement command and live address are omitted from the public edition. The recommended final action is to disable plaintext management and retain the authorized CLI path; the record does not establish that the final cleanup was executed.

![Exhibit 031: Dell management interface device overview, with address/sidebar excluded.](images/031.png)

*Exhibit 031 — Dell management interface device overview, with address/sidebar excluded.*

#### GUI clicks used for verification

Open the switch management interface locally. Sign in using authorized administrative credentials entered privately. Navigate Switching > Network Security > Dot1x Authentication. Open the authentication table and review the two test rows. Then select Authenticated Users and confirm both physical ports appear.

![Exhibit 032: Original graphical table: lab ports 1/g7 and 1/g8 in Automode, currently Authorized.](images/032.png)

*Exhibit 032 — Original graphical table: lab ports 1/g7 and 1/g8 in Automode, currently Authorized.*

![Exhibit 033: Authenticated Users: two active session rows for the protected ports. Identity values permanently masked.](images/033.png)

*Exhibit 033 — Authenticated Users: two active session rows for the protected ports. Identity values permanently masked.*

> **Key finding:** This is the strongest final evidence: both automatic controlled ports were authorized, and both were listed as authenticated users. The switch GUI provided independent corroboration of the CLI.

## 08 — Closeout

### Acceptance and incident findings

| Acceptance requirement | Result and evidence |
| --- | --- |
| FreeRADIUS service and test account | PASS: service active; local Access-Accept. |
| 802.1X controlled port pre-authentication | PASS: 1/g7 auto / Unauthorized before successful authentication. |
| Fedora authentication | PASS: successful NetworkManager activation after the upgrade; 1/g7 auto / Authorized. |
| Debian authentication | PASS: second client moved to 1/g8; both ports auto / Authorized. |
| Graphical verification | PASS: authentication table and Authenticated Users entries. |
| Firmware & bootcode | PASS: active image2 and bootcode 3.3.18.1; switch OK. |
| Clock synchronization | PASS: correct date and successful public SNTP source. |
| Internal NTP deployment | PARTIAL: Chrony active/listening; Dell internal source not yet shown Success. |
| Deliberate wrong-password test | NOT RUN: actual earlier denials observed, no isolated negative test. |
| Modern HTTPS | NOT RESOLVED: TLS compatibility failure; GUI evidence from temporary HTTP. |

#### Post-incident root cause assessment

The likely primary unresolved issue before the successful attempt was old switch firmware or interoperability behavior during EAP/RADIUS exchange. After upgrading, the same lab design authenticated successfully. However, earlier certificate, firewall, process and key-precedence issues were real; several were corrected before the upgrade. The evidence supports a strong association with the firmware change, not proof of one vendor bug or an exclusive root cause.

#### Career relevance

This was more than a configuration exercise: it demonstrated network access control, AAA, RADIUS, PKI trust, endpoint supplicant configuration, packet analysis, firewall scoping, incident recovery, firmware and bootcode maintenance, and evidence-based validation on physical equipment.

### Operational handoff and safe cleanup

The deployment was isolated to the two lab interfaces. Before retaining the configuration, review the actual intended port policy and reauthentication behavior. The following are recommended handoff checks, not claims that they were all performed after the final screenshots.

| Item | Safe handoff action |
| --- | --- |
| Protected access ports | Confirm auto / Authorized for intended clients; do not broaden authentication scope blindly. |
| Management | Disable temporary plaintext HTTP; use an authorized protected management path. Legacy HTTPS is not a modern secure alternative. |
| RADIUS credentials | Rotate the disposable account password and NAS shared secret; use distinct accounts for each endpoint in a real deployment. |
| PKI | Keep CA/signing keys offline or restricted; install only the public CA on clients and validate expected server name. |
| TFTP & captures | Stop temporary TFTP server and remove scoped temporary rules after transfer. Securely retain configuration backup and raw logs privately. |
| Time service | Confirm Chrony synchronized and Dell internal source Success; restrict UDP 123 to intended clients. |
| Access policy | Review legacy management, unused services, and reauthentication configuration privately; avoid publishing running config. |

**Recommended final verification; save outcome after final screenshots not recorded**

```text
show dot1x ethernet 1/g7
show dot1x ethernet 1/g8
show sntp status
show ip http
show ip https
# If temporary HTTP remains enabled, disable it in authorized maintenance.
# Save only after reviewing the desired secure baseline.
copy running-config startup-config
```

Because the source session contained sensitive lab material, rotating any credentials exposed in the original transcript or screenshots is prudent even though they are not reproduced in this public report. Review actual live configuration before publishing anything else. The user subsequently reported saving the switch configuration and asked whether it could be powered down between lab sessions. Before disconnecting power, verify the desired secure port policy has actually been saved and that no flash write or firmware update is running. A normal power loss does not erase saved startup configuration; endpoints on the Dell lose connectivity until the switch returns, and 802.1X sessions must be established again. Debian’s not-saved credential may need re-entry, and SNTP must resynchronize. No subsequent power-off or reboot test is recorded.

### Evidence register and publication controls

The original archive held 33 images, and every numbered exhibit is retained in this GitHub edition. Crops and composite excerpts preserve the relevant pixels from the source image while permanently excluding confidential details. Some early photographs are low-resolution; the accompanying text explains the observed status without presenting reconstructed evidence. Exhibits 017 and 029 are the same original capture image; both are retained for completeness, not counted as separate tests. No raw archive, original logs, configuration backups, credentials, private keys, or packet captures are included.

| Exhibits | Evidence |
| --- | --- |
| 001–006 | Fedora baseline, password prompt, authentication state, failed recovery syntax and restored connectivity |
| 007–009 | Secret-agent/activation errors and timeout |
| 010–016 | NetworkManager and wpa_supplicant diagnostic messages and service status |
| 017 and 029 | Same EAPOL packet-capture photograph, retained at both source IDs; one capture only |
| 018–020 | Packet-capture installation prompt and graphical profile settings |
| 021–027 | Firmware package selection, TFTP, file staging and console recovery |
| 028 | Successful Fedora connection activation |
| 030–033 | HTTPS incompatibility, Dell GUI, two Authorized ports, and authenticated-user rows |

#### Public disclosure boundaries

All example network endpoints use the documentation subnet 192.0.2.0/24. Names independent of the hardware/product and test profile have been generalized. Cryptographic hashes, packet authenticators, TLS session keys, private network identifiers and active credentials are withheld. Commands with sensitive operands use placeholders. Complete running configuration, unrelated port policies, and instructions for weakening legacy management are not included.

The evidence has been curated for publication, not for forensic reproduction. Repeated retries, mistyped commands, and low-value duplicates are consolidated. This does not claim every diagnostic action succeeded or every instruction suggested in the session was performed.

## Appendices

### Certificate and RADIUS diagnostics

This supplemental record expands the grouped setup and recovery commands with the specific certificate extension and file-access details used in the session. Use placeholders only in a private, authorized lab. The live environment values are withheld.

**Ubuntu: prep, extensions, and file permissions**

```bash
BASE=/etc/freeradius/3.0
DIR="$BASE/certs/8021x-lab"
EAP="$BASE/mods-enabled/eap"
cp -a "$EAP" "/root/8021x-eap-backup-$(date +%Y%m%d-%H%M%S)"
cat > "$DIR/server.ext" <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:<RADIUS_SERVER_NAME>
EOF
chown -R root:freerad "$DIR"
chmod 640 "$DIR/server.key"
chmod 600 "$DIR/ca.key"
chmod 644 "$DIR/ca.pem" "$DIR/server.pem"
```

The EAP update script replaced exactly one occurrence of each existing server key, server certificate, and trusted CA path with its corresponding new lab file. Any missing or duplicated reference aborted the edit rather than applying a partial update. The configuration was validated using freeradius -XC before restart.

**Socket conflict recovery; verify process identity before stopping it**

```bash
sudo systemctl stop freeradius
sudo ps -fp <VERIFIED_DEBUG_PID>
sudo kill -TERM <VERIFIED_DEBUG_PID>
sudo ss -lunp | grep -E ":1812|:1813|:18120"
sudo systemctl reset-failed freeradius
sudo systemctl start freeradius
sudo systemctl is-active freeradius
sudo ss -lunp | grep ":1812"
```

A second diagnostic assistant was asked to inspect Fedora and the available evidence without disconnecting the recovery connection or changing unrelated devices. Its report supported a targeted offline Message-Authenticator check. The original script and capture remain private; no packet authenticator values or candidate key digests are retained in this case study.

### Windows transfer and endpoint checks

The Windows firewall changes were scoped to the authorized switch, not a blanket firewall disable. These representative commands mirror the actual authorized temporary rules with non-live operands:

**ThinkPad elevated PowerShell**

```powershell
New-NetFirewallRule -DisplayName "Lab switch ICMP" -Direction Inbound `
  -Protocol ICMPv4 -IcmpType 8 -RemoteAddress 192.0.2.23 -Action Allow
New-NetFirewallRule -DisplayName "Lab switch TFTP" -Direction Inbound `
  -Program "C:\Program Files\Tftpd64\tftpd64.exe" -Protocol UDP `
  -RemoteAddress 192.0.2.23 -Action Allow
Get-NetUDPEndpoint -LocalPort 69 |
  ForEach-Object { Get-Process -Id $_.OwningProcess }
```

Tftpd64 clicks: launch the application, browse to the transfer root, choose the authorized Ethernet interface, select Settings > TFTP, retain Standard mode, click OK; create the empty destination file, then retry the switch upload. In File Explorer open the extracted Dell ZIP directory, locate PC6200v3.3.18.1.stk and place it in the temporary TFTP root. Verify file length before staging.

**Fedora**

```bash
nmcli -f GENERAL.STATE,GENERAL.CONNECTION device show enp1s0
nmcli -f NAME,TYPE,DEVICE connection show
sudo journalctl -u NetworkManager --since "15 minutes ago" --no-pager | \
  grep -Ei "enp1s0|secrets|supplicant|eap|failed|reason"
sudo nmcli --ask connection up "8021X-LAB" ifname enp1s0
```

During credential troubleshooting I entered the test password privately, attempted a stored-password setting, and validated its presence without outputting the value. The password-printing pipeline, shell history containing actual secrets, and actual session identifiers are intentionally omitted. A direct grep of the authorize file was performed privately; in public evidence, only the match outcome is described.

The commands above represent meaningful procedures rather than a raw replay: incidental aborted commands, repeated tests, invalid syntax variants, and exact insecure TLS compatibility flags are deliberately not restated.

## Final reflection

#### What this lab demonstrates

The project began with a straightforward access-control idea and developed into a realistic troubleshooting incident. I configured a physical enterprise authenticator, verified the authentication server independently, isolated the failing protocol exchanges, recovered access to a locked-out supplicant, corrected service and trust issues, managed a hardware firmware upgrade, and validated the same deployment on a second endpoint.

#### Resume-ready accomplishments

- Deployed IEEE 802.1X wired network access control on a Dell PowerConnect 6248 using FreeRADIUS, PEAP/MSCHAPv2 and a dedicated lab CA; verified two physical Linux endpoints in authorized port state.

- Diagnosed multi-layer authentication failures using NetworkManager logs, FreeRADIUS debugging, targeted packet captures, RADIUS message validation, firewall inspection, and controlled connectivity recovery.

- Performed a firmware and bootcode migration from 3.2.1.3 to 3.3.18.1 with a configuration backup, inactive-image staging, CRC validation and post-reboot health checks.

- Configured Chrony-based internal NTP service, corrected switch SNTP time, regenerated management certificates and diagnosed legacy TLS interoperability limitations; captured CLI and GUI authorization evidence.

#### Source references

Dell Networking 6200 Series firmware 3.3.18.1 A43 (vendor download page, February 25, 2019); PC6200UpgradeSoftwareFromVersion 3.x.x.xProcedure (included PDF); PC6224X_6248X-3_3_18_1-Release_Notes (included PDF). All project-specific proof is drawn from the private session archive and the sanitized screenshots in this report.

> **Key finding:** Final verdict: core network access control lab completed successfully on two endpoints. Remaining management-hardening and internal NTP follow-up items are documented separately, not silently claimed as accomplished.


