# Report Section: Bonus Tasks (End-to-End Backend TLS & ModSecurity WAF)

**Project:** Clinic Patient Appointment & Intake Portal (`192.168.67.0/24`)  
**Partner A:** Abdullah Saeed (`BSCS25067` — VM1 Nginx Verified HTTPS Upstream & ModSecurity + OWASP CRS)  
**Partner B:** Muhammad Aashir Khan (`BSCS25079` — VM2 Uvicorn TLS Certificate/Service & `tcpdump` Packet Analysis)

---

## Bonus 1 — Protecting the VM1-to-VM2 Hop with Verified End-to-End TLS

### 1. Threat Model & "Before" Packet Capture (`bonus1-tcpdump-before-http.png`)
In Parts 2–4, client-to-VM1 traffic is encrypted over HTTPS (`:443`), but Nginx forwards `/api/` requests across the private `192.168.67.0/24` network to `http://api.lab.local:8000` in cleartext HTTP. Running `sudo tcpdump -i ens37 -A -s 0 port 8000` on `bscs25067-api` (`192.168.67.20`) while requesting `https://192.168.67.10/api/v1/health` exposes every HTTP header and JSON payload in readable ASCII (`GET /api/v1/health HTTP/1.1`, `X-Forwarded-Proto: https`, and `{"status":"ok","data":{"hostname":"bscs25067-api","ip":"192.168.67.20","db_reachable":true}}`). On live endpoints, an on-subnet attacker could sniff plaintext login passwords, `access_token` JWT cookies, and decrypted `medical_notes`.

### 2. Implementation (VM2 Backend TLS + VM1 Verified HTTPS Reverse Proxy)
1. **VM2 (`bscs25067-api` — `192.168.67.20`):**
   - Generated `/etc/ssl/lab/api.key` (`chown aashir:aashir`, `chmod 600`) and `/etc/ssl/lab/api.crt` (`CN=api.lab.local`, `SAN=DNS:api.lab.local,IP:192.168.67.20`, `basicConstraints=critical,CA:TRUE`).
   - Updated `/etc/systemd/system/clinic-api.service` to serve Uvicorn over TLS on `192.168.67.20:8000`:
     ```ini
     ExecStart=/home/aashir/CN-PROJECT-1/backend/.venv/bin/uvicorn app.main:app \
         --host 192.168.67.20 \
         --port 8000 \
         --proxy-headers \
         --forwarded-allow-ips="192.168.67.10,172.16.0.0/12" \
         --ssl-keyfile /etc/ssl/lab/api.key \
         --ssl-certfile /etc/ssl/lab/api.crt
     ```
2. **VM1 (`bscs25067-web` — `192.168.67.10`):**
   - Copied `/etc/ssl/lab/api.crt` from VM2 to VM1 (`/etc/ssl/lab/api.crt`) as the pinned upstream trust anchor.
   - Switched both Nginx `proxy_pass` blocks (`location = /api/v1/auth/login` and `location /api/`) to `https://api.lab.local:8000;` with strict upstream certificate verification (`infra/nginx/vm1-lab-bonus.conf`):
     ```nginx
     proxy_pass https://api.lab.local:8000;
     proxy_ssl_trusted_certificate /etc/ssl/lab/api.crt;
     proxy_ssl_verify on;
     proxy_ssl_verify_depth 1;
     proxy_ssl_server_name on;
     proxy_ssl_protocols TLSv1.2 TLSv1.3;
     ```
   - Because `proxy_ssl_verify on` and `proxy_ssl_server_name on` are enabled, Nginx sends SNI `api.lab.local` during the upstream TLS 1.3 handshake and cryptographically verifies VM2's certificate signature and SAN (`DNS:api.lab.local`) before forwarding any HTTP bytes—defeating both passive sniffing and active ARP-spoofing MITM attacks.

### 3. "After" Packet Capture (`bonus1-tcpdump-after-https.png`)
Re-running the identical `sudo tcpdump -i ens37 -A -s 0 port 8000` capture on `bscs25067-api` while `curl -sk https://192.168.67.10/api/v1/health` returns `200 OK` shows only TLS handshake records (`api.lab.local` SNI) followed by opaque, unreadable AES-GCM encrypted TLS application data frames—zero HTTP methods, headers, cookies, or JSON fields are visible on the wire.

---

## Bonus 2 — Web Application Firewall: ModSecurity v3 + OWASP CRS on VM1

### 1. WAF Architecture & REST Method Tuning
- Installed **`libmodsecurity3`**, the Nginx connector (**`ModSecurity-nginx v1.0.3`**), and **OWASP Core Rule Set (`OWASP_CRS/3.3.5`, 922 rules)** on `bscs25067-web` (`192.168.67.10`).
- Enabled active blocking (`modsecurity on;` in Nginx and `SecRuleEngine On` in ModSecurity configuration).
- Added `/usr/share/modsecurity-crs/rules/REQUEST-900-CLINIC-API.conf` (`id:10001`) setting `tx.allowed_methods=GET HEAD POST OPTIONS PATCH DELETE` so legitimate RESTful `PATCH` (appointment reschedule/cancel, password change, admin status update) and `DELETE` (admin cancelled-appointment cleanup) requests pass cleanly without false-positive method blocks (`911100`), while preserving full SQLi/XSS anomaly scoring.

### 2. SQL Injection Block Verification (`bonus2-waf-sqli-block.png`)
- Sending a classic tautology SQL injection payload against the appointments endpoint:
  ```bash
  curl -vk "https://192.168.67.10/api/v1/appointments?q=%27%20OR%201%3D1%20--"
  ```
- **Observed Result:** VM1 Nginx intercepts and blocks the request at the reverse-proxy perimeter in **Phase 2**, returning **`HTTP/1.1 403 Forbidden`** before the request ever reaches FastAPI or PostgreSQL on VM2.
- **Matched Log Evidence (`/var/log/nginx/error.log`):** ModSecurity logs SQLi detection (`942100` SQL Injection Attack Detected via libinjection) and blocks via OWASP CRS evaluation rule **`id "949110"`** (`Inbound Anomaly Score Exceeded`).
