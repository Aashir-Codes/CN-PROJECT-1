# UFW Hardening Commands & Saved Outputs (`infra/ufw/`)

> **CRITICAL RULE:** Always add the SSH allow rule (`22/tcp` from `192.168.67.1`) **before** running `sudo ufw enable` so you do not lock yourself out of SSH!
> **VM3 (`bscs25067-docker`):** Keep UFW **DISABLED** (`sudo ufw disable`).

---

## 1. VM1 (`bscs25067-web` — `192.168.67.10`) — Abdullah

```bash
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 1. SSH from Admin Host PC ONLY (192.168.67.1)
sudo ufw allow from 192.168.67.1 to any port 22 proto tcp

# 2. HTTP (:80 -> 301 redirect) and HTTPS (:443) from anywhere
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

sudo ufw --force enable
sudo ufw status verbose
sudo ufw status numbered

# Save output into the repo for final ZIP submission:
sudo ufw status verbose > infra/ufw/vm1-ufw-status-verbose.txt
sudo ufw status numbered > infra/ufw/vm1-ufw-status-numbered.txt
```

---

## 2. VM2 (`bscs25067-api` — `192.168.67.20`) — Aashir

```bash
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 1. SSH from Admin Host PC ONLY (192.168.67.1)
sudo ufw allow from 192.168.67.1 to any port 22 proto tcp

# 2. FastAPI (8000/tcp) from VM1 Nginx Reverse Proxy (192.168.67.10) ONLY
sudo ufw allow from 192.168.67.10 to any port 8000 proto tcp

# 3. DO NOT add any rule for 5432/tcp (PostgreSQL is bound strictly to 127.0.0.1:5432)

sudo ufw --force enable
sudo ufw status verbose
sudo ufw status numbered

# Save output into the repo for final ZIP submission:
sudo ufw status verbose > infra/ufw/vm2-ufw-status-verbose.txt
sudo ufw status numbered > infra/ufw/vm2-ufw-status-numbered.txt
```

---

## 3. Before & After `nmap` Verification Commands (Run from `.1` and `.30`)

Run **before** enabling UFW and **after** enabling UFW from both the Host PC (`192.168.67.1`) and VM3 (`192.168.67.30`):

```bash
nmap -Pn -p 22,80,443,8000,5432 192.168.67.10
nmap -Pn -p 22,80,443,8000,5432 192.168.67.20
```
