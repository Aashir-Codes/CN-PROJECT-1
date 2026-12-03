# Priority Fix & Remaining Work Checklist

**Project:** Clinic Patient Appointment & Intake Portal (`192.168.67.0/24`)  
**Partner A:** Abdullah Saeed (`BSCS25067` — Frontend / VM1)  
**Partner B:** Muhammad Aashir Khan (`BSCS25079` — Backend / VM2)  
**Detailed Phase Tracker:** [checklist.md](./checklist.md)

> [!NOTE]
> **Live VM Addressing Snapshot (Verified via SSH):**
> - **Host PC:** `vmnet1` `192.168.67.1/24`
> - **VM1 (`bscs25067-web`):** Lab `ens34` `192.168.67.10/24` (MAC `00:0c:29:2e:40:81`) • NAT `ens33` `172.16.33.133/24` • UFW **Active**
> - **VM2 (`bscs25067-api`):** Lab `ens37` `192.168.67.20/24` (MAC `00:0c:29:02:4e:0a`) • NAT `ens33` `172.16.33.131/24` • UFW **Active**
> - **VM3 (`bscs25067-docker`):** Lab `ens34` `192.168.67.30/24` (MAC `00:0c:29:8a:6a:af`) • NAT `ens33` `172.16.33.132/24` • UFW **Disabled** (`ENABLED=no`)

---

## P0 — Critical Fixes (Do Immediately — Unblocks Everything)

- [x] **Fix `/etc/hosts` on VM1 (`bscs25067-web`):** Updated `/etc/hosts` to `192.168.67.20 api.lab.local` and reloaded Nginx; verified `curl -sk https://192.168.67.10/api/v1/health` returns `200 OK` with `hostname: "bscs25067-api"`, `ip: "192.168.67.20"`, `db_reachable: true`.
- [x] **Verify ModSecurity (`SecRuleEngine On`) does not block normal API flows on VM1:** Added `/usr/share/modsecurity-crs/rules/REQUEST-900-CLINIC-API.conf` (`id:10001`) to include `PATCH` and `DELETE` in `tx.allowed_methods`; verified `register` (`201`), `login` (`200`), `POST /appointments` (`201`), and `PATCH /appointments/{id}` (`200`) pass while SQLi (`' OR 1=1 --`) still returns `403`.
- [x] **Configure Host PC (`192.168.67.1`) for Part 3 `--cacert` verification:** Copied `/etc/ssl/lab/web.crt` from VM1 to `~/web.crt` on Host PC (`192.168.67.1`), added `192.168.67.10 bscs25067-web` to Host `/etc/hosts`, and verified `curl -v --cacert ~/web.crt https://bscs25067-web/api/v1/health` (`TLSv1.3`, OpenSSL verified, `200 OK`).

---

## P1 — Required Parts 2–4 Captures (MUST Complete BEFORE Bonus 1)

> [!IMPORTANT]
> Complete every Part 2, Part 3, and Part 4 screenshot and test **before** switching VM1 → VM2 to HTTPS in Bonus 1, because Part 3 & Bonus 1 "Before" require observing the plain HTTP hop on `:8000`.

### Part 2 — Two-VM Networking & Services
- [x] **Recapture VM1 (`bscs25067-web`) baseline screenshots:** Replaced `vm1-ip-addr.png`, `vm1-ip-route.png`, and `vm1-ip-neigh.png` (showing live `172.16.33.133`, `ens34` MAC `00:0c:29:2e:40:81`, `ping` to `.20`, and `.20` in `ip neigh`) plus `vm1-ss-tulnp.png` with `bscs25067-web` visible.
- [x] **Capture VM2 (`bscs25067-api`) peer connectivity:** Captured `ping 192.168.67.10` and `ip neigh` showing `192.168.67.10` (`00:0c:29:2e:40:81`) in `vm2-peer-ping-neigh.png` with `bscs25067-api` visible.
- [x] **Capture routed health check:** Verified `200 OK` (`hostname: "bscs25067-api"`, `ip: "192.168.67.20"`, `db_reachable: true`) in `part3-tls-cacert-verified.png` and `part3-tls-curl-vk.png`.
- [x] **Complete Part 2 report items:** Addressing table using live MACs + written answers (subnet network/broadcast/usable hosts, direct vs. gateway routing decision, `/etc/nsswitch.conf` order & DNS vs. `/etc/hosts`, `127.0.0.1` vs. `0.0.0.0` vs. specific IP) — drafted in [report-parts-2-4.md](./report-parts-2-4.md).

### Part 3 — HTTPS/TLS, REST API, JWT, Encryption & Rate Limit
- [x] **Port 80 → 301 redirect proof:** Captured in `docs/Screenshots/part3-http-redirect-301.png` (`301 Moved Permanently` to `https://192.168.67.10/`).
- [x] **TLS verification proofs:** Captured in `part3-tls-curl-vk.png`, `part3-openssl-sclient.png`, `part3-openssl-x509-cert.png`, and `part3-tls-cacert-verified.png` (strict `--cacert` without `-k`, `TLSv1.3 / TLS_AES_256_GCM_SHA384` + full routed health JSON).
  - `curl -vk https://192.168.67.10/api/v1/health`
  - `openssl s_client -connect 192.168.67.10:443`
  - `openssl x509 -in /etc/ssl/lab/web.crt -noout -subject -issuer -dates -ext subjectAltName`
  - `curl -v --cacert web.crt https://bscs25067-web/api/v1/health` (without `-k`)
- [x] **REST API & log correlation:** Captured `201`, `200`, `400`, `401`, `403`, `404` responses in `part3-rest-status-codes.png` alongside VM1 Nginx logs (`part3-vm1-nginx-logs.png`) and VM2 FastAPI logs (`part3-vm2-fastapi-logs.png`).
- [x] **Application block vs. firewall block:** Captured in `docs/Screenshots/part3-app-vs-firewall-block.png` + explained in [report-parts-2-4.md](./report-parts-2-4.md).
- [x] **JWT & cookie flags:** Captured `Set-Cookie` (`HttpOnly`, `Secure`, `SameSite=Lax`) in `part3-jwt-cookie-curl.png` & `part3-jwt-cookie-devtools.png` + decoded JWT header & claims + signed vs. encrypted note in [report-parts-2-4.md](./report-parts-2-4.md).
- [x] **At-rest encryption & hashing proof:** Captured raw `psql` query (`$argon2id$...` + AES-256-GCM `medical_notes_enc`) next to decrypted API JSON response in `part3-db-encryption-proof.png`.
- [x] **Login rate limit (`429`) proof:** Captured `curl` login loop (`401` x4 -> `429` x4) + matching Nginx error/access logs in `part3-login-ratelimit-429.png`.
- [x] **Complete Part 3 written answers:** Negotiated TLS version/cipher + cert fields, self-signed warning vs. CA chain of trust, and risks/protection of the plain-HTTP VM1 → VM2 hop — drafted in [report-parts-2-4.md](./report-parts-2-4.md).

### Part 4 — UFW & Nmap Hardening
- [x] **VM1 UFW terminal screenshot:** Captured `sudo ufw status verbose`, `sudo ufw status numbered`, and VM1 → VM2 `:8000`/`:5432` checks in `vm1-ufw-status.png` (`bscs25067-web` visible).
- [x] **VM1 before/after `nmap` from Host PC (`.1`):** Captured in `vm1-nmap-before-ufw.png` and `vm1-nmap-after-ufw.png` (including `:8080` blocked check).
- [x] **Non-admin `nmap` from VM3 (`.30`):** Captured in `vm3-nmap-nonadmin.png` on `bscs25067-docker` proving `22/tcp filtered` on both `.10` and `.20`.
- [x] **Complete 7-row Firewall Test Table & Part 4 written answers:** (`Client → VM1:443`, `Client → VM2:8000`, `VM1 → VM2:8000`, `Client → VM2:5432`, `VM1 → VM2:5432`, `VM2 → localhost:5432`, `Client → VM1:8080`) + `deny` vs. `reject`, UFW statefulness, rule ordering, and defense-in-depth for PostgreSQL — drafted in [report-parts-2-4.md](./report-parts-2-4.md).

---

## P2 — Part 5 (VM3 Docker) Cleanup & Missing Captures

- [x] **Capture VM3 login rate-limit `429` loop:** Captured `401` x4 → `429` x4 loop + matching `clinic-web` Nginx rate-limit logs in `vm3-login-ratelimit-429.png` alongside `vm3-auth-401-403.png`.
- [x] **Recapture transparent VM3 screenshots with an opaque terminal:** Captured clean, 100% opaque VM3 screenshots (`vm3-db-persistence.png`, `vm3-ufw-inactive.png`, `vm3-docker-network-ls.png`, `vm3-docker-network-inspect.png`, `vm3-docker-dns.png`, `vm3-ip-addr.png`, `vm3-iptables-nat.png`, `vm3-local-isolation-health.png`, `vm3-remote-port-isolation.png`) with consistent live bridge/container IDs (`br-aee8f9868e1c` / `43ea1175b7da`).
- [x] **Clean up screenshot files in Git:** Removed stale `docs/Screenshots/vm1-ping-self.png` and staged/committed clean VM3 screenshots.
- [x] **Complete Part 5 comparison table & written answers:** 5-row VM vs. Docker table (`IP assignment`, `Name resolution`, `Isolation / firewalling`, `How a port is exposed`, `Start-up time and resources`) + user-defined bridge DNS vs. default bridge and NAT/DNAT for port `443` — authored in [report-part-5.md](./report-part-5.md).

---

## P3 — Part 6: Break & Fix Troubleshooting (6 / 6 Done)

- [x] **Run 6 distinct faults (3 each):** Executed 3 faults injected by Abdullah on VM1 (`bscs25067-web`) and 3 faults injected by Aashir on VM2 (`bscs25067-api`), restoring all services and UFW rules cleanly (`200 OK` verified).
- [x] **Diagnose layer by layer & log results:** Diagnosed in strict `L3 → L4 → L7` order and logged all 6 rows in [checklist.md](./checklist.md) and [report-part-6.md](./report-part-6.md).

---

## P4 — Bonus Tasks (Start Bonus 1 ONLY After P1 Is Complete)

### Bonus 1 — End-to-End TLS on VM1 → VM2 Hop *(Complete)*
- [x] **1. Before capture (VM2):** Captured readable plaintext HTTP request & JSON response on `ens37` port `8000` in `bonus1-tcpdump-before-http.png`.
- [x] **2. Generate VM2 TLS cert & enable Uvicorn TLS:** Created `/etc/ssl/lab/api.key` (`chmod 600`, `aashir:aashir`) and `/etc/ssl/lab/api.crt` (`CN=api.lab.local`, `SAN=DNS:api.lab.local,IP:192.168.67.20`) on VM2 and enabled `--ssl-keyfile`/`--ssl-certfile` in `clinic-api.service`.
- [x] **3. Configure VM1 upstream HTTPS:** Installed VM2's `api.crt` at `/etc/ssl/lab/api.crt` on VM1, configured `proxy_pass https://api.lab.local:8000` + `proxy_ssl_verify on` (`TLSv1.2 TLSv1.3`), passed `sudo nginx -t`, and reloaded Nginx.
- [x] **4. After capture (VM2):** Captured encrypted, unreadable TLS frames on `ens37` port `8000` alongside `200 OK` health response in `bonus1-tcpdump-after-https.png` (write-up in [report-bonuses.md](./report-bonuses.md)).

### Bonus 2 — ModSecurity + OWASP CRS on VM1 *(Complete)*
- [x] **Capture WAF block evidence:** Captured `curl -vk "https://192.168.67.10/api/v1/appointments?q=%27%20OR%201%3D1%20--"` (`403 Forbidden`) + matching VM1 `/var/log/nginx/error.log` entry (`id "949110"`) in `bonus2-waf-sqli-block.png` (`bscs25067-web` visible).

---

## P5 — Final Submission & Viva

- [ ] **Compile PDF Report (`Project01_BSCS25067_BSCS25079.pdf`):** Include all annotated screenshots (hostnames visible), addressing table, firewall test table, VM vs. Docker comparison table, 6-fault break-and-fix table, all Parts 2–5 written answers, Bonus 1 & 2 evidence, Git repository link, and individual contribution statements (zero real secrets).
- [ ] **Build ZIP Archive (`Project01_BSCS25067_BSCS25079.zip`):** Include frontend & backend source code, Nginx configs, `backend/Dockerfile`, `docker-compose.yml`, and saved VM1 & VM2 `ufw status` outputs. Verify **strictly NO** `.env`, `*.key`, `*.crt`, `node_modules/`, or `.venv/` files exist in the ZIP.
- [ ] **Rehearse 30-Minute Partner Viva:** Confirm both Abdullah and Aashir can explain every Nginx block, UFW rule, SQLAlchemy query, Argon2id/AES-GCM flow, JWT cookie flag, and Docker NAT rule, and perform a live change in the lab.
