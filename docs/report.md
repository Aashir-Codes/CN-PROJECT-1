# Project 01 Report: Secure Full-Stack Web Application — Deployment, Network Analysis and Troubleshooting

**Institution:** Information Technology University (ITU), Department of Computer Science  
**Course:** Data Communication and Computer Networks Lab  
**Instructor:** Mr. Zeeshan Ali  
**Project Title:** Clinic Patient Appointment & Intake Portal (`192.168.67.0/24`)  
**Submission Artifacts:** `Project01_BSCS25067_BSCS25079.pdf` & `Project01_BSCS25067_BSCS25079.zip`  
**Shared Git Repository:** [https://github.com/Aashir-Codes/CN-PROJECT-1](https://github.com/Aashir-Codes/CN-PROJECT-1)

| Role | Name | Roll Number | Primary Ownership |
| :--- | :--- | :---: | :--- |
| **Partner A** *(lower roll no.)* | **Abdullah Saeed** | `BSCS25067` | React + Vite Frontend, VM1 (`bscs25067-web`), Nginx TLS/Rate-Limit, VM1 UFW, VM3 Nginx & Network Inspection, Bonus 1 & 2 (Nginx/ModSecurity) |
| **Partner B** *(higher roll no.)* | **Muhammad Aashir Khan** | `BSCS25079` | FastAPI + SQLAlchemy Backend, Cryptography & JWT Auth, PostgreSQL 16, VM2 (`bscs25067-api`), VM2 UFW, Dockerfile & Docker Compose, Bonus 1 (Uvicorn TLS & `tcpdump`) |

> **Ground Rules & Secret-Hygiene Compliance:**  
> - **Subnet Selection (`XX = 67`):** Derived from Partner A's roll number (`BSCS25067` -> `192.168.67.0/24`). Verified non-overlapping against the Host PC's Wi-Fi network (`wlp108s0`: `172.16.21.59/21`) and VMware NAT network (`vmnet8`: `172.16.33.0/24`).  
> - **Hostnames:** All three Ubuntu Server 24.04 LTS VMs use the required hostnames (`bscs25067-web`, `bscs25067-api`, `bscs25067-docker`), visible in terminal prompts across screenshots alongside Host PC (`Craxes`).  
> - **Zero Real Secrets:** All real passwords, `JWT_SECRET`, `ENCRYPTION_KEY`, and private TLS keys (`*.key`, `.env`) are excluded from this report, the Git repository, and the submission ZIP; placeholders (such as `<DB_PASSWORD>`, `<JWT_SECRET>`, `<ENCRYPTION_KEY>`) are used throughout.

---

## Executive Summary & Three-Tier System Architecture

The **Clinic Patient Appointment & Intake Portal** is a three-tier full-stack web application designed as a controlled system under study to observe, secure, and analyze network traffic, transport isolation, TLS encryption, firewalling, and container networking across two production-style deployments:

1. **Deployment 1 — Two Virtual Machines (Parts 2–4 & Bonus 1–2):**
   - **VM1 (`bscs25067-web`, `192.168.67.10/24`):** Serves the compiled React SPA (`/var/www/app`), terminates TLS 1.2/1.3 on port `443` with a self-signed certificate, redirects HTTP port `80` (`301`), rate-limits login brute-force attempts (`429`), enforces ModSecurity v3 + OWASP CRS WAF (Bonus 2), and reverse-proxies `/api/` to `api.lab.local:8000` (plain HTTP in Parts 2–4; verified HTTPS in Bonus 1).
   - **VM2 (`bscs25067-api`, `192.168.67.20/24`):** Runs FastAPI + Uvicorn under `systemd` (`clinic-api.service`) bound exclusively to `192.168.67.20:8000`, performing all authentication, RBAC, Argon2id hashing, and AES-256-GCM field encryption, and communicates over loopback TCP (`127.0.0.1:5432`) with PostgreSQL 16.
2. **Deployment 2 — Docker Engine on VM3 (Part 5):**
   - **VM3 (`bscs25067-docker`, `192.168.67.30/24`, UFW disabled):** Runs `clinic-web` (`nginx:stable`, publishing `443:443` only), `clinic-api` (custom image built from `backend/Dockerfile` with zero host source bind-mounts), and `clinic-db` (`postgres:16-alpine` backed by persistent volume `pgdata`) over an isolated user-defined bridge network (`lab-net`).

```text
+--------------------+     HTTPS :443      +-----------------------------------+
|  Client / Host PC  | ------------------> |  VM1: bscs25067-web (.10)         |
|  Craxes            |  TLS 1.3 (web.crt)  |  Nginx + React SPA (/var/www/app) |
|  192.168.67.1/24   |  :80 -> 301 HTTPS   |  limit_req (429) + ModSec WAF     |
+--------------------+                     +-----------------------------------+
                                                             |
                                   HTTP :8000 (Parts 2-4)    |  Proxy via /etc/hosts
                                   HTTPS :8000 (Bonus 1)     v  (api.lab.local:8000)
                                           +-----------------------------------+
                                           |  VM2: bscs25067-api (.20)         |
                                           |  FastAPI + Uvicorn (:8000)        |
                                           |  JWT Cookie + Argon2id + AES-GCM  |
                                           +-----------------------------------+
                                                             |
                                                             |  TCP 127.0.0.1:5432
                                                             v  (scram-sha-256)
                                           +-----------------------------------+
                                           |  PostgreSQL 16 (localhost only)   |
                                           |  users & appointments tables      |
                                           +-----------------------------------+
```

### Database Entity-Relationship Diagram (PostgreSQL 16)

![Clinic Portal PostgreSQL Entity-Relationship Diagram](./erd.png)

*Figure 0.1: Normalized PostgreSQL schema (`users` and `appointments`, `ON DELETE CASCADE`) showing `password_hash` (Argon2id) and `medical_notes_enc` (AES-256-GCM).*

---

## Part 1 — Application Development & Security Evidence

### 1.1 Three-Tier Application Implementation Summary

- **Frontend (`frontend/` — React 19, Vite 8, TypeScript, Tailwind CSS v4):**
  - Built as a single-page application in `frontend/src/App.tsx` using `BrowserRouter` and `AuthContext` (`withCredentials: true` via Axios in `frontend/src/api/client.ts`).
  - **Required Pages:**
    1. `/register` (`src/pages/RegisterPage.tsx`): Patient sign-up (`full_name`, `email`, `password`).
    2. `/login` (`src/pages/LoginPage.tsx`): Sign-in page handling `401` invalid credentials and `429` rate-limit errors.
    3. `/change-password` (`src/pages/ChangePasswordPage.tsx`): Authenticated password rotation (`PATCH /api/v1/auth/change-password`).
    4. `/appointments` (`src/pages/AppointmentsPage.tsx`): **4-field patient intake form** (`patient_name`, `department`, `appointment_date`, `medical_notes`) alongside the patient's stored appointment list with inline reschedule and cancel actions.
    5. `/admin` (`src/pages/AdminPage.tsx`): Staff-only management dashboard displaying summary counts and all patients' appointments with status updates and cancellation cleanup.
  - **Strict Separation:** Calls relative URLs under `/api/v1` only, hydrates user identity and role solely from `GET /api/v1/auth/me`, stores **nothing** in `localStorage` or `sessionStorage`, sends no `Authorization` header, and contains zero secrets or cryptography (`npx tsc -b --noEmit` verified with 0 errors).

- **Backend (`backend/` — FastAPI, Uvicorn, SQLAlchemy 2.x ORM, Pydantic v2):**
  - Enforces a consistent JSON envelope across all routes: `{"status": "ok", "data": ...}` on success and `{"status": "error", "error": {"code": "...", "message": "..."}}` on error (`backend/app/main.py`).
  - Uses parameterized SQLAlchemy 2.x ORM queries exclusively (`backend/app/models.py`, routers) — zero string-concatenated SQL.
  - Custom exception handlers convert FastAPI/Pydantic validation errors (`422`) to `400 VALIDATION_ERROR` and enforce `401`, `403`, `404`, and `500` envelopes cleanly.
  - **`/api/v1/health`** (`backend/app/routers/health.py`) reads `LAB_IP` from environment configuration (never `socket.gethostbyname(socket.gethostname())`) and executes `SELECT 1` to report real-time `hostname`, `ip`, and `db_reachable`.
  - Automated contract suite (`backend/tests/test_api_contract.py`): **12/12 `pytest` tests passing**.

| # | Method & Path | Auth / Role | Success | Error Statuses | Purpose |
| :-: | :--- | :--- | :---: | :---: | :--- |
| 1 | `GET /api/v1/health` | Public | `200` | `500` (`DB_UNREACHABLE`) | Node hostname, lab IP, and PostgreSQL liveness check |
| 2 | `POST /api/v1/auth/register` | Public | `201` | `400` | Register patient (`role` fixed to `'user'`, Argon2id hash) |
| 3 | `POST /api/v1/auth/login` | Public | `200` | `400`, `401`, `429` *(Nginx)* | Verify credentials and set `access_token` `HttpOnly` cookie |
| 4 | `POST /api/v1/auth/logout` | Any auth | `200` | `401` | Clear `access_token` cookie (`Max-Age=0`) |
| 5 | `GET /api/v1/auth/me` | Any auth | `200` | `401` | Return current user profile and role for UI hydration |
| 6 | `PATCH /api/v1/auth/change-password` | Any auth | `200` | `400`, `401` | Verify current password and persist new Argon2id hash |
| 7 | `GET /api/v1/appointments` | Any auth | `200` | `401` | List caller's own appointments with decrypted `medical_notes` |
| 8 | `POST /api/v1/appointments` | Any auth | `201` | `400`, `401` | Create appointment with AES-256-GCM encrypted notes |
| 9 | `GET /api/v1/appointments/{id}` | Owner / Admin | `200` | `401`, `403`, `404` | Retrieve one appointment (owner or staff admin) |
| 10 | `PATCH /api/v1/appointments/{id}` | Owner only | `200` | `400`, `401`, `403`, `404` | Reschedule/update notes (fresh AES nonce) or cancel |
| 11 | `GET /api/v1/admin/appointments` | Admin only | `200` | `401`, `403` | List all clinic appointments across all patients |
| 12 | `PATCH /api/v1/admin/appointments/{id}/status` | Admin only | `200` | `400`, `401`, `403`, `404` | Transition appointment status (`scheduled`/`confirmed`/`completed`/`cancelled`) |
| 13 | `DELETE /api/v1/admin/appointments/{id}` | Admin only | `200` | `400`, `401`, `403`, `404` | Delete an appointment only when status is `'cancelled'` |

- **Authentication & Cryptography (`backend/app/security.py`, `backend/app/deps.py`):**
  - **Password Hashing:** Argon2id (`argon2-cffi` `PasswordHasher`) with automatic random per-user salt (`$argon2id$v=19$m=65536,t=3,p=4$...`).
  - **Field-Level Encryption at Rest:** AES-256-GCM (`cryptography.hazmat.primitives.ciphers.aead.AESGCM`) with a 32-byte key from `ENCRYPTION_KEY` and a fresh 12-byte random nonce (`os.urandom(12)`) on every `POST` and `PATCH`, stored in `appointments.medical_notes_enc` as `Base64(nonce[12] || ciphertext || tag[16])`.
  - **JWT Cookie Delivery:** HS256 JWT (`JWT_EXPIRY_SECONDS=1800`) signed with `JWT_SECRET`, set via `Set-Cookie: access_token=...; HttpOnly; Max-Age=1800; Path=/; SameSite=lax; Secure`.
  - **Database (`PostgreSQL 16`):** Dedicated least-privilege role `clinic_app` on `clinic_db`, seeded admin via idempotent `python -m scripts.seed_admin` reading `ADMIN_EMAIL` / `ADMIN_PASSWORD` from `.env`.

### 1.2 Network & Security Evidence

#### A. REST API Status Codes & Cross-Tier Log Correlation

![REST API Status Codes](./Screenshots/part3-rest-status-codes.png)

*Figure 1.1: `curl -vk` probes through VM1 Nginx (`https://192.168.67.10/api/v1/...`) demonstrating `201 Created`, `200 OK`, `400 Bad Request` (`VALIDATION_ERROR`), `401 Unauthorized`, `403 Forbidden`, and `404 Not Found` in the unified JSON envelope.*

![VM1 Nginx Access Logs](./Screenshots/part3-vm1-nginx-logs.png)

*Figure 1.2: VM1 (`bscs25067-web`) `/var/log/nginx/access.log` showing matching client `192.168.67.1` requests and status codes (`200`, `201`, `400`, `401`, `403`, `404`).*

![VM2 FastAPI Uvicorn Logs](./Screenshots/part3-vm2-fastapi-logs.png)

*Figure 1.3: VM2 (`bscs25067-api`) `journalctl -u clinic-api` showing correlated Uvicorn log entries (`192.168.67.1:0` extracted from `X-Forwarded-For`) with identical timestamps (`10:27:20`) and HTTP status codes.*

#### B. Application-Layer Block (`401`/`403`) vs. Network Firewall Block (`DROP` Timeout)

![Application vs Firewall Block](./Screenshots/part3-app-vs-firewall-block.png)

*Figure 1.4: Direct comparison of an application-layer `401`/`403` block via VM1 Nginx vs. a Layer-3/4 UFW firewall `DROP` timeout directly against VM2 (`192.168.67.20:8000`).*

- **How the two blocks differ on the wire and in logs:**  
  When an unauthenticated client (`401 Unauthorized`) or a non-admin patient (`403 Forbidden`) hits `https://192.168.67.10/api/v1/admin/appointments`, the TCP 3-way handshake and TLS 1.3 handshake succeed, Nginx proxies the request to VM2, FastAPI validates the cookie/role, logs the request in both Nginx and Uvicorn, and immediately sends an HTTP JSON error body (`{"status":"error",...}`). Conversely, when the client connects directly to `http://192.168.67.20:8000/api/v1/admin/appointments`, VM2's UFW default `deny` policy silently **drops** the initial TCP `SYN` packet at Layer 3/4 before any socket accepts it: zero HTTP or TLS bytes are exchanged, zero application logs are written, and `curl` hangs until `Connection timed out after 5002 milliseconds` (`curl: (28)`).

#### C. JWT Authentication, Cookie Flags & Signed-vs-Encrypted Analysis

![JWT Cookie in curl -v](./Screenshots/part3-jwt-cookie-curl.png)

*Figure 1.5: `POST /api/v1/auth/login` returning `Set-Cookie: access_token=...; HttpOnly; Max-Age=1800; Path=/; SameSite=lax; Secure` alongside Base64URL-decoded JWT header and claims.*

![JWT Cookie in Browser DevTools](./Screenshots/part3-jwt-cookie-devtools.png)

*Figure 1.6: Microsoft Edge Developer Tools (`Application -> Cookies -> https://192.168.67.10`) confirming `HttpOnly` checked, `Secure` checked, and `SameSite=Lax`.*

- **Decoded JWT (`access_token`) from Figure 1.5:**
  - **Header:** `{"alg": "HS256", "typ": "JWT"}`
  - **Claims:** `{"sub": "4", "role": "user", "iat": 1796293089, "exp": 1796294889}` *(30-minute lifetime = 1800 seconds, matching `Max-Age=1800`)*
  - **Why a signed JWT is NOT an encrypted token:** A JWS (`header.payload.<SIGNATURE>`) simply Base64URL-encodes its JSON header and claims; anyone possessing the token string can decode and read `"sub"` and `"role"` without any key. The `HS256` HMAC-SHA256 signature provides **integrity and authenticity** (preventing tampering such as changing `"role": "user"` to `"role": "admin"` because the server rejects invalid HMAC signatures computed with `JWT_SECRET`), **not confidentiality**. Therefore, no sensitive medical notes or passwords are placed in JWT claims, and delivering the token in an `HttpOnly; Secure; SameSite=Lax` cookie blocks client-side JavaScript (`XSS`) from reading it and prevents browsers from sending it over plaintext HTTP.

#### D. Encryption at Rest & Password Hashing Proof

![PostgreSQL At-Rest Hashing and Encryption Proof](./Screenshots/part3-db-encryption-proof.png)

*Figure 1.7: Raw PostgreSQL `users` / `appointments` row on `bscs25067-api` showing Argon2id `password_hash` (`$argon2id$v=19$m=65536,t=3,p=4$...`) and Base64 AES-256-GCM ciphertext `medical_notes_enc` (`ripfrYVe5+...`), juxtaposed with the decrypted JSON response (`"medical_notes":"Chest tightness during exercise."`) returned by the API.*

#### E. Login Rate Limiting (`429`) & Nginx Log Proof

![Login Rate Limit 429 Proof](./Screenshots/part3-login-ratelimit-429.png)

*Figure 1.8: Eight rapid `POST /api/v1/auth/login` requests on `bscs25067-web` passing the first 4 (`HTTP 401`: 1 base request + `burst=3`) and rejecting attempts 05–08 with `HTTP 429`, correlated with `/var/log/nginx/error.log` (`limiting requests, excess: ... by zone "login"`) and `/var/log/nginx/access.log` (`"POST /api/v1/auth/login HTTP/1.1" 429 111`).*

---

## Part 2 — Network Design and Two-VM Deployment

### 2.1 Addressing Plan Table

| Machine / Hostname | Lab NIC | Static IP / Mask | Gateway (Lab NIC) | Default Route (`ip route` via NAT NIC) | Lab MAC Address | Role |
| :--- | :---: | :---: | :---: | :--- | :---: | :--- |
| **Host PC (`Craxes`)** | `vmnet1` | `192.168.67.1/24` | `none (on-link)` | Host Wi-Fi gateway (`wlp108s0`, `172.16.21.59/21`) | `00:50:56:c0:00:01` | Client browser / `curl` / `nmap` & SSH admin origin |
| **`bscs25067-web` (VM1)** | `ens34` | `192.168.67.10/24` | `none (on-link)` | `default via 172.16.33.2 dev ens33 proto dhcp src 172.16.33.133 metric 100` | `00:0c:29:2e:40:81` | Nginx TLS termination (`:443`), `:80 -> 301` redirect, login rate limit (`429`), ModSecurity WAF, static React SPA (`/var/www/app`), reverse proxy to VM2 |
| **`bscs25067-api` (VM2)** | `ens37` | `192.168.67.20/24` | `none (on-link)` | `default via 172.16.33.2 dev ens33 proto dhcp src 172.16.33.131 metric 100` | `00:0c:29:02:4e:0a` | FastAPI + Uvicorn (`192.168.67.20:8000`) & local PostgreSQL 16 (`127.0.0.1:5432`) |
| **`bscs25067-docker` (VM3)** *(Part 5)* | `ens34` | `192.168.67.30/24` | `none (on-link)` | `default via 172.16.33.2 dev ens33 proto dhcp src 172.16.33.132 metric 100` | `00:0c:29:8a:6a:af` | Single-VM Docker Engine deployment (`clinic-web`, `clinic-api`, `clinic-db` on `lab-net`, UFW disabled) |

### 2.2 Interface, Routing, ARP Neighbor & Bidirectional Ping Evidence

![VM1 ip addr](./Screenshots/vm1-ip-addr.png)

*Figure 2.1: `ip addr` on `bscs25067-web` confirming DHCP NAT interface `ens33` (`172.16.33.133/24`, MAC `00:0c:29:2e:40:77`) and static Host-Only lab interface `ens34` (`192.168.67.10/24`, MAC `00:0c:29:2e:40:81`).*

![VM1 ip route](./Screenshots/vm1-ip-route.png)

*Figure 2.2: `ip route` on `bscs25067-web` showing the default route via NAT (`172.16.33.2 dev ens33`) and direct `scope link` route for `192.168.67.0/24 dev ens34 src 192.168.67.10`.*

![VM1 ping and ip neigh](./Screenshots/vm1-ip-neigh.png)

*Figure 2.3: Bidirectional ping from `bscs25067-web` to `192.168.67.20` (`0% packet loss`, `ttl=64`) followed by `ip neigh` showing resolved Layer-2 MACs (`192.168.67.20 -> 00:0c:29:02:4e:0a`, `192.168.67.30 -> 00:0c:29:8a:6a:af`, `192.168.67.1 -> 00:50:56:c0:00:01`).*

![VM2 SSH Login](./Screenshots/vm2-ssh-login.png)

*Figure 2.4: SSH session from Host PC (`192.168.67.1`) to `aashir@192.168.67.20` landing on Ubuntu 24.04.5 LTS host `bscs25067-api`.*

![VM2 ip addr, ip route, ip neigh, ss -tulnp](./Screenshots/vm2-net-sockets.png)

*Figure 2.5: Combined `ip addr`, `ip route`, `ip neigh`, and `sudo ss -tulnp` on `bscs25067-api`, showing `ens37` (`192.168.67.20/24`, MAC `00:0c:29:02:4e:0a`), NAT `ens33` (`172.16.33.131/24`), default route via `172.16.33.2`, PostgreSQL bound strictly to `127.0.0.1:5432`, and Uvicorn bound strictly to `192.168.67.20:8000`.*

![VM2 ping to VM1 and ip neigh](./Screenshots/vm2-peer-ping-neigh.png)

*Figure 2.6: Reverse-direction `ping -c 3 192.168.67.10` and `ip neigh` from `bscs25067-api`, confirming reachability (`0% packet loss`, `ttl=64`) and VM1's MAC (`00:0c:29:2e:40:81`).*

### 2.3 Service Bindings, Database Verification & Routed Health Check

![VM1 ss -tulnp](./Screenshots/vm1-ss-tulnp.png)

*Figure 2.7: `sudo ss -tulnp` on `bscs25067-web` confirming Nginx listening on `0.0.0.0:80` and `0.0.0.0:443` and `sshd` listening on port `22`.*

![VM2 Local PostgreSQL Check](./Screenshots/vm2-db-local-check.png)

*Figure 2.8: `psql -h 127.0.0.1 -U clinic_app -d clinic_db` on `bscs25067-api` confirming least-privilege user `clinic_app` connects exclusively over loopback TCP `127.0.0.1:5432`.*

![VM2 Direct Health Check Before UFW](./Screenshots/vm2-health-before-ufw.png)

*Figure 2.9: Baseline `curl -i http://192.168.67.20:8000/api/v1/health` (before UFW) confirming Uvicorn responds directly on VM2's lab IP (`hostname: "bscs25067-api"`, `ip: "192.168.67.20"`, `db_reachable: true`). The proxied routed health check through VM1 (`https://bscs25067-web/api/v1/health`) is shown in Figure 3.5.*

### 2.4 Part 2 Written Answers

1. **What are the network address, broadcast address, and number of usable hosts of your subnet?**
   - **Subnet (`XX = 67`):** `192.168.67.0/24` (subnet mask `255.255.255.0`, 24 network bits and 8 host bits).
   - **Network address:** `192.168.67.0` (all 8 host bits = `0`).
   - **Broadcast address:** `192.168.67.255` (all 8 host bits = `1`).
   - **Usable hosts:** \(2^8 - 2 = 254\) usable host IP addresses (`192.168.67.1` through `192.168.67.254`).

2. **When VM1 sends a packet to VM2, how does it decide between sending directly and sending to the default gateway?**
   - The Linux kernel consults its IPv4 routing table (`ip route`) using **longest-prefix match**.
   - Comparing destination `192.168.67.20` against VM1's routing table:
     - `192.168.67.0/24 dev ens34 proto kernel scope link src 192.168.67.10` matches **24 bits** (`/24`).
     - `default via 172.16.33.2 dev ens33` (`0.0.0.0/0`) matches **0 bits** (`/0`).
   - Because `/24` is the longer prefix match and carries `scope link` (on-link, no gateway), VM1 recognizes that `192.168.67.20` resides on the directly attached Layer-2 segment on `ens34`. VM1 looks up `192.168.67.20` in its ARP neighbor cache (`ip neigh`, sending an ARP `Who-has` broadcast on `ens34` if absent), resolves VM2's MAC (`00:0c:29:02:4e:0a`), and transmits the frame directly out `ens34` without touching the NAT default gateway (`172.16.33.2`).

3. **In what order does Linux look up names (see `/etc/nsswitch.conf`), and how would the setup change if a DNS server were used instead of `/etc/hosts`?**
   - In `/etc/nsswitch.conf`, the `hosts:` database lists `files` before `dns` (e.g., `hosts: files dns` or `hosts: files resolve [!UNAVAIL=return] dns myhostname` on `systemd-resolved` systems).
   - Because **`files` precedes `dns`**, glibc (`getaddrinfo`) checks `/etc/hosts` first; finding `192.168.67.20 api.lab.local` on VM1 resolves the hostname locally without issuing UDP/TCP port `53` DNS queries.
   - **If a DNS server were used instead of `/etc/hosts`:**
     1. We would remove the manual `/etc/hosts` mapping on VM1 and deploy an internal authoritative DNS server (such as BIND9, CoreDNS, or `dnsmasq`) serving an `A` record for `api.lab.local -> 192.168.67.20`.
     2. VM1's Netplan/DNS configuration would set that internal DNS server's IP under `nameservers`, and UFW would allow UDP/TCP port `53` traffic to it.
     3. Because open-source Nginx resolves static `proxy_pass http://api.lab.local:8000;` hostnames only once at startup/reload, honoring dynamic DNS TTL updates would require configuring Nginx's `resolver <DNS_IP> valid=30s;` directive and storing the upstream target in a variable.

4. **What is the difference between a service listening on `127.0.0.1`, on `0.0.0.0`, and on a specific IP? Which one did you choose for the backend and which for the database, and why?**
   - **`127.0.0.1` (Loopback only):** Binds strictly to the virtual loopback interface (`lo`). Only processes on the **same machine** can connect; traffic arriving on physical/virtual NICs (`ens33`, `ens37`) can never reach the socket even if UFW is disabled.
   - **`0.0.0.0` (`INADDR_ANY` — All IPv4 interfaces):** Accepts incoming TCP connections across **every** IPv4 interface on the host (`lo`, NAT `ens33`, and lab `ens37`), exposing the service on NAT unless firewalled.
   - **Specific IP (e.g., `192.168.67.20`):** Binds strictly to the interface holding that IP (`ens37` on the private lab subnet), rejecting traffic arriving on `ens33` (`172.16.33.131`) at the socket layer.
   - **Choices & Rationale:**
     - **Backend (`clinic-api` on VM2):** Bound to the specific lab IP **`192.168.67.20:8000`** (`--host 192.168.67.20 --port 8000`) so VM1 (`192.168.67.10`) can reach it across the Host-Only subnet while keeping the API completely unbound on VM2's NAT interface (`ens33`).
     - **Database (PostgreSQL 16 on VM2):** Bound strictly to **`127.0.0.1:5432`** (`listen_addresses = 'localhost'` and `127.0.0.1/32` `scram-sha-256` in `pg_hba.conf`) because only the co-located FastAPI backend ever queries the database.

---

## Part 3 — HTTPS and TLS

### 3.1 TLS Configuration & Port 80 Redirect Policy

In `infra/nginx/vm1-lab.conf` on `bscs25067-web` (`192.168.67.10`):
- **Port 80 Policy:** Configured to respond with **`301 Moved Permanently`** (`return 301 https://$host$request_uri;`) rather than closing port `80`. Clients typing `http://192.168.67.10` or `http://bscs25067-web` are automatically upgraded to HTTPS while zero HTML or API data is ever transmitted over plaintext HTTP.
- **Port 443 TLS Settings:** Configured with `ssl_protocols TLSv1.2 TLSv1.3;` and self-signed RSA 2048-bit certificate `/etc/ssl/lab/web.crt` (`private key` `/etc/ssl/lab/web.key` with `chmod 600`).

### 3.2 TLS Handshake & Certificate Verification Evidence

![Port 80 to 301 Redirect](./Screenshots/part3-http-redirect-301.png)

*Figure 3.1: `curl -I http://192.168.67.10/` returning `HTTP/1.1 301 Moved Permanently` with `Location: https://192.168.67.10/`.*

![OpenSSL x509 Certificate Details](./Screenshots/part3-openssl-x509-cert.png)

*Figure 3.2: `openssl x509 -in /etc/ssl/lab/web.crt -noout -subject -issuer -dates -ext subjectAltName` on `bscs25067-web` verifying `CN = bscs25067-web`, validity dates, and SAN (`DNS:bscs25067-web, IP Address:192.168.67.10`).*

![curl -vk TLS Inspection](./Screenshots/part3-tls-curl-vk.png)

*Figure 3.3: `curl -vk https://192.168.67.10/api/v1/health` showing the TLS 1.3 handshake (`TLS_AES_256_GCM_SHA384 / x25519 / RSASSA-PSS`) and `200 OK` response.*

![OpenSSL s_client Inspection](./Screenshots/part3-openssl-sclient.png)

*Figure 3.4: `openssl s_client -connect 192.168.67.10:443 -servername bscs25067-web` verifying `Protocol: TLSv1.3`, `Cipher: TLS_AES_256_GCM_SHA384`, 2048-bit RSA key, and `Verify return code: 18 (self-signed certificate)`.*

![Strict curl --cacert Verification Without -k](./Screenshots/part3-tls-cacert-verified.png)

*Figure 3.5: Strict hostname + SAN verification from Host PC (`192.168.67.1`) using `curl -v --cacert ~/web.crt https://bscs25067-web/api/v1/health` (without `-k`), showing `subjectAltName: "bscs25067-web" matches cert's "bscs25067-web"`, `SSL certificate verified via OpenSSL`, and the routed health payload from `bscs25067-api` (`"ip":"192.168.67.20","db_reachable":true`).*

### 3.3 Part 3 Written Answers

1. **Which TLS version and cipher suite were negotiated? Give the certificate's subject, issuer, and validity period.**
   - **Negotiated TLS Protocol:** `TLSv1.3`
   - **Negotiated Cipher Suite:** `TLS_AES_256_GCM_SHA384` *(key exchange: `x25519`, signature algorithm: `RSASSA-PSS` with 2048-bit RSA)*
   - **Certificate Subject:** `CN = bscs25067-web`
   - **Certificate Issuer:** `CN = bscs25067-web` *(self-signed: Issuer equals Subject)*
   - **Subject Alternative Name (SAN):** `DNS:bscs25067-web, IP Address:192.168.67.10`
   - **Validity Period:** `Nov 30 18:03:53 2026 GMT` (`notBefore`) to `Nov 30 18:03:53 2027 GMT` (`notAfter` — 365 days).

2. **Why does the browser warn about a self-signed certificate? What does a Certificate Authority add to the chain of trust?**
   - Although a self-signed certificate provides strong TLS 1.3 encryption, anyone (including an active Man-in-the-Middle attacker) can generate an RSA keypair claiming `CN=bscs25067-web` and sign it with their own private key (`Issuer == Subject`). Because `web.crt` is not signed by any Root CA in the OS/browser trust store, the browser cannot verify the server's identity and displays a security warning (`ERR_CERT_AUTHORITY_INVALID` / `Verify return code: 18`).
   - **What a CA adds:** A trusted Certificate Authority independently validates domain/host ownership (e.g., via ACME challenges, which cannot be issued by Let's Encrypt for private RFC 1918 subnets like `192.168.67.0/24`) and signs the server's leaf certificate using an Intermediate CA chained to a pre-trusted Root CA. This creates a verifiable **chain of trust** (`Root CA -> Intermediate CA -> Server Certificate`) backed by revocation mechanisms (OCSP/CRL) and Certificate Transparency. Passing `--cacert ~/web.crt` explicitly pins `web.crt` as the client's trust anchor while still verifying SAN and validity dates.

3. **The hop from VM1 to VM2 is plain HTTP inside the private network (`http://api.lab.local:8000`). What can an attacker on that network see or change? Why does the `Secure` cookie flag still work, and how would you protect that hop?**
   - **What an attacker on `192.168.67.0/24` can see or change:** Any attacker on the shared Layer-2 host-only segment (e.g., via promiscuous sniffing or ARP spoofing between `.10` and `.20`) can capture cleartext HTTP traffic on port `8000` using `tcpdump`, exposing login credentials (`POST /api/v1/auth/login`), issued `Set-Cookie: access_token=...` and incoming `Cookie:` headers (enabling session hijacking), and decrypted `medical_notes` JSON payloads. An active MITM attacker could also tamper with API requests/responses or spoof `X-Forwarded-*` headers.
   - **Why the `Secure` cookie flag still works:** The `Secure` flag is enforced by the **client browser** on the external `https://192.168.67.10:443` connection. The browser receives `Set-Cookie: ...; Secure` over HTTPS and sends the `Cookie:` header on subsequent HTTPS requests to VM1, which forwards it to VM2. Meanwhile, Nginx sends `X-Forwarded-Proto: https` and Uvicorn runs with `--proxy-headers --forwarded-allow-ips="192.168.67.10,172.16.0.0/12"`, so FastAPI recognizes the client-facing scheme is HTTPS and emits the `Secure` cookie flag.
   - **How to protect that hop:** Enable end-to-end TLS between VM1 and VM2 (implemented in **Bonus 1**): provision `/etc/ssl/lab/api.crt` & `api.key` (`CN=api.lab.local`, `SAN=DNS:api.lab.local,IP:192.168.67.20`) on VM2, run Uvicorn with `--ssl-keyfile` and `--ssl-certfile`, trust `api.crt` on VM1, and configure Nginx with `proxy_pass https://api.lab.local:8000;`, `proxy_ssl_verify on;`, `proxy_ssl_server_name on;`, and `proxy_ssl_protocols TLSv1.2 TLSv1.3;`.

---

## Part 4 — Firewall Configuration (UFW & Nmap)

### 4.1 Stateful Firewall Policy & Live Status

| Server | Port / Protocol | Allowed Source | Purpose |
| :--- | :---: | :--- | :--- |
| **VM1 (`bscs25067-web`)** | `443/tcp` | `Anywhere` | HTTPS application traffic |
| **VM1 (`bscs25067-web`)** | `80/tcp` | `Anywhere` | HTTP `301` redirect to HTTPS |
| **VM1 (`bscs25067-web`)** | `22/tcp` | `192.168.67.1` only | SSH administration from Host PC |
| **VM2 (`bscs25067-api`)** | `8000/tcp` | `192.168.67.10` only | Backend API access strictly from VM1 Nginx |
| **VM2 (`bscs25067-api`)** | `22/tcp` | `192.168.67.1` only | SSH administration from Host PC |
| **VM2 (`bscs25067-api`)** | `5432/tcp` | `Nobody (no rule)` | PostgreSQL local-only (`127.0.0.1`) |

![VM1 UFW Status](./Screenshots/vm1-ufw-status.png)

*Figure 4.1: `sudo ufw status verbose`, `sudo ufw status numbered`, and VM1 -> VM2 connectivity check (`:8000` allowed, `:5432` timed out) on `bscs25067-web`.*

![VM2 UFW Status](./Screenshots/vm2-ufw-status.png)

*Figure 4.2: `sudo ufw status verbose` and `sudo ufw status numbered` on `bscs25067-api`, allowing `22/tcp` from `.1` and `8000/tcp` from `.10` only, with `default deny (incoming)` and no rule for `5432/tcp`.*

### 4.2 Before vs. After UFW `nmap` Scans (`-Pn -p 22,80,443,8000,5432`)

| Target VM | Scanner Origin | `22/tcp` (SSH) | `80/tcp` (HTTP) | `443/tcp` (HTTPS) | `8000/tcp` (FastAPI) | `5432/tcp` (PostgreSQL) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **VM1 (`.10`) — Before UFW** | Host PC (`.1`) | `open` | `open` | `open` | `closed` | `closed` |
| **VM1 (`.10`) — After UFW** | Host PC (`.1` — Admin) | `open` | `open` | `open` | `filtered` | `filtered` |
| **VM1 (`.10`) — After UFW** | VM3 (`.30` — Non-Admin) | **`filtered`** | `open` | `open` | `filtered` | `filtered` |
| **VM2 (`.20`) — Before UFW** | Host PC (`.1`) | `open` | `closed` | `closed` | `open` | `closed` *(bound `127.0.0.1`)* |
| **VM2 (`.20`) — After UFW** | Host PC (`.1` — Admin) | `open` | `filtered` | `filtered` | **`filtered`** *(only `.10` allowed)* | `filtered` *(dropped by UFW)* |
| **VM2 (`.20`) — After UFW** | VM3 (`.30` — Non-Admin) | **`filtered`** | `filtered` | `filtered` | `filtered` | `filtered` |

> **Why PostgreSQL (`5432/tcp`) on VM2 is `closed` before UFW and `filtered` after UFW:**  
> Before UFW is enabled, `SYN` packets to `192.168.67.20:5432` reach VM2's TCP stack; since PostgreSQL listens only on `127.0.0.1:5432` (not `192.168.67.20`), the kernel replies with a TCP `RST,ACK`, which `nmap` reports as **`closed`**. After UFW is enabled (`default deny incoming`, no rule for `5432`), Netfilter silently **`DROP`s** the `SYN` packet before it reaches the TCP socket table, yielding no response (`filtered`).

![VM1 nmap Before UFW](./Screenshots/vm1-nmap-before-ufw.png)

*Figure 4.3: Host PC (`.1`) `nmap` scan of VM1 (`192.168.67.10`) before enabling UFW (`22`, `80`, `443` `open`; `5432`, `8000` `closed`).*

![VM1 nmap After UFW](./Screenshots/vm1-nmap-after-ufw.png)

*Figure 4.4: Host PC (`.1`) `nmap` scan of VM1 (`192.168.67.10`) after enabling UFW (`5432`, `8000` now `filtered`; `nc -vz -w 3 192.168.67.10 8080` timed out).*

![VM2 nmap Before UFW](./Screenshots/vm2-nmap-before-ufw.png)

*Figure 4.5: Host PC (`.1`) `nmap` scan of VM2 (`192.168.67.20`) before enabling UFW (`22`, `8000` `open`; `80`, `443`, `5432` `closed`).*

![VM2 nmap After UFW](./Screenshots/vm2-nmap-after-ufw.png)

*Figure 4.6: Host PC (`.1`) `nmap` scan and `curl` test against VM2 (`192.168.67.20`) after enabling UFW (`80`, `443`, `5432`, `8000` all `filtered`; `curl` to `:8000` timed out after 5002 ms).*

![Non-Admin nmap from VM3](./Screenshots/vm3-nmap-nonadmin.png)

*Figure 4.7: Non-admin `nmap` scan executed from VM3 (`bscs25067-docker`, `192.168.67.30`) proving SSH (`22/tcp`) is **`filtered`** on both VM1 (`.10`) and VM2 (`.20`) for every machine except Host PC (`192.168.67.1`).*

### 4.3 Seven-Row Firewall Verification Test Table

| # | Test | From | To | Expected | Observed |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **HTTPS request** | Client (`192.168.67.1`) | `VM1:443` (`192.168.67.10:443`) | **Allowed** | **Allowed** — `nmap` reports `443/tcp open`; `curl -v --cacert ~/web.crt https://bscs25067-web/api/v1/health` completes TLS 1.3 and returns `200 OK`. |
| 2 | **API connection** | Client (`192.168.67.1`) | `VM2:8000` (`192.168.67.20:8000`) | **Blocked** | **Blocked** — `nmap` reports `8000/tcp filtered`; `curl -m 5 http://192.168.67.20:8000/api/v1/health` times out (`Connection timed out after 5002 ms`). |
| 3 | **API connection** | VM1 (`192.168.67.10`) | `VM2:8000` (`192.168.67.20:8000`) | **Allowed** | **Allowed** — `nc -vz -w 3 192.168.67.20 8000` succeeds and proxied API requests return `200 OK` from `bscs25067-api`. |
| 4 | **Database connection** | Client (`192.168.67.1`) | `VM2:5432` (`192.168.67.20:5432`) | **Not reachable** | **Blocked / Filtered** — `nmap` reports `5432/tcp filtered` (dropped by VM2 UFW). |
| 5 | **Database connection** | VM1 (`192.168.67.10`) | `VM2:5432` (`192.168.67.20:5432`) | **Not reachable** | **Blocked / Filtered** — `nc -vz -w 3 192.168.67.20 5432` from `bscs25067-web` times out (`Operation now in progress`). |
| 6 | **Database connection** | VM2 backend (`127.0.0.1`) | `localhost:5432` (`127.0.0.1:5432`) | **Allowed** | **Allowed** — `psql -h 127.0.0.1 -U clinic_app -d clinic_db` returns `db_ok = 1` and `/api/v1/health` reports `"db_reachable": true`. |
| 7 | **Arbitrary unused port** | Client (`192.168.67.1`) | `VM1:8080` (`192.168.67.10:8080`) | **Blocked** | **Blocked / Filtered** — `nc -vz -w 3 192.168.67.10 8080` times out (`Operation now in progress`), dropped by VM1 default `deny`. |

### 4.4 Part 4 Written Answers

1. **What is the difference between `ufw deny` (`DROP`) and `ufw reject`? How does each look in `nmap` output (`filtered` vs. `closed`)?**
   - **`ufw deny` (Netfilter `DROP`):** Silently discards the incoming packet with zero response. Because `nmap` receives no reply to its `SYN` probe, it cannot tell if a firewall dropped it or if it was lost on the wire, so it reports **`filtered`** (and clients wait until connection timeout).
   - **`ufw reject` (Netfilter `REJECT`):** Explicitly sends an error packet back — a TCP `RST,ACK` for TCP probes (`--reject-with tcp-reset`) or an ICMP `Destination Port Unreachable` (Type 3 Code 3). When `nmap` receives TCP `RST`, it reports **`closed`** (and clients fail immediately with `Connection refused`). *(ICMP Port Unreachable without TCP reset is classified by `nmap` as `filtered` with reason `port-unreach`.)*

2. **UFW is stateful. Why do you not need a rule for the reply packets?**
   - UFW relies on Linux Netfilter connection tracking (`nf_conntrack`). When an allowed inbound or outbound connection sends its initial `SYN`, Netfilter tracks the 5-tuple flow (`src IP, src port, dst IP, dst port, proto`) and marks it `ESTABLISHED` once the handshake progresses.
   - Near the top of `/etc/ufw/before.rules`, UFW includes `-A ufw-before-input -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT`. Reply packets belonging to an already allowed connection match `ESTABLISHED` and are accepted automatically before reaching `default deny incoming`.

3. **Why does the order of firewall rules matter?**
   - Netfilter evaluates rules inside a chain **top-to-bottom on a first-match-wins basis**; once a packet matches a rule with a terminating target (`ACCEPT`, `DROP`, `REJECT`), evaluation stops immediately.
   - Placing a broad `deny 8000/tcp` rule at `[1]` above `[2] allow from 192.168.67.10 to any port 8000` causes packets from `.10` to match rule `[1]` and be dropped before ever reaching rule `[2]`. Specific rules must precede broader ones.

4. **VM1 and VM2 are in the same subnet, yet VM1 cannot reach the database on VM2. The database listens only on `127.0.0.1` and the firewall has no rule for port `5432`. Why keep both protections, and which principle does this show?**
   - Keeping both controls demonstrates **Defense in Depth** alongside the **Principle of Least Privilege**.
   - Neither control is a single point of failure: if UFW is temporarily disabled during maintenance, PostgreSQL's `listen_addresses = 'localhost'` (`127.0.0.1`) and `pg_hba.conf` (`127.0.0.1/32`) still prevent any network host (even a compromised VM1) from reaching port `5432`. Conversely, if a database configuration error ever resets `listen_addresses = '*'`, VM2's UFW `default deny incoming` still drops all external packets to `5432/tcp`.

---

## Part 5 — Deployment on Docker Containers (`bscs25067-docker`)

### 5.1 Container Architecture Overview

All three tiers run on VM3 (`bscs25067-docker`, `192.168.67.30/24`) via `docker-compose.yml` attached to a single user-defined bridge network (`name: lab-net`):

- **`clinic-web` (`nginx:stable`):** Mounts the compiled React `frontend/dist`, `infra/nginx/docker-nginx.conf`, and VM3's self-signed certificate (`/etc/ssl/lab/docker.crt` & `docker.key`, `CN=bscs25067-docker`, `SAN=DNS:bscs25067-docker,IP:192.168.67.30`). Serves HTTPS on `:443` with `TLSv1.2 TLSv1.3` and login rate limiting (`5r/m`, `burst=3 nodelay` -> `429`), proxies `/api/` to `http://api:8000`, uses `depends_on: [api]`, and publishes **`443:443` only**.
- **`clinic-api` (custom `./backend/Dockerfile`):** Built on `python:3.12-slim`, running as non-root user `clinic` purely from the container image (**zero host source bind-mounts**). Receives DB credentials, `LAB_IP`, `JWT_SECRET`, and `ENCRYPTION_KEY` via `.env` / environment variables, connects to PostgreSQL at `db:5432`, and publishes **zero host ports**.
- **`clinic-db` (`postgres:16-alpine`):** Persists data in named Docker volume `pgdata:/var/lib/postgresql/data` across container recreation and publishes **zero host ports**.
- **UFW Intentionally Disabled on VM3:** Docker's `DOCKER` `iptables` `DNAT` and `FORWARD` chains bypass UFW's `INPUT` chain; port exposure is governed strictly by Docker's published `ports:` mapping (`443:443` only).

![VM3 UFW Inactive](./Screenshots/vm3-ufw-inactive.png)

*Figure 5.1: `sudo ufw status verbose` and `/etc/ufw/ufw.conf` (`ENABLED=no`) confirming UFW is intentionally disabled on `bscs25067-docker`.*

### 5.2 Network Inspection, Port Isolation, Persistence & Security Retests

1. **`docker network ls` (`Figure 5.2`):** Lists Docker's built-in `bridge`, `host`, and `none` networks alongside our custom bridge network `lab-net` (`aee8f9868e1c`) and the three running containers (`clinic-web` `6eff6569817c`, `clinic-api` `43ea1175b7da`, `clinic-db` `da8e1e7a2d64`).
2. **`docker network inspect lab-net` (`Figure 5.3`):** Reveals `lab-net`'s IPAM subnet (`172.18.0.0/16`, gateway `172.18.0.1`) and dynamically assigned container IPs/MACs: `clinic-db` (`172.18.0.2/16`), `clinic-api` (`172.18.0.3/16`), and `clinic-web` (`172.18.0.4/16`).
3. **`docker exec clinic-web getent hosts api` & `db` (`Figure 5.4`):** Confirms Docker's embedded DNS resolver (`127.0.0.11`) inside `clinic-web` resolves Compose service names dynamically (`api -> 172.18.0.3`, `db -> 172.18.0.2`) with zero manual `/etc/hosts` entries.
4. **`ip addr show` (`Figure 5.5`):** Shows VM3's lab interface `ens34` (`192.168.67.30/24`, MAC `00:0c:29:8a:6a:af`), the kernel Linux bridge `br-aee8f9868e1c` (`172.18.0.1/16`), and three host-side `veth` interfaces (`vethc1f13de@if2`, `veth0e438d4@if2`, `vethfb61f54@if2`) mastered to `br-aee8f9868e1c`.
5. **`sudo iptables -t nat -L -n -v` (`Figure 5.6`):** Shows `PREROUTING`/`OUTPUT` jumping to `DOCKER`, a single `DNAT` rule (`!br-aee8f9868e1c`, `tcp dpt:443 -> 172.18.0.4:443`) for `clinic-web` with **no** DNAT rules for `:8000` or `:5432`, and a `POSTROUTING` `MASQUERADE` rule for `172.18.0.0/16`.
6. **Port Isolation, Persistence & Repeated Security Tests (`Figures 5.7–5.11`):**
   - `nc -vz` against `127.0.0.1:8000` & `5432` returns `Connection refused`, and `nmap -Pn -p 22,80,443,8000,5432 192.168.67.30` on `bscs25067-docker` confirms `22` & `443` `open` while `80`, `5432`, and `8000` are `closed` — whereas `https://localhost/api/v1/health` traverses `clinic-web -> api:8000 -> db:5432` and returns `200 OK` (`{"hostname":"43ea1175b7da","ip":"192.168.67.30","db_reachable":true}`).
   - After `docker compose down && docker compose up -d`, previously created encrypted appointment records remain readable via the API (`pgdata` volume persistence), `POST /api/v1/auth/login` sets `HttpOnly; Secure; SameSite=lax` cookies, unauthenticated/patient requests to `/api/v1/admin/appointments` return `401`/`403`, and rapid login attempts trigger HTTP `429` in `clinic-web` Nginx logs.

![VM3 docker ps and docker network ls](./Screenshots/vm3-docker-network-ls.png)

*Figure 5.2: `docker ps` and `docker network ls` on `bscs25067-docker` showing `lab-net` (`aee8f9868e1c`) and all three containers running (`clinic-db` healthy).*

![VM3 docker network inspect lab-net](./Screenshots/vm3-docker-network-inspect.png)

*Figure 5.3: `docker network inspect lab-net` showing IPAM subnet `172.18.0.0/16`, gateway `172.18.0.1`, and container endpoints (`clinic-db` `.2`, `clinic-api` `.3`, `clinic-web` `.4`).*

![VM3 Docker Embedded DNS Resolution](./Screenshots/vm3-docker-dns.png)

*Figure 5.4: `getent hosts api` (`172.18.0.3`) and `getent hosts db` (`172.18.0.2`) executed inside `clinic-web`.*

![VM3 ip addr show](./Screenshots/vm3-ip-addr.png)

*Figure 5.5: `ip addr show` on `bscs25067-docker` showing `ens34` (`192.168.67.30/24`), bridge `br-aee8f9868e1c` (`172.18.0.1/16`), and the three container `veth` pairs.*

![VM3 iptables nat table](./Screenshots/vm3-iptables-nat.png)

*Figure 5.6: `sudo iptables -t nat -L -n -v` showing the single `DOCKER` `DNAT` rule for `tcp dpt:443 -> 172.18.0.4:443` and `MASQUERADE` for `172.18.0.0/16`.*

![VM3 Local Port Isolation and Health Check](./Screenshots/vm3-local-isolation-health.png)

*Figure 5.7: Local isolation proof (`127.0.0.1:8000` and `:5432` -> `Connection refused`) alongside `curl -sk -i https://localhost/api/v1/health` returning `200 OK` (`"hostname":"43ea1175b7da"`, `"ip":"192.168.67.30"`, `"db_reachable":true`).*

![VM3 Lab IP Port Scan](./Screenshots/vm3-remote-port-isolation.png)

*Figure 5.8: `nmap -Pn -p 22,80,443,8000,5432 192.168.67.30` run against VM3's lab IP (`192.168.67.30`) on `bscs25067-docker`, confirming only `22/tcp` and `443/tcp` are `open` while `80`, `5432`, and `8000` are `closed`.*

![VM3 Volume Persistence Across Down/Up](./Screenshots/vm3-db-persistence.png)

*Figure 5.9: `docker compose down` followed by `docker compose up -d` and authenticated `GET /api/v1/appointments`, proving encrypted appointments survive full container and network teardown via volume `pgdata`.*

![VM3 Auth Cookie and 401/403 RBAC](./Screenshots/vm3-auth-401-403.png)

*Figure 5.10: Repeated Part 1 authentication & authorization verification on the Docker stack (`Set-Cookie` with `HttpOnly; SameSite=lax; Secure`, `401 Unauthorized`, and `403 Forbidden`).*

![VM3 Login Rate Limit 429](./Screenshots/vm3-login-ratelimit-429.png)

*Figure 5.11: Repeated login rate-limit verification against `https://192.168.67.30/api/v1/auth/login` (`401` x4 -> `429` x4) with matching `clinic-web` Nginx container logs.*

### 5.3 Five-Row VM vs. Docker Comparison Table

| Aspect | Two VMs (Parts 2 to 4) | Docker Containers (Part 5) |
| :--- | :--- | :--- |
| **IP assignment** | Each VM has a static RFC 1918 IPv4 address (`192.168.67.10/24` and `.20/24`) configured manually in `/etc/netplan/*.yaml` on an emulated NIC (`ens34` / `ens37`). | Docker Engine's IPAM dynamically assigns each container an ephemeral IPv4 address (`172.18.0.2`–`.4/16`) from the `lab-net` bridge subnet onto a `veth` interface at container start. |
| **Name resolution** | Static mappings must be maintained manually in `/etc/hosts` (`192.168.67.20 api.lab.local`) on VM1 (or via an external DNS server). | Docker runs an embedded DNS server at `127.0.0.11` for containers on user-defined `lab-net`, dynamically resolving Compose service names (`api`, `db`, `web`) to current container IPs. |
| **Isolation / firewalling** | Each VM runs an independent Linux kernel via hardware virtualization; traffic is restricted with host-level stateful UFW rules (`8000/tcp` from `.10` only) and `127.0.0.1` socket binding. | Containers share VM3's kernel and are isolated via Linux namespaces (`net`, `pid`, `mnt`, `uts`) and cgroups; internal network isolation comes from keeping `api` and `db` unpublished inside `lab-net`. |
| **How a port is exposed** | Services bind directly to the VM's NIC IP (`0.0.0.0:443` or `192.168.67.20:8000`) and require an explicit `ufw allow` rule to accept remote traffic. | Only ports listed under `ports:` (`"443:443"` on `web`) are exposed on the host via `iptables -t nat` `DOCKER` `DNAT` rules, leaving `api:8000` and `db:5432` completely unreachable outside `lab-net`. |
| **Start-up time and resources** | Booting two full Ubuntu Server VMs takes 20–40 seconds and reserves fixed hypervisor RAM (`1 GB + 2 GB = 3 GB`) plus separate OS kernels and `systemd` daemons. | Containers boot in 1–3 seconds as lightweight processes sharing VM3's kernel, consuming only the memory and CPU actively used by Nginx, Uvicorn, and `postgres:16-alpine`. |

### 5.4 Part 5 Written Answers

1. **Why can containers reach each other by name on a user-defined network (`lab-net`), but not on the default `bridge` (`docker0`)?**
   - On a **user-defined bridge network** (`lab-net`), Docker configures each container's `/etc/resolv.conf` with `nameserver 127.0.0.11`, pointing to the Docker daemon's embedded DNS server. As containers start or restart on `lab-net`, Docker automatically registers their service names and container names (`api`, `db`, `web`) in that internal DNS zone while forwarding external queries upstream.
   - On the **default `bridge` (`docker0`)**, Docker preserves legacy behavior by copying the host's `/etc/resolv.conf` into containers without enabling the `127.0.0.11` embedded DNS resolver. Containers on `docker0` can therefore reach each other only by raw IP address unless manually wired with the deprecated `--link` flag.

2. **What does NAT (port publishing) do to a packet arriving on port `443` of the host (`192.168.67.30:443`)?**
   - When a client (`192.168.67.1`) sends a TCP packet to `192.168.67.30:443`, it enters VM3's kernel Netfilter stack and hits `nat` `PREROUTING`, which jumps to the `DOCKER` chain.
   - Matching `-p tcp ! -i br-aee8f9868e1c --dport 443 -j DNAT --to-destination 172.18.0.4:443`, Netfilter performs **Destination NAT (DNAT)**, rewriting the destination IP to `clinic-web`'s private container address (`172.18.0.4:443`) and recording the flow in `nf_conntrack`.
   - Because `172.18.0.4` is not a local host address, the kernel routes the packet through the **`FORWARD`** chain (permitted by Docker's `DOCKER` filter rule, bypassing UFW's `INPUT` chain) across bridge `br-aee8f9868e1c` and `veth` into `clinic-web`. Return packets from `172.18.0.4:443` have their **source IP** automatically rewritten back to `192.168.67.30:443` by `nf_conntrack`.

---

## Part 6 — Break and Fix Troubleshooting

### 6.1 Layer-by-Layer Troubleshooting Methodology

All six injected faults were diagnosed strictly bottom-up across the TCP/IP stack (`Link/IP -> Transport/Firewall -> TLS/Application`) rather than guessing:

1. **Layer 3 — Link & IP Routing (`ping`, `ip route get`, `ip -br addr`):** Check interface masks (`/24`) and verify whether packets route directly on-link (`dev ens34` / `ens37`) or escape out the NAT default gateway (`via 172.16.33.2 dev ens33`, recognizable via `ttl=128` and NAT source IP).
2. **Layer 4 — Transport & Stateful Firewall (`nc -vz`, `sudo ss -tulnp`, `sudo ufw status numbered`):** Distinguish **`Connection refused`** (TCP `RST`: packet passed UFW, no process bound on `IP:port`) from **`Connection timed out`** (packet silently `DROP`ped by UFW before reaching any socket).
3. **Layer 6/7 — TLS & Application (`curl -v`, `openssl x509`, Nginx/systemd/PostgreSQL logs):** Check certificate CN/SAN mismatches (`curl: (60)` without `-k`), Nginx `proxy_pass` ports, HTTP error envelopes (`502`, `504`, `500` `db_reachable: false`), and PostgreSQL auth logs (`/var/log/postgresql/*.log`).

> **Pair Execution Note:** **Abdullah Saeed (`BSCS25067`)** injected **Faults #1–#3** on VM1 (`bscs25067-web`) via the VMware console while **Muhammad Aashir Khan (`BSCS25079`)** diagnosed and fixed them; **Muhammad Aashir Khan (`BSCS25079`)** injected **Faults #4–#6** on VM2 (`bscs25067-api`) via the VMware console while **Abdullah Saeed (`BSCS25067`)** diagnosed and fixed them. Average diagnosis and resolution time was 3–4 minutes per fault.

### 6.2 Six-Fault Break-and-Fix Table

| # | Injected By -> Fixed By | Fault | Symptom | Tools Used (In Layer Order) | Root Cause | Fix | Time Taken |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **1** | **Abdullah -> Aashir** | Wrong subnet mask (`/28` instead of `/24`) on VM1 lab NIC `ens34` | Static frontend loads on `https://192.168.67.10/`, but `/api/v1/health` hangs and times out (`curl` timeout / `504 Gateway Time-out`). | 1. `ping 192.168.67.20` (`ttl=128` instead of `64`)<br/>2. `ip route get 192.168.67.20`<br/>3. `ip -br addr show ens34`<br/>4. `curl -sk .../health` | `ens34` had `192.168.67.10/28` (`.1–.14` only), excluding `.20`. Traffic routed `via 172.16.33.2 dev ens33 src 172.16.33.133`, causing VM2 UFW (`ALLOW IN 192.168.67.10`) to drop `:8000`. | Restored `192.168.67.10/24` on `ens34` (`sudo ip addr` / `sudo netplan apply`); verified on-link route and `200 OK` on `/api/v1/health`. | `4 min` |
| **2** | **Abdullah -> Aashir** | Wrong upstream port (`:8001` instead of `:8000`) in VM1 Nginx `proxy_pass` | API requests to `https://192.168.67.10/api/*` fail/time out while VM2 FastAPI is healthy on `:8000`. | 1. `ping 192.168.67.20`<br/>2. `nc -vz 192.168.67.20 8000` (`succeeded!`)<br/>3. `grep -n proxy_pass /etc/nginx/sites-enabled/*`<br/>4. `/var/log/nginx/error.log` | Both `location` blocks in VM1's Nginx site config pointed `proxy_pass` to `http://api.lab.local:8001;` while Uvicorn listened on `:8000` (and VM2 UFW dropped `:8001`). | Restored `proxy_pass http://api.lab.local:8000;` in VM1 Nginx config, ran `sudo nginx -t && sudo systemctl reload nginx`, verified `200 OK`. | `3 min` |
| **3** | **Abdullah -> Aashir** | TLS certificate CN/SAN mismatch on VM1 (`CN=wrong.lab.local`) | Strict TLS client `curl -v --cacert web.crt https://bscs25067-web/api/v1/health` (without `-k`) aborts with `curl: (60) SSL certificate problem`, whereas `-k` works. | 1. `ping 192.168.67.10`<br/>2. `nc -vz 192.168.67.10 443`<br/>3. `curl -v --cacert ...` (no `-k`)<br/>4. `openssl x509 -in /etc/ssl/lab/web.crt -noout -subject -ext subjectAltName` | VM1 served a mismatched cert (`CN = wrong.lab.local`, `DNS:wrong.lab.local`), failing SAN verification for `bscs25067-web`. | Restored valid `/etc/ssl/lab/web.crt` & `web.key` (`CN=bscs25067-web`, `SAN=DNS:bscs25067-web,IP:192.168.67.10`), reloaded Nginx, verified `--cacert` returns `200 OK`. | `4 min` |
| **4** | **Aashir -> Abdullah** | FastAPI backend bound to `127.0.0.1` instead of `192.168.67.20` on VM2 | `https://192.168.67.10/api/v1/health` immediately returns `HTTP/1.1 502 Bad Gateway` from Nginx. | 1. `ping 192.168.67.20`<br/>2. `nc -vz 192.168.67.20 8000` (`Connection refused`)<br/>3. `sudo ss -tulnp` (port `8000`) on VM2<br/>4. `curl -sk -i .../health` | `clinic-api.service` launched Uvicorn with `--host 127.0.0.1` (`LISTEN 127.0.0.1:8000`), causing VM2's TCP stack to reject `.10`'s `SYN` with TCP `RST`. | Restored `--host 192.168.67.20` in `/etc/systemd/system/clinic-api.service`, ran `sudo systemctl daemon-reload && sudo systemctl restart clinic-api`, verified `200 OK`. | `3 min` |
| **5** | **Aashir -> Abdullah** | UFW `deny 8000/tcp` rule inserted at `[2]` before `[3] allow from 192.168.67.10` on VM2 | `https://192.168.67.10/api/v1/health` hangs and times out (`curl (28)` / `504`) despite `uvicorn` listening on `192.168.67.20:8000`. | 1. `ping 192.168.67.20`<br/>2. `nc -vz -w 3 192.168.67.20 8000` (`timed out`)<br/>3. `sudo ss -tulnp` (port `8000`)<br/>4. `sudo ufw status numbered` | Rule `[2] 8000/tcp DENY IN Anywhere` preceded `[3] 8000/tcp ALLOW IN 192.168.67.10`; first-match-wins dropped packets before rule `[3]`. | Deleted shadowing rule via `sudo ufw --force delete deny 8000/tcp`, verified `[1] 22/tcp` & `[2] 8000/tcp` order, confirmed `/api/v1/health` `200 OK`. | `4 min` |
| **6** | **Aashir -> Abdullah** | Wrong PostgreSQL password in VM2 backend `.env` (`DATABASE_URL`) | `GET https://192.168.67.10/api/v1/health` returns `500 Internal Server Error` with `{"code":"DB_UNREACHABLE", ..., "db_reachable":false}`. | 1. `ping 192.168.67.20`<br/>2. `nc -vz 192.168.67.20 8000` & `sudo ss -tulnp` (port `5432`)<br/>3. `curl -sk -i .../health`<br/>4. `sudo tail /var/log/postgresql/*.log` | PostgreSQL listened on `127.0.0.1:5432`, but log showed `FATAL: password authentication failed for user "clinic_app"` (`pg_hba.conf` `scram-sha-256`). | Restored valid `DATABASE_URL` password in VM2 `.env`, restarted `clinic-api`, and verified `200 OK` with `"db_reachable": true`. | `3 min` |

### 6.3 Sanitized Diagnostic Evidence Excerpts

```text
# Fault #1 (L3 Subnet /28 Misroute via NAT Gateway):
192.168.67.20 via 172.16.33.2 dev ens33 src 172.16.33.133 uid 1000
ens34            UP             192.168.67.10/28 fe80::20c:29ff:fe2e:4081/64

# Fault #4 (127.0.0.1 Socket Bind -> TCP RST Connection refused -> 502):
HTTP/1.1 502 Bad Gateway
nc: connect to 192.168.67.20 port 8000 (tcp) failed: Connection refused
tcp   LISTEN 0      2048             127.0.0.1:8000      0.0.0.0:*    users:(("uvicorn",pid=3895,fd=13))

# Fault #5 (UFW Rule Order Shadowing -> DROP Timeout):
[ 1] 22/tcp                     ALLOW IN    192.168.67.1
[ 2] 8000/tcp                   DENY IN     Anywhere
[ 3] 8000/tcp                   ALLOW IN    192.168.67.10

# Fault #6 (PostgreSQL scram-sha-256 Auth Failure -> 500 db_reachable: false):
HTTP/1.1 500 Internal Server Error
{"status":"error","error":{"code":"DB_UNREACHABLE","message":"Database connectivity check failed."},"data":{"hostname":"bscs25067-api","ip":"192.168.67.20","db_reachable":false}}
FATAL:  password authentication failed for user "clinic_app"
DETAIL: Connection matched file "/etc/postgresql/16/main/pg_hba.conf" line 125: "host all all 127.0.0.1/32 scram-sha-256"
```

---

## Bonus Tasks

### Bonus 1 — End-to-End Verified TLS on the VM1 -> VM2 Hop

1. **"Before" Cleartext Capture (`Figure B.1`):** Capturing `sudo tcpdump -i ens37 -A -s 0 'port 8000 and ...'` on `bscs25067-api` while `https://192.168.67.10/api/v1/health` is requested reveals full HTTP headers (`GET /api/v1/health HTTP/1.1`, `X-Forwarded-Proto: https`) and JSON body in cleartext ASCII on the wire.
2. **Backend & Nginx Upgrade (`infra/systemd/clinic-api.service` & `infra/nginx/vm1-lab-bonus.conf`):**
   - On VM2 (`192.168.67.20`), generated `/etc/ssl/lab/api.key` (`chmod 600`) and `/etc/ssl/lab/api.crt` (`CN=api.lab.local`, `SAN=DNS:api.lab.local,IP:192.168.67.20`) and enabled Uvicorn TLS flags `--ssl-keyfile /etc/ssl/lab/api.key --ssl-certfile /etc/ssl/lab/api.crt`.
   - On VM1 (`192.168.67.10`), installed VM2's `api.crt` at `/etc/ssl/lab/api.crt` and configured Nginx with `proxy_pass https://api.lab.local:8000;`, `proxy_ssl_trusted_certificate /etc/ssl/lab/api.crt;`, `proxy_ssl_verify on;`, `proxy_ssl_verify_depth 1;`, `proxy_ssl_server_name on;`, and `proxy_ssl_protocols TLSv1.2 TLSv1.3;`.
3. **"After" Encrypted Capture (`Figure B.2`):** Re-running the identical `tcpdump` capture shows only TLS handshake records (including SNI `api.lab.local`) followed by opaque AES-GCM encrypted TLS application data frames while `https://192.168.67.10/api/v1/health` still returns `200 OK`.

![Bonus 1 tcpdump Before TLS](./Screenshots/bonus1-tcpdump-before-http.png)

*Figure B.1: "Before" `tcpdump` capture on `bscs25067-api` (`ens37`, port `8000`) showing readable plaintext HTTP headers and JSON payload.*

![Bonus 1 tcpdump After TLS](./Screenshots/bonus1-tcpdump-after-https.png)

*Figure B.2: "After" `tcpdump` capture on `bscs25067-api` (`ens37`, port `8000`) showing opaque encrypted TLS application data alongside `200 OK` end-to-end HTTPS health verification.*

### Bonus 2 — ModSecurity v3 + OWASP CRS Web Application Firewall on VM1

- Installed `libmodsecurity3`, the Nginx ModSecurity connector, and `OWASP_CRS/3.3.5` on `bscs25067-web` (`modsecurity on;` in `infra/nginx/vm1-lab-bonus.conf`, `SecRuleEngine On`).
- Added `/usr/share/modsecurity-crs/rules/REQUEST-900-CLINIC-API.conf` (`id:10001`) adding `PATCH` and `DELETE` to `tx.allowed_methods` so legitimate appointment updates and admin deletions pass cleanly while SQLi/XSS anomaly scoring remains active.
- Probing `curl -vk "https://192.168.67.10/api/v1/appointments?q=%27%20OR%201%3D1%20--"` is blocked at VM1 Nginx in Phase 2 (`HTTP/1.1 403 Forbidden`) with `/var/log/nginx/error.log` recording `TX:ANOMALY_SCORE` = `8` exceeding the threshold (`Inbound Anomaly Score Exceeded (Total Score: 8)`) via OWASP CRS rule **`id "949110"`**.

![Bonus 2 ModSecurity WAF SQLi Block](./Screenshots/bonus2-waf-sqli-block.png)

*Figure B.3: `403 Forbidden` SQL injection block (`' OR 1=1 --`) on `bscs25067-web` paired with `/var/log/nginx/error.log` showing OWASP CRS `3.3.5` rule `949110` (`Total Score: 8`).*

---

## Teamwork, Git Repository & Individual Contribution Statements

- **Shared Git Repository:** [https://github.com/Aashir-Codes/CN-PROJECT-1](https://github.com/Aashir-Codes/CN-PROJECT-1)
- **Commit History Verification:** 37 commits across both partners' Git accounts (`Aashir-Codes`: 19 commits; `Abdullah Saeed`: 18 commits), including 3 merged pull requests (`#1`, `#2`, `#3`) covering documentation, frontend, backend, infrastructure configs, live VM screenshots, and report drafting.

### Individual Contribution Statement — Abdullah Saeed (`BSCS25067`, Partner A)

I served as Partner A (`BSCS25067`) and led the frontend tier, VM1 (`bscs25067-web`), reverse-proxy TLS/WAF hardening, and Docker web/network inspection. Specifically, I scaffolded and built the entire React + TypeScript + Tailwind CSS v4 SPA (`frontend/src/`) with all five required pages (`/register`, `/login`, `/change-password`, `/appointments` intake form and list, and `/admin`), wired relative `/api/v1` cookie-authenticated requests via Axios (`withCredentials: true`), provisioned VMware Host-Only networking (`192.168.67.0/24`) and Netplan on VM1, configured Nginx (`:80 -> 301`, `:443` self-signed `TLSv1.2/TLSv1.3`, `5r/m` `429` login rate limiting, `api.lab.local` upstream resolution), hardened VM1 UFW rules, deployed the `clinic-web` container and inspected `lab-net`/DNS/`iptables` NAT on VM3, injected Faults #1–#3 on VM1 and diagnosed/fixed Faults #4–#6 on VM2 during Part 6, and implemented ModSecurity v3 + OWASP CRS (`REQUEST-900-CLINIC-API.conf`) plus Nginx upstream TLS verification (`proxy_ssl_verify on`) for Bonuses 1 and 2.

### Individual Contribution Statement — Muhammad Aashir Khan (`BSCS25079`, Partner B)

I served as Partner B (`BSCS25079`) and led the system architecture/database design, backend REST API, cryptography, VM2 (`bscs25067-api`), and container orchestration. Specifically, I authored the initial architecture documentation (`PRD.md`, `design-doc.md`, `Table.md`, `api-contract.md`, `erd.png`, `checklist.md`), implemented all 13 versioned FastAPI endpoints (`backend/app/`) with SQLAlchemy 2.x ORM, Pydantic v2 validation, Argon2id password hashing, AES-256-GCM field encryption (fresh 12-byte nonce per write), HS256 JWT `HttpOnly; Secure; SameSite=Lax` cookies, role-based access control, idempotent admin seeding (`seed_admin.py`), and 12 automated `pytest` contract tests. On VM2, I configured static Netplan (`ens37`: `192.168.67.20/24`), locked PostgreSQL 16 to `127.0.0.1:5432` with `scram-sha-256`, deployed `clinic-api.service` under `systemd`, configured VM2 UFW least-privilege rules and before/after `nmap` audits, wrote `backend/Dockerfile` and `docker-compose.yml` with persistent volume verification, injected Faults #4–#6 on VM2 and diagnosed/fixed Faults #1–#3 on VM1 during Part 6, and configured VM2 Uvicorn TLS (`api.crt`/`api.key`) and `tcpdump` packet captures for Bonus 1.

---

## Appendix — Submission ZIP & Secret-Exclusion Inventory

- **Included in `Project01_BSCS25067_BSCS25079.zip`:**
  - Frontend source (`frontend/src/`, `frontend/index.html`, `frontend/package.json`, `frontend/vite.config.ts`, `frontend/tsconfig*.json`)
  - Backend source & tests (`backend/app/`, `backend/scripts/`, `backend/tests/`, `backend/requirements*.txt`, `backend/Dockerfile`, `backend/.env.example`)
  - Infrastructure & firewall configs (`infra/nginx/vm1-lab-part2-http.conf`, `infra/nginx/vm1-lab.conf`, `infra/nginx/vm1-lab-bonus.conf`, `infra/nginx/docker-nginx.conf`, `infra/netplan/*.yaml`, `infra/systemd/clinic-api.service`, `infra/ufw/vm1-ufw.txt`, `infra/ufw/vm2-ufw-status-verbose.txt`, `infra/ufw/vm2-ufw-status-numbered.txt`)
  - Root Compose & docs (`docker-compose.yml`, `.env.example`, `README.md`, `docs/`)
- **Strictly Excluded (Verified Absent):** `.env`, `*.key`, `*.crt`, `*.pem`, `frontend/node_modules/`, `frontend/dist/`, `backend/.venv/`, `__pycache__/`.
