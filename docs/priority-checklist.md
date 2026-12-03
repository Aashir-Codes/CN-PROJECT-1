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
- [ ] **Recapture VM1 (`bscs25067-web`) baseline screenshots:** Replace stale `vm1-ip-addr.png`, `vm1-ip-route.png`, and `vm1-ip-neigh.png` (which reflect an older host NAT IP `192.168.21.128`, old `ens34` MAC `00:0c:29:c4:4d:fb`, and lack VM2 `.20` in `ip neigh`). Capture live `ip addr`, `ip route`, `ping 192.168.67.20`, `ip neigh` (showing `.20`), and `sudo ss -tulnp` with `bscs25067-web` visible in the prompt.
- [ ] **Capture VM2 (`bscs25067-api`) peer connectivity:** Capture `ping 192.168.67.10` and updated `ip neigh` showing `192.168.67.10` (existing `vm2-net-sockets.png` only showed `.1`).
- [ ] **Capture routed health check:** `https://192.168.67.10/api/v1/health` returning `hostname: "bscs25067-api"`, `ip: "192.168.67.20"`, `db_reachable: true`.
- [ ] **Complete Part 2 report items:** Addressing table using live MACs + written answers (subnet network/broadcast/usable hosts, direct vs. gateway routing decision, `/etc/nsswitch.conf` order & DNS vs. `/etc/hosts`, `127.0.0.1` vs. `0.0.0.0` vs. specific IP).

### Part 3 — HTTPS/TLS, REST API, JWT, Encryption & Rate Limit
- [ ] **Port 80 → 301 redirect proof:** Capture `curl -I http://192.168.67.10/` showing `301 Moved Permanently` to `https://`.
- [ ] **TLS verification proofs:**
  - `curl -vk https://192.168.67.10/api/v1/health`
  - `openssl s_client -connect 192.168.67.10:443`
  - `openssl x509 -in /etc/ssl/lab/web.crt -noout -subject -issuer -dates -ext subjectAltName`
  - `curl -v --cacert web.crt https://bscs25067-web/api/v1/health` (without `-k`)
- [ ] **REST API & log correlation:** Capture `curl -v` responses for `200`, `201`, `400`, `401`, `403`, `404` alongside matching VM1 Nginx logs and VM2 FastAPI (`journalctl -u clinic-api`) logs.
- [ ] **Application block vs. firewall block:** Side-by-side comparison of `401`/`403` (Nginx/FastAPI) vs. UFW firewall block (timeout/refused) + explanation.
- [ ] **JWT & cookie flags:** Capture `Set-Cookie` (`HttpOnly`, `Secure`, `SameSite=Lax`) in both `curl -v` and Browser DevTools + decoded JWT header & claims + note on signed vs. encrypted tokens.
- [ ] **At-rest encryption & hashing proof:** Capture raw `psql` query showing `users.password_hash` (`$argon2id$...`) and `appointments.medical_notes_enc` next to decrypted API JSON response.
- [ ] **Login rate limit (`429`) proof:** Run `curl` login loop hitting `https://192.168.67.10/api/v1/auth/login` showing `429` responses + matching VM1 Nginx log lines.
- [ ] **Complete Part 3 written answers:** Negotiated TLS version/cipher + cert fields, self-signed warning vs. CA chain of trust, and risks/protection of the plain-HTTP VM1 → VM2 hop.

### Part 4 — UFW & Nmap Hardening
- [ ] **VM1 UFW terminal screenshot:** Capture `sudo ufw status verbose` and `sudo ufw status numbered` on `bscs25067-web` (currently only text file `infra/ufw/vm1-ufw.txt` exists).
- [ ] **VM1 before/after `nmap` from Host PC (`.1`):** Run and capture `nmap -Pn -p 22,80,443,8000,5432 192.168.67.10` before and after UFW.
- [ ] **Non-admin `nmap` from VM3 (`.30`):** Run `nmap -Pn -p 22,80,443,8000,5432` from `bscs25067-docker` against both VM1 (`.10`) and VM2 (`.20`) proving port `22` is `filtered` for non-admin IPs.
- [ ] **Complete 7-row Firewall Test Table & Part 4 written answers:** (`Client → VM1:443`, `Client → VM2:8000`, `VM1 → VM2:8000`, `Client → VM2:5432`, `VM1 → VM2:5432`, `VM2 → localhost:5432`, `Client → VM1:8080`) + `deny` vs. `reject`, UFW statefulness, rule ordering, and defense-in-depth for PostgreSQL.

---

## P2 — Part 5 (VM3 Docker) Cleanup & Missing Captures

- [ ] **Capture VM3 login rate-limit `429` loop:** Hit `https://192.168.67.30/api/v1/auth/login` repeatedly to show `429` (missing from `vm3-login-401-403.png`).
- [ ] **Recapture transparent VM3 screenshots with an opaque terminal:** Replace the 6 transparent screenshots with background bleed-through (`vm3-ufw-inactive.png`, `vm3-ip-addr.png`, `vm3-docker-network-ls.png`, `vm3-docker-network-inspect.png`, `vm3-docker-dns-api.png`, `vm3-iptables-nat.png`) plus `vm3-local-isolation-health.png` so there is zero bleed-through and container/bridge IDs match the live stack (`br-df1e870f5d75` / `53cbe75c162c`).
- [ ] **Clean up screenshot files in Git:** Stage and commit the clean VM3 screenshots and remove stale `docs/Screenshots/vm1-ping-self.png`.
- [ ] **Complete Part 5 comparison table & written answers:** 5-row VM vs. Docker table (`IP assignment`, `Name resolution`, `Isolation / firewalling`, `How a port is exposed`, `Start-up time and resources`) + user-defined bridge DNS vs. default bridge and NAT/DNAT for port `443`.

---

## P3 — Part 6: Break & Fix Troubleshooting (0 / 6 Done)

- [ ] **Run 6 distinct faults (3 each):** Each partner secretly injects 3 faults from the **VMware console** (never over SSH) into the two-VM deployment while the other looks away.
- [ ] **Diagnose layer by layer & log results:** Troubleshoot in order (`ping`/`ip route` → `ss`/`nc`/`nmap` → `curl -v`/logs) and record all 6 rows in `docs/checklist.md` (fault, observed symptoms, tools/order used, root cause, fix, injected/fixed by, time taken).

---

## P4 — Bonus Tasks (Start Bonus 1 ONLY After P1 Is Complete)

### Bonus 1 — End-to-End TLS on VM1 → VM2 Hop *(Not Started)*
- [ ] **1. Before capture (VM2):** Run `sudo tcpdump -i ens37 -A -s 0 port 8000` on VM2 while hitting `https://192.168.67.10/api/v1/health` to capture readable plaintext HTTP traffic.
- [ ] **2. Generate VM2 TLS cert & enable Uvicorn TLS:** Create `/etc/ssl/lab/api.key` (`chmod 600`) and `/etc/ssl/lab/api.crt` (`CN=api.lab.local`, `SAN=DNS:api.lab.local,IP:192.168.67.20`) on VM2; update `/etc/systemd/system/clinic-api.service` with `--ssl-keyfile` / `--ssl-certfile` and restart `clinic-api`.
- [ ] **3. Configure VM1 upstream HTTPS:** Copy `api.crt` to VM1 `/etc/ssl/lab/api.crt`, apply `infra/nginx/vm1-lab-bonus.conf` (`proxy_pass https://api.lab.local:8000` + `proxy_ssl_verify on`), test `sudo nginx -t`, and reload Nginx.
- [ ] **4. After capture (VM2):** Re-run the same `tcpdump` command and screenshot encrypted, unreadable TLS frames.

### Bonus 2 — ModSecurity + OWASP CRS on VM1 *(Active — Needs Screenshots Only)*
- [ ] **Capture WAF block evidence:** Run `curl -vk "https://192.168.67.10/api/v1/appointments?q=%27%20OR%201%3D1%20--"` (`403 Forbidden`) and screenshot VM1 `/var/log/nginx/error.log` / `/var/log/modsec_audit.log` showing OWASP CRS rule `949110` with `bscs25067-web` visible in the prompt.

---

## P5 — Final Submission & Viva

- [ ] **Compile PDF Report (`Project01_BSCS25067_BSCS25079.pdf`):** Include all annotated screenshots (hostnames visible), addressing table, firewall test table, VM vs. Docker comparison table, 6-fault break-and-fix table, all Parts 2–5 written answers, Bonus 1 & 2 evidence, Git repository link, and individual contribution statements (zero real secrets).
- [ ] **Build ZIP Archive (`Project01_BSCS25067_BSCS25079.zip`):** Include frontend & backend source code, Nginx configs, `backend/Dockerfile`, `docker-compose.yml`, and saved VM1 & VM2 `ufw status` outputs. Verify **strictly NO** `.env`, `*.key`, `*.crt`, `node_modules/`, or `.venv/` files exist in the ZIP.
- [ ] **Rehearse 30-Minute Partner Viva:** Confirm both Abdullah and Aashir can explain every Nginx block, UFW rule, SQLAlchemy query, Argon2id/AES-GCM flow, JWT cookie flag, and Docker NAT rule, and perform a live change in the lab.
