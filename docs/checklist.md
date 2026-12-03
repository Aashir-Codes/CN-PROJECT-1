# Partner Progress & Submission Checklist

**Project:** Clinic Patient Appointment & Intake Portal (`192.168.67.0/24`)  
**Partner A:** Abdullah Saeed (`BSCS25067` — Frontend / VM1)  
**Partner B:** Muhammad Aashir Khan (`BSCS25079` — Backend / VM2)

> [!TIP]
> **Actionable Fix & Priority Queue:** See [priority-checklist.md](./priority-checklist.md) for the prioritized `P0`–`P5` execution order derived from live VM verification.

---

## 0. Non-Negotiable Ground Rules Audit (Check Continuously!)

- [x] **Hostnames set & visible in EVERY terminal screenshot:** `bscs25067-web`, `bscs25067-api`, `bscs25067-docker` (`sudo hostnamectl set-hostname <name>`). *(Verified across all VM1, VM2, and VM3 screenshots with 100% opaque terminals.)*
- [x] **JWT in cookies ONLY:** `Set-Cookie: access_token=...; HttpOnly; Secure; SameSite=Lax` (zero `localStorage`, zero `Authorization: Bearer`). *(Verified in backend/frontend code, `pytest`, and VM3 `curl` output; VM1/VM2 live `curl -v`/DevTools screenshot tracked in Phase 3.)*
- [x] **PostgreSQL from Part 2 onward:** No SQLite on VM2 or Docker; VM2 PostgreSQL bound strictly to `127.0.0.1:5432`. *(Both VM2 `127.0.0.1:5432` and VM3 Docker `clinic-db` verified.)*
- [ ] **Zero real secrets in Git, ZIP, or PDF:** `.env`, `*.key`, `*.crt`, `node_modules/`, `.venv/` ignored; only `.env.example` committed. *(Git working tree & history verified clean; re-verify ZIP & PDF before submission.)*
- [x] **Regular Git commits from BOTH partners** under their own Git accounts. *(`Aashir-Codes` and `Abdullah Saeed` both committing regularly.)*
- [x] **UFW disabled on VM3 (`bscs25067-docker`).** *(Verified `ENABLED=no` / `Status: inactive` on VM3.)*
- [x] **Health endpoint IP accurate:** Reads `LAB_IP` from `.env` or lab NIC (never `127.0.1.1`). *(Verified in `backend/app/routers/health.py`, live VM2 `192.168.67.20`, and live VM3 `192.168.67.30`.)*

---

## Phase 0: Architecture, Schema & API Contract Documentation

- [x] Author project PRD, system architecture & network design doc, database schema (`users`, `appointments`), locked-in REST API contract (`/api/v1`), and partner checklist (`9576cb6`, `c7b513d` — Aashir).

---

## Phase 1: Full-Stack Application Development (Part 1)

### Abdullah Saeed (`BSCS25067` — Frontend)
- [x] Scaffold React + Vite + TypeScript + Tailwind CSS v4 app in `frontend/` (`316dc8c`, `ae7d254`).
- [x] Build shared navigation shell (`src/components/Layout.tsx`) and React Router setup (`src/App.tsx`) (`782c43d`, `2b7a0ec`).
- [x] Build UI layouts for all 5 required pages (`782c43d`, `2b7a0ec`):
  - [x] `/register` (`src/pages/RegisterPage.tsx` — patient sign-up form layout)
  - [x] `/login` (`src/pages/LoginPage.tsx` — sign-in form layout)
  - [x] `/change-password` (`src/pages/ChangePasswordPage.tsx` — current + new password form layout)
  - [x] `/appointments` (`src/pages/AppointmentsPage.tsx` — 4-field intake form + bookings list UI)
  - [x] `/admin` (`src/pages/AdminPage.tsx` — summary cards + all patients' appointments table UI)
- [x] Add relative `/api` proxy (`http://127.0.0.1:8000`) in `frontend/vite.config.ts` for local dev (`54f0792`, `7e318b2`).
- [x] Implement `src/api/client.ts` using Axios (`withCredentials: true`, cookie-only auth, error normalization) (`54f0792`, `7046395`, `7e318b2`).
- [x] Implement `src/context/AuthContext.tsx` hydrating state via `GET /api/v1/auth/me` + logout action + route guards (`src/components/ProtectedRoute.tsx`) (`54f0792`, `7046395`, `7e318b2`).
- [x] Wire `/register` form submission & inline `400` validation / `EMAIL_ALREADY_EXISTS` error handling (`7046395`, `7e318b2`).
- [x] Wire `/login` form submission & explicit error banners for `401 Invalid credentials` and `429 Too many attempts` (`7046395`, `7e318b2`).
- [x] Wire `/change-password` form submission to `PATCH /api/v1/auth/change-password` with feedback banners (`7046395`, `7e318b2`).
- [x] Wire `/appointments` page to live API (`GET/POST /api/v1/appointments`, Reschedule & Cancel via `PATCH /api/v1/appointments/{id}`) replacing hardcoded sample cards (`7046395`, `7e318b2`).
- [x] Wire `/admin` portal to live API (`GET /api/v1/admin/appointments`, status dropdown `PATCH`, Delete `DELETE` for `cancelled` records) replacing hardcoded sample rows (`7046395`, `7e318b2`).
- [x] Verify clean production build (`npm run build` outputs `dist/`).

### Muhammad Aashir Khan (`BSCS25079` — Backend & DB)
- [x] Scaffold FastAPI project in `backend/` (`main.py`, `config.py`, `database.py`, `models.py`, `schemas.py`, `security.py`, `deps.py`, `routers/`).
- [x] Define SQLAlchemy 2.x ORM models (`users`, `appointments`) — zero raw string-concatenated SQL.
- [x] Implement Argon2id password hashing (`argon2-cffi`) and AES-256-GCM field encryption (fresh 12-byte `os.urandom(12)` nonce per write).
- [x] Implement HS256 JWT (`30m` expiry) issued in `access_token` (`HttpOnly; Secure; SameSite=Lax`) cookie + RBAC dependencies (`401`/`403`).
- [x] Implement strict Pydantic v2 schemas + global error handler returning `400` in unified JSON envelope.
- [x] Implement all 13 endpoints matching [api-contract.md](./api-contract.md) (including `/api/v1/health` with `LAB_IP`).
- [x] Implement `backend/scripts/seed_admin.py` reading `ADMIN_EMAIL` and `ADMIN_PASSWORD` from `.env`.
- [x] Create root `.gitignore` and `backend/.env.example` with placeholders only.

### Phase 1 Joint Milestone
- [x] Full app runs end-to-end locally; all 5 SPA pages, 13 endpoints, and all status codes (`200`, `201`, `400`, `401`, `403`, `404`, `500`) verified (`8354b40`).

---

## Phase 2: Two-VM Deployment on VMware (Part 2)

### Abdullah Saeed (`BSCS25067` — VM1: `bscs25067-web`, `192.168.67.10`)
- [x] Configure VMware Host-Only network (`192.168.67.0/24`, DHCP unticked, host = `.1`) (`8bda855`, `62c47fd`).
- [x] Provision Ubuntu Server VM1 with 2 NICs (NAT + Host-Only) and hostname `bscs25067-web`.
- [x] Configure Netplan static IP `192.168.67.10/24` (`infra/netplan/vm1-netplan.yaml`; no gateway; disable cloud-init network reset if needed).
- [x] Add `192.168.67.20 api.lab.local` to `/etc/hosts`.
- [x] Deploy React `dist/` to `/var/www/app/` via `scp`.
- [x] Configure Nginx serving `/var/www/app/` and proxying `/api/` to `http://api.lab.local:8000` (`infra/nginx/vm1-lab-part2-http.conf`).

### Muhammad Aashir Khan (`BSCS25079` — VM2: `bscs25067-api`, `192.168.67.20`)
- [x] Provision Ubuntu Server VM2 with 2 NICs (NAT + Host-Only) and hostname `bscs25067-api`.
- [x] Configure Netplan static IP `192.168.67.20/24` (`infra/netplan/vm2-netplan.yaml`; no gateway).
- [x] Configure PostgreSQL: `listen_addresses = 'localhost'`, `scram-sha-256` for `127.0.0.1/32`, dedicated least-privilege DB user `clinic_app`.
- [x] Deploy FastAPI + run `seed_admin.py` and configure `clinic-api.service` (`infra/systemd/clinic-api.service`) listening on `192.168.67.20:8000` with `--proxy-headers --forwarded-allow-ips="192.168.67.10,172.16.0.0/12"`.

### Phase 2 Joint Milestone (Capture Plain-HTTP VM1→VM2 Evidence!)
- [x] Capture `ip addr`, `ip route`, `ip neigh`, bidirectional `ping`, `ss -tulnp` on VM1 & VM2 (for PDF report). *(`vm1-ip-addr.png`, `vm1-ip-route.png`, `vm1-ip-neigh.png`, `vm1-ss-tulnp.png`, `vm2-net-sockets.png`, and `vm2-peer-ping-neigh.png` all captured with live MACs & hostnames.)*
- [x] Verify `GET /api/v1/health` through VM1 returns `hostname: "bscs25067-api"`, `ip: "192.168.67.20"`, `db_reachable: true` *(Verified `200 OK` and captured in `part3-tls-cacert-verified.png` & `part3-tls-curl-vk.png`.)*

---

## Phase 3: TLS, Login Rate Limiting & UFW Hardening (Parts 3–4)

### Abdullah Saeed (`BSCS25067` — VM1 TLS, Rate Limit & UFW)
- [x] Generate OpenSSL self-signed cert `/etc/ssl/lab/web.crt` & `web.key` (`chmod 600`) with `CN=bscs25067-web` and `SAN=DNS:bscs25067-web,IP:192.168.67.10` (`a8f0289`).
- [x] Configure Nginx `TLSv1.2 TLSv1.3` on `:443` and Port `80 → 301` HTTPS redirect (`infra/nginx/vm1-lab.conf`).
- [x] Configure login rate limit (`rate=5r/m`, `burst=3 nodelay`, `429`) on `location = /api/v1/auth/login` (`infra/nginx/vm1-lab.conf`).
- [x] Configure VM1 UFW (allow `22/tcp` from `.1`, `443/tcp` anywhere, `80/tcp` anywhere; default deny incoming).
- [x] Save sanitized Nginx & UFW outputs to `infra/nginx/vm1-lab.conf` and `infra/ufw/` (`vm1-lab.conf` and `infra/ufw/vm1-ufw.txt` saved; `72b9535`).

### Muhammad Aashir Khan (`BSCS25079` — VM2 UFW, Nmap & Crypto Proof)
- [x] Configure VM2 UFW (allow `22/tcp` from `.1`, `8000/tcp` from `.10` ONLY; NO rule for `5432/tcp`; default deny incoming).
- [x] Run `nmap -Pn -p 22,80,443,8000,5432` **before and after** UFW from Host PC (`.1`) and VM3 (`.30`) and record results table *(All before/after `nmap` scans from `.1`, non-admin `nmap` from `.30` in `vm3-nmap-nonadmin.png`, UFW status screenshots on both VMs, and 7-row Firewall Test Table in [report-parts-2-4.md](./report-parts-2-4.md) completed).*
- [x] Capture raw PostgreSQL row (`password_hash` + `medical_notes_enc`) next to decrypted API JSON response (`part3-db-encryption-proof.png`).
- [x] Capture `Set-Cookie` flags (`HttpOnly`, `Secure`, `SameSite=Lax`) in `curl -v` (`part3-jwt-cookie-curl.png`) & Browser DevTools (`part3-jwt-cookie-devtools.png`) + decoded JWT payload.
- [x] Save VM2 UFW output to `infra/ufw/` (`vm2-ufw-status-verbose.txt` & `vm2-ufw-status-numbered.txt`).

### Phase 3 Joint Milestone
- [x] Screenshot `curl -vk`, `openssl s_client`, `curl -v --cacert`, `429` loop + matching Nginx logs, `401`/`403` vs. firewall block comparison, and all Part 2–4 plain-HTTP VM1→VM2 screenshots **BEFORE starting Bonus tasks**. *(All Part 2–4 screenshots captured in `docs/Screenshots/` and written answers/tables authored in [report-parts-2-4.md](./report-parts-2-4.md).)*

---

## Phase 4: Docker Deployment on VM3 (Part 5)

### Abdullah Saeed (`BSCS25067` — VM3 Setup, Web Container & Inspection)
- [x] Provision VM3 (`bscs25067-docker`, `192.168.67.30/24`, **UFW DISABLED**) with Docker Engine. *(Verified `ENABLED=no` and Docker Compose stack running on `lab-net`.)*
- [x] Generate VM3 self-signed cert (`CN=bscs25067-docker`, `SAN=DNS:bscs25067-docker,IP:192.168.67.30`). *(Verified at `/etc/ssl/lab/docker.crt` & `docker.key`.)*
- [x] Create `infra/nginx/docker-nginx.conf` serving compiled React `dist/` with TLS 1.2/1.3 + `429` login rate limit, proxying `/api/` to `http://api:8000`.
- [x] Capture `docker network ls`, `docker network inspect lab-net`, `docker exec <web> getent hosts api`, `docker exec <web> getent hosts db`, `ip addr show`, `sudo iptables -t nat -L -n -v`. *(All captured cleanly with an opaque terminal and consistent live IDs `br-aee8f9868e1c` / `43ea1175b7da` in `docs/Screenshots/vm3-*.png`.)*

### Muhammad Aashir Khan (`BSCS25079` — API Dockerfile, Compose & Tests)
- [x] Create `backend/Dockerfile` (runs purely from image — zero host source bind-mount).
- [x] Create `docker-compose.yml` (`web` publishing `443:443` only, `depends_on: [api]`; `api` no published ports; `db` `postgres:16-alpine` with `pgdata:/var/lib/postgresql/data`, no published ports; fixed network `name: lab-net`).
- [x] Verify DB persistence across container restarts (`docker compose down && docker compose up -d`). *(Verified via `vm3-db-persistence.png`.)*
- [x] Capture port-isolation proof (`nc -vz` / `nmap` showing `8000` & `5432` closed on `.30`) and repeat Part 1 login / rate-limit / `401` / `403` tests. *(Captured in `vm3-local-isolation-health.png`, `vm3-remote-port-isolation.png`, `vm3-auth-401-403.png`, and `vm3-login-ratelimit-429.png`.)*

### Phase 4 Joint Milestone
- [x] Docker stack passes all functional & security tests; VM vs. Docker comparison table completed. *(All VM3 screenshots verified and 5-row comparison table + written answers authored in [report-part-5.md](./report-part-5.md).)*

---

## Phase 5: Break & Fix Troubleshooting (Part 6)

> Inject faults secretly from the **VMware console** (never over SSH), one at a time, while the other partner looks away.

### Fault Pool Reference (Pick 3 Distinct Faults Each)
1. Bind FastAPI to `127.0.0.1` instead of `192.168.67.20`.
2. Wrong DB user/host or wrong DB password (`/api/v1/health` reports `db_reachable: false`).
3. Wrong subnet mask on a VM's lab NIC (e.g., `/30` instead of `/24`).
4. UFW rule with wrong source IP, or a `deny` rule placed before an `allow` rule.
5. Certificate CN/SAN mismatch (fails `curl -v --cacert` without `-k`).
6. Wrong port in Nginx `proxy_pass`, or stopped `clinic-api` systemd service.
7. Login rate limit set too strict, or changed `JWT_SECRET` so existing tokens fail with `401`.

### 6-Fault Break-and-Fix Log

| # | Injected By | Diagnosed & Fixed By | Fault Description | Observed Symptoms | Tools Used (Layer Order) | Root Cause & Fix | Time Taken | Status |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| 1 | Abdullah | Aashir | Wrong subnet mask (`/28` instead of `/24`) on VM1 `ens34` | SPA loads on `:443`, `/api/v1/health` times out (`504` / `curl` timeout) | `ping` (`ttl=128`) → `ip route get 192.168.67.20` → `ip -br addr show ens34` → `curl` | `192.168.67.10/28` excluded `.20`, routing via NAT `172.16.33.2` (`src 172.16.33.133`, dropped by VM2 UFW); restored `192.168.67.10/24` on `ens34` | `4 min` | [x] |
| 2 | Abdullah | Aashir | Wrong port (`:8001` instead of `:8000`) in VM1 Nginx `proxy_pass` | `/api/*` requests fail/time out while VM2 `:8000` is up | `ping` → `nc -vz 192.168.67.20 8000` → `grep proxy_pass` & Nginx `error.log` | `proxy_pass http://api.lab.local:8001;` on lines 30 & 44; restored `:8000` and reloaded Nginx | `3 min` | [x] |
| 3 | Abdullah | Aashir | Certificate CN/SAN mismatch on VM1 (`CN=wrong.lab.local`) | `curl -v --cacert` (no `-k`) fails with `curl: (60)`, while `-k` works | `ping` → `nc -vz :443` → `curl -v --cacert` → `openssl x509 -noout -subject -ext subjectAltName` | Cert had `CN=wrong.lab.local` / `DNS:wrong.lab.local`; restored valid `bscs25067-web` cert & reloaded Nginx | `4 min` | [x] |
| 4 | Aashir | Abdullah | FastAPI bound to `127.0.0.1` instead of `192.168.67.20` on VM2 | `/api/v1/health` returns instant `502 Bad Gateway` | `ping` → `nc -vz 192.168.67.20 8000` (`Connection refused`) → `sudo ss -tulnp` → `curl` | `clinic-api.service` bound `--host 127.0.0.1` (`lo` only); restored `--host 192.168.67.20` & restarted `clinic-api` | `3 min` | [x] |
| 5 | Aashir | Abdullah | UFW `deny 8000/tcp` placed at `[2]` before `[3] allow from .10` on VM2 | `/api/v1/health` times out (`curl (28)`) while `uvicorn` listens on `.20:8000` | `ping` → `nc -vz -w 3 :8000` (`timed out`) → `sudo ss -tulnp` → `sudo ufw status numbered` | Rule `[2] DENY IN Anywhere` shadowed `[3] ALLOW IN 192.168.67.10`; deleted shadowing rule (`ufw delete deny 8000/tcp`) | `4 min` | [x] |
| 6 | Aashir | Abdullah | Wrong PostgreSQL password in VM2 backend `.env` (`DATABASE_URL`) | `/api/v1/health` returns `500` with `"db_reachable": false` (`DB_UNREACHABLE`) | `ping` → `nc -vz :8000` & `ss -tulnp :5432` → `curl -sk -i .../health` → PostgreSQL log | `FATAL: password authentication failed for user "clinic_app"` (`scram-sha-256`); restored `.env` password & restarted `clinic-api` | `3 min` | [x] |

---

## Phase 6: Bonus Tasks & Final Submission

> [!IMPORTANT]
> Start Bonus 1 & Bonus 2 **only after** all screenshots for Parts 2, 3, and 4 are finalized!

### Bonus 1: End-to-End TLS on VM1 → VM2 Hop
- [x] **Aashir (VM2):** Capture "Before" plaintext `tcpdump -i <lab-iface> -A -s 0 port 8000` while Abdullah hits `https://192.168.67.10/api/v1/health` (`bonus1-tcpdump-before-http.png`).
- [x] **Aashir (VM2):** Generate `/etc/ssl/lab/api.key` (`chmod 600`, `aashir:aashir`) & `/etc/ssl/lab/api.crt` (`CN=api.lab.local`, `SAN=DNS:api.lab.local,IP:192.168.67.20`) and enable `--ssl-keyfile` / `--ssl-certfile` in `clinic-api.service`.
- [x] **Abdullah (VM1):** Copy `api.crt` to VM1, switch `proxy_pass` to `https://api.lab.local:8000;`, enable `proxy_ssl_trusted_certificate`, `proxy_ssl_verify on`, `proxy_ssl_verify_depth 1`, `proxy_ssl_server_name on`, `proxy_ssl_protocols TLSv1.2 TLSv1.3;`, reload Nginx, save to `infra/nginx/vm1-lab-bonus.conf`.
- [x] **Both:** Re-run identical `tcpdump` capture on VM2 and screenshot unreadable encrypted TLS frames (`bonus1-tcpdump-after-https.png`, documented in [report-bonuses.md](./report-bonuses.md)).

### Bonus 2: ModSecurity + OWASP CRS on VM1 Nginx
- [x] **Abdullah (VM1):** Install `libmodsecurity3` + Nginx ModSecurity connector + OWASP CRS; enable `modsecurity on;` and `SecRuleEngine On`. *(Verified active on VM1 Nginx with `SecRuleEngine On` and `/usr/share/modsecurity-crs/rules/REQUEST-900-CLINIC-API.conf` allowing `PATCH`/`DELETE`; normal API flows `201`/`200` pass while SQLi probes are blocked with `403` via OWASP CRS rule `949110`.)*
- [x] **Aashir (Client) + Abdullah (VM1 Logs):** Send `curl -vk "https://192.168.67.10/api/v1/appointments?q=%27%20OR%201%3D1%20--"`; screenshot `403 Forbidden` response + matching ModSecurity audit/error log entry with triggered OWASP CRS rule ID (`bonus2-waf-sqli-block.png`, documented in [report-bonuses.md](./report-bonuses.md)).

---

## Final Submission & Viva Readiness

### PDF Report (`Project01_BSCS25067_BSCS25079.pdf`)
- [ ] Every terminal screenshot clearly shows `bscs25067-web`, `bscs25067-api`, or `bscs25067-docker`.
- [ ] Addressing table + `ip addr`, `ip route`, `ip neigh`, `ping`, `ss -tulnp` + Part 2 written answers.
- [ ] REST API `curl -v` + Nginx/FastAPI logs + `401`/`403` vs. firewall block comparison.
- [ ] Cookie flags (`Secure`, `HttpOnly`, `SameSite`) in `curl -v` & DevTools + decoded JWT + note on signed vs. encrypted.
- [ ] Raw PostgreSQL row (`password_hash` + `medical_notes_enc`) next to decrypted API JSON response.
- [ ] Login rate-limit `curl` loop showing `429` + matching Nginx log lines.
- [ ] TLS verification (`curl -vk`, `openssl s_client`, `curl -v --cacert`) + Part 3 written answers.
- [ ] `ufw status verbose` & `numbered` (both VMs) + before/after `nmap` test table + Part 4 written answers.
- [ ] Docker inspection (`network ls/inspect`, `getent hosts`, `ip addr`, `iptables -t nat`) + VM vs. Docker table + Part 5 written answers.
- [ ] Break-and-Fix table (6 faults, who injected/fixed, time taken, tool order).
- [ ] Bonus 1 (VM1→VM2 TLS config + before/after `tcpdump`) & Bonus 2 (ModSecurity + OWASP CRS blocking `' OR 1=1 --`).
- [ ] Shared Git repo link + individual contribution statements for Abdullah Saeed (`BSCS25067`) and Muhammad Aashir Khan (`BSCS25079`).

### ZIP Archive (`Project01_BSCS25067_BSCS25079.zip`)
- [ ] Contains frontend & backend source code (**NO** `.env`, **NO** `*.key`, **NO** `node_modules/`, **NO** `.venv/`).
- [ ] Contains Nginx configs, `Dockerfile`, `docker-compose.yml`, and saved `ufw status` outputs from VM1 & VM2.

### Viva Readiness (30-Minute Partner Walkthrough)
- [ ] Both Abdullah and Aashir can explain every Nginx block, UFW rule, SQLAlchemy query, Argon2id/AES-GCM flow, JWT cookie flag, and Docker NAT rule.
- [ ] Both can perform a live change in the lab (e.g., `sudo ufw allow from <IP> to any port <P> proto tcp`).
