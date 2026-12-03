# Report Sections: Parts 2, 3 & 4 (Deployment 1 — Two VMs)

**Project:** Clinic Patient Appointment & Intake Portal (`192.168.67.0/24`)  
**Partner A:** Abdullah Saeed (`BSCS25067` — Frontend / VM1 `bscs25067-web`)  
**Partner B:** Muhammad Aashir Khan (`BSCS25079` — Backend & DB / VM2 `bscs25067-api`)

---

## Part 2 — Network Design and VM Deployment

### 2.1 Addressing Plan Table

| Machine / Hostname | Lab Interface | Static IP / Mask | Gateway (Lab NIC) | Default Route (`ip route` via NAT NIC) | Lab MAC Address | Role |
| :--- | :---: | :---: | :---: | :--- | :---: | :--- |
| **Host PC (`Craxes`)** | `vmnet1` | `192.168.67.1/24` | `none (on-link)` | Host OS default gateway | `00:50:56:c0:00:01` | Client browser / `curl` / `nmap` & SSH admin origin |
| **`bscs25067-web` (VM1)** | `ens34` | `192.168.67.10/24` | `none (on-link)` | `default via 172.16.33.2 dev ens33 proto dhcp src 172.16.33.133 metric 100` | `00:0c:29:2e:40:81` | Nginx TLS termination (`:443`), `:80 → 301` redirect, login rate limit (`429`), ModSecurity WAF, static React SPA (`/var/www/app`), reverse proxy to VM2 |
| **`bscs25067-api` (VM2)** | `ens37` | `192.168.67.20/24` | `none (on-link)` | `default via 172.16.33.2 dev ens33 proto dhcp src 172.16.33.131 metric 100` | `00:0c:29:02:4e:0a` | FastAPI + Uvicorn (`192.168.67.20:8000`) & local PostgreSQL 16 (`127.0.0.1:5432`) |
| **`bscs25067-docker` (VM3)** *(Part 5)* | `ens34` | `192.168.67.30/24` | `none (on-link)` | `default via 172.16.33.2 dev ens33 proto dhcp src 172.16.33.132 metric 100` | `00:0c:29:8a:6a:af` | Single-VM Docker Engine deployment (`web`, `api`, `db` on `lab-net`, UFW disabled) |

### 2.2 Part 2 Written Answers

1. **What are the network address, broadcast address, and number of usable hosts of your subnet?**
   - **Subnet (`XX = 67`):** `192.168.67.0/24` (subnet mask `255.255.255.0`, 24 network bits and 8 host bits).
   - **Network address:** `192.168.67.0` (all 8 host bits = `0`).
   - **Broadcast address:** `192.168.67.255` (all 8 host bits = `1`).
   - **Usable hosts:** $2^8 - 2 = 254$ usable host addresses, ranging from `192.168.67.1` through `192.168.67.254`.

2. **When VM1 sends a packet to VM2, how does it decide between sending directly and sending to the default gateway?**
   - The Linux kernel consults its IPv4 routing table (`ip route`) using **longest-prefix match**.
   - Comparing the destination `192.168.67.20` against VM1's routes:
     - `192.168.67.0/24 dev ens34 proto kernel scope link src 192.168.67.10` matches 24 bits (`/24`).
     - `default via 172.16.33.2 dev ens33` (`0.0.0.0/0`) matches 0 bits (`/0`).
   - Because `/24` is a longer, more specific match and carries `scope link` (on-link, no `via` gateway), VM1 determines that `192.168.67.20` is on the same Layer-2 broadcast domain attached to `ens34`. VM1 checks its ARP neighbor table (`ip neigh`) for `192.168.67.20` (issuing an ARP `Who-has 192.168.67.20` broadcast on `ens34` if missing), resolves VM2's MAC address (`00:0c:29:02:4e:0a`), and transmits the Ethernet frame directly out of `ens34` without ever involving the NAT default gateway (`172.16.33.2`).

3. **In what order does Linux look up names (see `/etc/nsswitch.conf`), and how would the setup change if a DNS server were used instead of `/etc/hosts`?**
   - On Ubuntu 24.04 LTS, the `hosts:` directive in `/etc/nsswitch.conf` reads:
     ```text
     hosts: files dns
     ```
     *(or `hosts: files resolve [!UNAVAIL=return] dns myhostname` on systemd-resolved configurations).*
   - **`files` comes first**, so glibc (`getaddrinfo`) checks `/etc/hosts` before querying any DNS resolver (`resolve`/`dns`). Because `192.168.67.20 api.lab.local` is present in VM1's `/etc/hosts`, `api.lab.local` resolves locally and immediately without sending UDP/TCP port 53 DNS queries.
   - **If a DNS server were used instead of `/etc/hosts`:**
     1. We would remove the static `/etc/hosts` entry on VM1 and configure an authoritative internal DNS server (e.g., BIND9, CoreDNS, or `dnsmasq`) hosting the `lab.local` zone with an `A` record mapping `api.lab.local -> 192.168.67.20`.
     2. VM1's Netplan configuration (or `systemd-resolved` / `/etc/resolv.conf`) would point `nameservers` to that internal DNS server's IP, and UFW would permit outbound/inbound UDP & TCP port `53` to it.
     3. Because open-source Nginx resolves hostnames in a static `proxy_pass http://api.lab.local:8000;` only once at startup/reload, dynamic DNS changes (TTL expiry) would also require adding an Nginx `resolver <DNS_IP> valid=30s;` directive and storing the upstream URL in a variable so Nginx re-queries DNS according to record TTLs.

4. **What is the difference between a service listening on `127.0.0.1`, on `0.0.0.0`, and on a specific IP? Which one did you choose for the backend and which for the database, and why?**
   - **`127.0.0.1` (Loopback only):** The socket binds exclusively to the virtual loopback interface (`lo`). Only processes running on the **same machine** can connect; packets arriving on physical/virtual NICs (`ens33`, `ens37`) can never reach the socket even if the firewall is disabled.
   - **`0.0.0.0` (`INADDR_ANY` — All IPv4 interfaces):** The socket accepts connections arriving on **every** IPv4 interface on the host (`lo`, NAT `ens33`, and Host-Only `ens37`), unintentionally exposing internal services on the NAT network if not firewalled.
   - **Specific IP (e.g., `192.168.67.20`):** The socket binds strictly to the single interface owning that IP (`ens37` on the private lab subnet). Traffic arriving on the NAT interface (`ens33`, `172.16.33.131`) is rejected at the socket layer.
   - **Our Choices & Rationale:**
     - **Backend (FastAPI/Uvicorn on VM2):** Bound to the specific lab IP **`192.168.67.20:8000`** (`--host 192.168.67.20 --port 8000`) so VM1 (`192.168.67.10`) can reach it across the Host-Only subnet while keeping the backend completely unexposed on VM2's NAT interface (`ens33`).
     - **Database (PostgreSQL 16 on VM2):** Bound strictly to **`127.0.0.1:5432`** (`listen_addresses = 'localhost'` in `postgresql.conf` and `127.0.0.1/32` with `scram-sha-256` in `pg_hba.conf`) because only the co-located FastAPI service on VM2 ever needs database access; no external machine (including VM1) can reach PostgreSQL over the network.

---

## Part 3 — HTTPS/TLS, REST API, JWT, Encryption & Rate Limiting

### 3.1 Part 1 Security Evidence Explanations (REST vs. Firewall & Signed vs. Encrypted JWT)

- **Application-Layer Block (`401` / `403`) vs. Firewall Block (`timeout` / `refused`):**
  - When an unauthenticated client (`401 Unauthorized`) or a non-admin patient (`403 Forbidden`) requests `https://192.168.67.10/api/v1/admin/appointments`, the TCP 3-way handshake and TLS 1.3 handshake with VM1 complete normally, Nginx forwards the HTTP request to FastAPI on VM2, FastAPI evaluates the `access_token` cookie/role middleware, logs the request in both Nginx and Uvicorn logs, and immediately returns a structured HTTP response (`{"status":"error","error":{...}}`).
  - When the same client attempts to reach the backend directly at `http://192.168.67.20:8000/api/v1/admin/appointments`, VM2's UFW default `deny` policy silently **drops** the very first TCP `SYN` packet at Layer 3/4: no TCP connection is established, no TLS/HTTP bytes are exchanged, zero entries appear in FastAPI/Uvicorn logs, and `curl` hangs until it fails with `Connection timed out`.

- **Why a Signed JWT (`HS256`) Is Not an Encrypted Token:**
  - A JSON Web Token (`header.payload.signature`, JWS) simply Base64URL-encodes its header (`{"alg":"HS256","typ":"JWT"}`) and claims (`{"sub":"3","role":"user","iat":...,"exp":...}`). Anyone who sees the token string can decode and read every field in plaintext without needing any key.
  - The `HS256` HMAC-SHA256 signature provides **integrity and authenticity** (the server detects if a client modifies `"role":"user"` to `"role":"admin"` because recomputing `HMAC-SHA256(header.payload, JWT_SECRET)` will not match), **not confidentiality**. Therefore, secrets or sensitive medical data must never be placed inside JWT claims, and we store the token in an `HttpOnly; Secure; SameSite=Lax` cookie so JavaScript (`XSS`) cannot read it and browsers never transmit it over plaintext HTTP.

### 3.2 Part 3 Written Answers

1. **Port 80 Policy, Negotiated TLS Version & Cipher Suite, and Certificate Details:**
   - **Port 80 Choice:** We configured Port `80` on VM1 Nginx to issue a permanent **`301 Moved Permanently`** redirect (`return 301 https://$host$request_uri;`) rather than closing port `80`. This ensures users who type `http://192.168.67.10` or `http://bscs25067-web` in a browser are seamlessly upgraded to HTTPS instead of seeing a connection timeout, while zero application pages or API payloads are ever served over HTTP.
   - **Negotiated TLS Protocol & Cipher Suite (verified via `curl -v` and `openssl s_client`):**
     - **Protocol:** `TLSv1.3` (Nginx configured strictly with `ssl_protocols TLSv1.2 TLSv1.3;`).
     - **Cipher Suite:** `TLS_AES_256_GCM_SHA384` (ephemeral key exchange: `X25519`, signature verification: `RSASSA-PSS` over 2048-bit RSA key).
   - **Certificate Fields (`/etc/ssl/lab/web.crt`):**
     - **Subject:** `CN=bscs25067-web`
     - **Issuer:** `CN=bscs25067-web` *(self-signed: Issuer matches Subject)*
     - **Subject Alternative Name (SAN):** `DNS:bscs25067-web, IP Address:192.168.67.10`
     - **Validity Period:** `Nov 30 18:03:53 2026 GMT` (`notBefore`) to `Nov 30 18:03:53 2027 GMT` (`notAfter` — 365 days).

2. **Why does the browser warn about a self-signed certificate? What does a Certificate Authority (CA) add to the chain of trust?**
   - Even though a self-signed certificate encrypts traffic with strong TLS 1.3 cryptography, anyone (including an active Man-in-the-Middle attacker) can generate a keypair claiming `CN=bscs25067-web` and sign it with their own private key (`Issuer == Subject`). Because `web.crt` is not signed by any Root CA pre-installed in the operating system or browser trust store, the browser cannot verify *who* actually owns that public key and raises `ERR_CERT_AUTHORITY_INVALID` / `MOZILLA_PKIX_ERROR_SELF_SIGNED_CERT`.
   - **What a Certificate Authority (CA) adds:** A public or enterprise CA independently validates that the certificate requester genuinely controls the domain/host (e.g., via ACME HTTP-01/DNS-01 challenges, which Let's Encrypt cannot perform on private RFC 1918 IPs like `192.168.67.10`), and then cryptographically signs the server's leaf certificate using an Intermediate CA key whose own certificate is signed by a trusted Root CA in the client's trust store. This builds a verifiable **chain of trust** (`Root CA → Intermediate CA → Server Cert`) binding identity to the public key, supplemented by revocation checking (CRL / OCSP) and Certificate Transparency logs. Passing `--cacert web.crt` to `curl` manually anchors trust in `web.crt` while still strictly verifying the hostname/IP against the certificate's SAN and validity dates.

3. **The hop from VM1 to VM2 is plain HTTP inside the private network (`http://api.lab.local:8000`). What can an attacker on that network see or change? Why does the `Secure` cookie flag still work, and how would you protect that hop?**
   - **What an on-subnet attacker can see or change:** Any attacker with root/promiscuous access on the `192.168.67.0/24` Host-Only segment (or performing ARP spoofing between `.10` and `.20`) can passively capture (`tcpdump` on port `8000`) and read every byte in cleartext: user passwords submitted to `/api/v1/auth/login`, newly issued `Set-Cookie: access_token=<jwt>` headers and incoming `Cookie: access_token=<jwt>` session cookies (enabling immediate session hijacking), and decrypted `medical_notes` JSON returned by FastAPI. An active MITM attacker on that segment could also alter API responses, modify appointment records in transit, or forge `X-Forwarded-*` headers.
   - **Why the `Secure` cookie flag still works:** The `Secure` cookie attribute is enforced exclusively by the **client browser** on its connection to the origin (`https://192.168.67.10:443`). Because the browser talks to VM1 over HTTPS, it happily accepts `Set-Cookie: ...; Secure` and attaches the cookie on subsequent HTTPS requests to VM1; Nginx then forwards the raw `Cookie:` HTTP header upstream to VM2. On the backend side, FastAPI/Uvicorn runs with `--proxy-headers --forwarded-allow-ips="192.168.67.10,172.16.0.0/12"` and Nginx sends `proxy_set_header X-Forwarded-Proto $scheme;` (`https`), so the backend knows the external client connection is HTTPS and issues cookies with `Secure`.
   - **How to protect that hop:** Configure end-to-end TLS on the internal VM1 → VM2 leg (implemented in **Bonus 1**): generate a dedicated TLS keypair/certificate on VM2 (`/etc/ssl/lab/api.key` and `api.crt` with `CN=api.lab.local` and `SAN=DNS:api.lab.local,IP:192.168.67.20`), run Uvicorn with `--ssl-keyfile` and `--ssl-certfile`, copy `api.crt` to VM1, and switch Nginx to `proxy_pass https://api.lab.local:8000;` with `proxy_ssl_trusted_certificate /etc/ssl/lab/api.crt;`, `proxy_ssl_verify on;`, `proxy_ssl_server_name on;`, and `proxy_ssl_protocols TLSv1.2 TLSv1.3;`.

---

## Part 4 — Firewall Configuration (UFW & Nmap)

### 4.1 Before vs. After UFW `nmap` Port States (`-Pn -p 22,80,443,8000,5432`)

| Target VM | Scanner Origin | `22/tcp` (SSH) | `80/tcp` (HTTP) | `443/tcp` (HTTPS) | `8000/tcp` (FastAPI) | `5432/tcp` (PostgreSQL) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **VM1 (`.10`) — Before UFW** | Host PC (`.1`) | `open` | `open` | `open` | `closed` | `closed` |
| **VM1 (`.10`) — After UFW** | Host PC (`.1` — Admin) | `open` | `open` | `open` | `filtered` | `filtered` |
| **VM1 (`.10`) — After UFW** | VM3 (`.30` — Non-Admin) | **`filtered`** | `open` | `open` | `filtered` | `filtered` |
| **VM2 (`.20`) — Before UFW** | Host PC (`.1`) | `open` | `closed` | `closed` | `open` | `closed` *(bound to `127.0.0.1`)* |
| **VM2 (`.20`) — After UFW** | Host PC (`.1` — Admin) | `open` | `filtered` | `filtered` | **`filtered`** *(only `.10` allowed)* | `filtered` *(dropped by UFW)* |
| **VM2 (`.20`) — After UFW** | VM3 (`.30` — Non-Admin) | **`filtered`** | `filtered` | `filtered` | `filtered` | `filtered` |

> **Why PostgreSQL (`5432/tcp`) on VM2 changes from `closed` (before UFW) to `filtered` (after UFW):**  
> Before UFW is enabled, packets to `192.168.67.20:5432` reach the Linux TCP/IP stack, which sees no socket bound to `192.168.67.20:5432` (since PostgreSQL listens strictly on `127.0.0.1:5432`) and immediately replies with a TCP `RST,ACK` (`closed`). After UFW is enabled with `default deny incoming` and no rule for `5432`, Netfilter silently **drops** the incoming `SYN` packet before it reaches the TCP socket table, producing no reply and causing `nmap` to report `filtered`.

### 4.2 Seven-Row Firewall Verification Test Table

| # | Test | From | To | Expected | Observed | Layer / Mechanism |
| :-: | :--- | :--- | :--- | :---: | :--- | :--- |
| 1 | **HTTPS request** | Client (`192.168.67.1`) | `VM1:443` (`192.168.67.10:443`) | **Allowed** | **Allowed** — `nmap` shows `443/tcp open`; `curl -v --cacert web.crt https://bscs25067-web/api/v1/health` completes TLS 1.3 handshake and returns `200 OK`. | Matched VM1 UFW rule `443/tcp ALLOW IN Anywhere`. |
| 2 | **Direct API connection** | Client (`192.168.67.1`) | `VM2:8000` (`192.168.67.20:8000`) | **Blocked** | **Blocked** — `nmap` shows `8000/tcp filtered`; `curl -m 5 http://192.168.67.20:8000/api/v1/health` fails with `Connection timed out`. | VM2 UFW allows `8000/tcp` from `192.168.67.10` only; `.1` hits default `deny` (`DROP`). |
| 3 | **Proxied API connection** | VM1 (`192.168.67.10`) | `VM2:8000` (`192.168.67.20:8000`) | **Allowed** | **Allowed** — `nc -vz 192.168.67.20 8000` succeeds and Nginx `proxy_pass` returns `200 OK` JSON from `bscs25067-api`. | Matched VM2 UFW rule `8000/tcp ALLOW IN 192.168.67.10`. |
| 4 | **Database connection (Client)** | Client (`192.168.67.1`) | `VM2:5432` (`192.168.67.20:5432`) | **Not reachable** | **Blocked / Filtered** — `nmap` shows `5432/tcp filtered`; `nc -vz -w 3 192.168.67.20 5432` times out. | Dropped by VM2 UFW default `deny` (and PostgreSQL is bound to `127.0.0.1` only). |
| 5 | **Database connection (VM1)** | VM1 (`192.168.67.10`) | `VM2:5432` (`192.168.67.20:5432`) | **Not reachable** | **Blocked / Filtered** — `nc -vz -w 3 192.168.67.20 5432` from `bscs25067-web` times out. | Dropped by VM2 UFW (no `5432` rule even for `.10`) + PostgreSQL `127.0.0.1` bind. |
| 6 | **Database connection (Local)** | VM2 backend (`127.0.0.1`) | `localhost:5432` (`127.0.0.1:5432`) | **Allowed** | **Allowed** — `psql -h 127.0.0.1 -U clinic_app -d clinic_db` returns `db_ok = 1` and `/api/v1/health` reports `"db_reachable": true`. | UFW explicitly permits `lo` loopback traffic (`ufw-before-input`), and PostgreSQL listens on `127.0.0.1:5432`. |
| 7 | **Arbitrary unused port** | Client (`192.168.67.1`) | `VM1:8080` (`192.168.67.10:8080`) | **Blocked** | **Blocked / Filtered** — `nc -vz -w 3 192.168.67.10 8080` fails with `Connection timed out`. | Dropped silently by VM1 UFW default `deny incoming` policy. |

### 4.3 Part 4 Written Answers

1. **What is the difference between `ufw deny` (`DROP`) and `ufw reject`? How does each look in `nmap` output (`filtered` vs. `closed`)?**
   - **`ufw deny` (Netfilter `DROP`):** Silently discards the incoming packet without sending any notification back to the source. Because `nmap` receives no response to its TCP `SYN` probe (even after retransmission), it cannot tell whether a firewall dropped the packet or the network lost it, so `nmap` marks the port **`filtered`** (and clients like `curl`/`nc` hang until timeout). `DROP` slows down attacker port scans and avoids confirming host/port behavior.
   - **`ufw reject` (Netfilter `REJECT`):** Actively sends back an error packet — a TCP `RST,ACK` for TCP probes (with `--reject-with tcp-reset`) or an ICMP `Destination Port Unreachable` (Type 3, Code 3). When `nmap` receives a TCP `RST`, it immediately marks the port **`closed`** (identical to an unfiltered port with no listening service, failing fast with `Connection refused`). *(Note: ICMP Type 3 Code 3 without TCP reset is reported by `nmap` as `filtered` with reason `port-unreach`, whereas TCP reset is reported as `closed`.)*

2. **UFW is stateful. Why do you not need a rule for the reply packets?**
   - UFW is built on Linux Netfilter's **connection tracking (`nf_conntrack`)** subsystem. When an allowed inbound connection (such as `Client .1 -> VM1:443`) or an allowed outbound connection (`default allow outgoing`, such as `VM1 -> VM2:8000` or `apt update`) sends its initial `SYN` packet, Netfilter records the 5-tuple flow (`src IP, src port, dst IP, dst port, protocol`) in the kernel state table and transitions it to `ESTABLISHED` on the `SYN-ACK`.
   - Near the top of `/etc/ufw/before.rules`, UFW installs `-A ufw-before-input -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`. Consequently, all return packets belonging to an already `ESTABLISHED` (or `RELATED`) flow are automatically accepted before reaching the `default deny incoming` policy — no manual inbound rules for ephemeral high ports (`32768–60999`) are needed.

3. **Why does the order of firewall rules matter?**
   - Netfilter (`iptables` / `nftables`) evaluates rules inside a chain **sequentially from top to bottom on a first-match-wins basis**. As soon as a packet matches a rule with a terminating target (`ACCEPT`, `DROP`, `REJECT`), evaluation stops and later rules are ignored.
   - If a broad `deny` rule (for example, `ufw deny 8000/tcp` or `ufw deny from 192.168.67.0/24`) is inserted at rule `[1]` *above* a specific `allow` rule (`[2] allow from 192.168.67.10 to any port 8000`), packets from `192.168.67.10` match rule `[1]` first and are dropped, rendering rule `[2]` dead code. More specific rules must always precede broader rules.

4. **VM1 and VM2 are in the same subnet, yet VM1 cannot reach the database on VM2. The database listens only on `127.0.0.1` and the firewall has no rule for port `5432`. Why keep both protections, and which principle does this show?**
   - Keeping both controls exemplifies **Defense in Depth** (layered security) combined with the **Principle of Least Privilege**.
   - Relying on a single control creates a single point of failure:
     1. If an administrator temporarily runs `sudo ufw disable` during troubleshooting or accidentally adds an overly permissive firewall rule, PostgreSQL's `listen_addresses = 'localhost'` (`127.0.0.1`) and `pg_hba.conf` (`127.0.0.1/32`) still prevent any remote host (including a compromised VM1) from opening a TCP socket to port `5432`.
     2. Conversely, if a database configuration update or package upgrade resets `listen_addresses = '*'` (`0.0.0.0`), VM2's UFW `default deny incoming` policy (with no rule for `5432/tcp`) still drops all network packets to port `5432` before they ever reach PostgreSQL.
