# Report Section: Part 6 — Break and Fix Troubleshooting

**Project:** Clinic Patient Appointment & Intake Portal (`192.168.67.0/24`)  
**Partner A:** Abdullah Saeed (`BSCS25067` — VM1 `bscs25067-web`)  
**Partner B:** Muhammad Aashir Khan (`BSCS25079` — VM2 `bscs25067-api`)

---

## 6.1 Layer-by-Layer Troubleshooting Methodology

Every fault was diagnosed strictly from the bottom of the TCP/IP stack upward (`Link/IP → Transport/Firewall → TLS/Application`) rather than guessing:

1. **Layer 3 — Link & IP Routing (`ping`, `ip route get`, `ip -br addr`):** Verify subnet masks (`/24`), interface state, and whether packets route directly on-link (`dev ens34` / `ens37`) or get misdirected out the NAT default gateway (`via 172.16.33.2 dev ens33`, noticeable via `ttl=128` and wrong source IP `172.16.33.133`).
2. **Layer 4 — Transport & Stateful Firewall (`nc -vz`, `sudo ss -tulnp`, `sudo ufw status numbered`):** Distinguish **`Connection refused`** (TCP `RST` — packet passed UFW, but no process is bound to that `IP:port`) from **`Connection timed out`** (packet silently `DROP`ped by a UFW rule before reaching any socket).
3. **Layer 6/7 — TLS & Application (`curl -v`, `openssl x509`, Nginx configs/logs, PostgreSQL & `systemd` logs):** Inspect certificate CN/SAN matching (`curl (60)` without `-k`), reverse-proxy `proxy_pass` ports, HTTP status envelopes (`502`, `504`, `500` with `db_reachable: false`), and database authentication logs (`/var/log/postgresql/*.log`).

> **Pair Execution Note:** Abdullah Saeed (`BSCS25067`) injected **Faults #1–#3** on VM1 (`bscs25067-web`) while Muhammad Aashir Khan (`BSCS25079`) diagnosed and fixed them; Muhammad Aashir Khan (`BSCS25079`) injected **Faults #4–#6** on VM2 (`bscs25067-api`) while Abdullah Saeed (`BSCS25067`) diagnosed and fixed them.

---

## 6.2 Six-Fault Break-and-Fix Table

| # | Injected By → Fixed By | Fault | Symptom | Tools Used (In Layer Order) | Root Cause | Fix | Time Taken |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **1** | **Abdullah** → **Aashir** | Wrong subnet mask (`/28` instead of `/24`) on VM1 lab NIC `ens34` | Static frontend loads on `https://192.168.67.10/`, but `/api/v1/health` hangs and times out (`curl` timeout / `504 Gateway Time-out`). | 1. `ping 192.168.67.20` (`ttl=128` instead of `64`!)<br/>2. `ip route get 192.168.67.20`<br/>3. `ip -br addr show ens34`<br/>4. `curl -sk .../health` | `ens34` had `192.168.67.10/28` (`.1–.14` only), excluding `.20`. `ip route get 192.168.67.20` showed traffic routing `via 172.16.33.2 dev ens33 src 172.16.33.133`, causing VM2 UFW (`ALLOW IN 192.168.67.10`) to drop TCP `:8000`. | Restored `192.168.67.10/24` on `ens34` (`sudo ip addr` / `sudo netplan apply`); verified on-link route and `200 OK` on `/api/v1/health`. | `4 min` |
| **2** | **Abdullah** → **Aashir** | Wrong upstream port (`:8001` instead of `:8000`) in VM1 Nginx `proxy_pass` | API requests to `https://192.168.67.10/api/*` fail/time out while VM2 FastAPI is healthy on `:8000`. | 1. `ping 192.168.67.20`<br/>2. `nc -vz 192.168.67.20 8000` (`succeeded!`)<br/>3. `grep -n proxy_pass /etc/nginx/sites-enabled/*`<br/>4. `/var/log/nginx/error.log` | Lines 30 & 44 of VM1's Nginx site config pointed `proxy_pass` to `http://api.lab.local:8001;` while Uvicorn listened on `:8000` (and VM2 UFW dropped `:8001`). | Restored `proxy_pass http://api.lab.local:8000;` in `/etc/nginx/sites-available/clinic-lab`, ran `sudo nginx -t && sudo systemctl reload nginx`, verified `200 OK`. | `3 min` |
| **3** | **Abdullah** → **Aashir** | TLS certificate CN/SAN mismatch on VM1 (`CN=wrong.lab.local`) | Strict TLS client `curl -v --cacert web.crt https://bscs25067-web/api/v1/health` (without `-k`) aborts with `curl: (60) SSL certificate problem`, whereas `-k` works. | 1. `ping 192.168.67.10`<br/>2. `nc -vz 192.168.67.10 443`<br/>3. `curl -v --cacert ...` (no `-k`)<br/>4. `openssl x509 -in /etc/ssl/lab/web.crt -noout -subject -ext subjectAltName` | VM1 was serving a certificate with `subject=CN = wrong.lab.local` and `DNS:wrong.lab.local`, failing certificate trust and SAN verification for `bscs25067-web`. | Restored valid `/etc/ssl/lab/web.crt` & `web.key` (`CN=bscs25067-web`, `SAN=DNS:bscs25067-web,IP:192.168.67.10`), reloaded Nginx, verified `--cacert` returns `200 OK`. | `4 min` |
| **4** | **Aashir** → **Abdullah** | FastAPI backend bound to `127.0.0.1` instead of `192.168.67.20` on VM2 | `https://192.168.67.10/api/v1/health` immediately returns `HTTP/1.1 502 Bad Gateway` from Nginx. | 1. `ping 192.168.67.20`<br/>2. `nc -vz 192.168.67.20 8000` (`Connection refused`)<br/>3. `sudo ss -tulnp \| grep 8000` on VM2<br/>4. `curl -sk -i .../health` | `clinic-api.service` started Uvicorn with `--host 127.0.0.1` (`LISTEN 127.0.0.1:8000`), so VM2's TCP stack rejected external packets from `.10` with TCP `RST` (`Connection refused`). | Restored `--host 192.168.67.20` in `/etc/systemd/system/clinic-api.service`, ran `sudo systemctl daemon-reload && sudo systemctl restart clinic-api`, verified `192.168.67.20:8000` and `200 OK`. | `3 min` |
| **5** | **Aashir** → **Abdullah** | UFW `deny 8000/tcp` rule inserted at `[2]` before `[3] allow from 192.168.67.10` on VM2 | `https://192.168.67.10/api/v1/health` hangs and times out (`curl (28)` / `504`) despite `uvicorn` listening on `192.168.67.20:8000`. | 1. `ping 192.168.67.20`<br/>2. `nc -vz -w 3 192.168.67.20 8000` (`timed out`)<br/>3. `sudo ss -tulnp \| grep 8000`<br/>4. `sudo ufw status numbered` | Rule `[2] 8000/tcp DENY IN Anywhere` preceded `[3] 8000/tcp ALLOW IN 192.168.67.10`; first-match-wins evaluation dropped `SYN` packets before rule `[3]`. | Deleted shadowing rule via `sudo ufw --force delete deny 8000/tcp`, verified `[1] 22/tcp` & `[2] 8000/tcp` order, and confirmed `/api/v1/health` `200 OK`. | `4 min` |
| **6** | **Aashir** → **Abdullah** | Wrong PostgreSQL password in VM2 backend `.env` (`DATABASE_URL`) | `GET https://192.168.67.10/api/v1/health` returns `500 Internal Server Error` with `{"code":"DB_UNREACHABLE", ..., "db_reachable":false}`. | 1. `ping 192.168.67.20`<br/>2. `nc -vz 192.168.67.20 8000` & `sudo ss -tulnp \| grep 5432`<br/>3. `curl -sk -i .../health`<br/>4. `sudo tail /var/log/postgresql/*.log` | PostgreSQL was listening on `127.0.0.1:5432`, but log showed `FATAL: password authentication failed for user "clinic_app"` (`pg_hba.conf` line 125 `scram-sha-256`). | Restored valid `DATABASE_URL` password in VM2 `.env`, ran `sudo systemctl restart clinic-api`, and verified `200 OK` with `"db_reachable": true`. | `3 min` |

---

## 6.3 Key Diagnostic Evidence Excerpts (Sanitized)

- **Fault #1 (L3 Subnet `/28` Misroute via NAT Gateway):**
  ```text
  192.168.67.20 via 172.16.33.2 dev ens33 src 172.16.33.133 uid 1000
  ens34            UP             192.168.67.10/28 fe80::20c:29ff:fe2e:4081/64
  ```
- **Fault #4 (`127.0.0.1` Socket Bind -> TCP `RST` `Connection refused` -> `502`):**
  ```text
  HTTP/1.1 502 Bad Gateway
  nc: connect to 192.168.67.20 port 8000 (tcp) failed: Connection refused
  tcp   LISTEN 0      2048             127.0.0.1:8000      0.0.0.0:*    users:(("uvicorn",pid=3895,fd=13))
  ```
- **Fault #5 (UFW Rule Order Shadowing -> `DROP` Timeout):**
  ```text
  [ 1] 22/tcp                     ALLOW IN    192.168.67.1
  [ 2] 8000/tcp                   DENY IN     Anywhere
  [ 3] 8000/tcp                   ALLOW IN    192.168.67.10
  ```
- **Fault #6 (PostgreSQL `scram-sha-256` Auth Failure -> `500` `db_reachable: false`):**
  ```text
  HTTP/1.1 500 Internal Server Error
  {"status":"error","error":{"code":"DB_UNREACHABLE","message":"Database connectivity check failed."},"data":{"hostname":"bscs25067-api","ip":"192.168.67.20","db_reachable":false}}
  FATAL:  password authentication failed for user "clinic_app"
  DETAIL: Connection matched file "/etc/postgresql/16/main/pg_hba.conf" line 125: "host all all 127.0.0.1/32 scram-sha-256"
  ```
