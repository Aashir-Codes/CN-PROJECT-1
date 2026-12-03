# Report Section: Part 5 — Deployment on Docker Containers (`bscs25067-docker`)

**Project:** Clinic Patient Appointment & Intake Portal (`192.168.67.0/24`)  
**Target Host:** VM3 `bscs25067-docker` (`192.168.67.30/24`, UFW **Disabled**)  
**Partner A:** Abdullah Saeed (`BSCS25067` — `web` Nginx TLS/Rate-Limit Container & Network Inspection)  
**Partner B:** Muhammad Aashir Khan (`BSCS25079` — Custom `api` Dockerfile, `docker-compose.yml` & Persistence/Security Tests)

---

## 5.1 Container Architecture Overview

All three application tiers run on `bscs25067-docker` (`192.168.67.30/24`) via `docker-compose.yml` attached to a single user-defined bridge network (`name: lab-net`):

- **`clinic-web` (`nginx:stable`):** Mounts the compiled React SPA (`./frontend/dist`), `infra/nginx/docker-nginx.conf`, and VM3's self-signed TLS certificate (`/etc/ssl/lab/docker.crt` & `docker.key`, `CN=bscs25067-docker`, `SAN=DNS:bscs25067-docker,IP:192.168.67.30`). Enforces `TLSv1.2 TLSv1.3` and login rate limiting (`5r/m`, `burst=3 nodelay` → `429`), proxies `/api/` to `http://api:8000`, uses `depends_on: [api]`, and publishes **`443:443` only**.
- **`clinic-api` (custom `./backend/Dockerfile`):** Built on `python:3.12-slim` running as unprivileged user `clinic` purely from the container image (**zero host source code bind-mounts**). Loads credentials, `JWT_SECRET`, and `ENCRYPTION_KEY` via environment variables from `.env`, connects to PostgreSQL at `db:5432`, and publishes **zero host ports**.
- **`clinic-db` (`postgres:16-alpine`):** Stores data in persistent named Docker volume `pgdata:/var/lib/postgresql/data` so user accounts and AES-256-GCM encrypted appointments survive `docker compose down && docker compose up -d`, and publishes **zero host ports**.
- **Host Firewall Policy:** UFW is intentionally kept **disabled (`Status: inactive`, `ENABLED=no`)** on `bscs25067-docker` because Docker's `PREROUTING`/`DOCKER` `iptables` DNAT rules bypass UFW's `INPUT` chain; host exposure is governed strictly by Docker port publishing (`443:443` only).

---

## 5.2 What Each Docker Network Inspection Command Reveals

1. **`docker network ls` (`vm3-docker-network-ls.png`):** Lists Docker networks on VM3 (`bridge`, `host`, `none`, and our custom `bridge`-driver network `lab-net` with ID `aee8f9868e1c`) alongside the three running containers (`clinic-web` `6eff6569817c`, `clinic-api` `43ea1175b7da`, `clinic-db` `da8e1e7a2d64`).
2. **`docker network inspect lab-net` (`vm3-docker-network-inspect.png`):** Shows the private IPAM subnet and gateway allocated by Docker Engine to `lab-net` (`172.18.0.0/16`, gateway `172.18.0.1`) along with the container IPv4 and MAC addresses assigned to `clinic-db` (`172.18.0.2/16`), `clinic-api` (`172.18.0.3/16`), and `clinic-web` (`172.18.0.4/16`).
3. **`docker exec clinic-web getent hosts api` & `docker exec clinic-web getent hosts db` (`vm3-docker-dns.png`):** Queries glibc name resolution inside `clinic-web`, proving Docker's embedded DNS server (`127.0.0.11`) resolves `api -> 172.18.0.3` and `db -> 172.18.0.2` dynamically without manual `/etc/hosts` entries.
4. **`ip addr show` (`vm3-ip-addr.png`):** Reveals VM3's lab NIC `ens34` (`192.168.67.30/24`, MAC `00:0c:29:8a:6a:af`), the Linux kernel virtual bridge `br-aee8f9868e1c` (`172.18.0.1/16`), and three host-side `veth` pairs (`vethc1f13de@if2`, `veth0e438d4@if2`, `vethfb61f54@if2`) mastered to `br-aee8f9868e1c`.
5. **`sudo iptables -t nat -L -n -v` (`vm3-iptables-nat.png`):** Displays Netfilter's `nat` table:
   - `PREROUTING` / `OUTPUT` jump incoming traffic to the **`DOCKER`** chain.
   - Inside **`DOCKER`**, a single **`DNAT`** rule matches TCP packets arriving on non-bridge interfaces (`!br-aee8f9868e1c`) for **`tcp dpt:443`** and rewrites their destination to **`172.18.0.4:443`** (`clinic-web`)—with **zero** DNAT rules for `:8000` or `:5432`.
   - `POSTROUTING` contains a **`MASQUERADE`** (SNAT) rule for outbound traffic originating from `172.18.0.0/16 !br-aee8f9868e1c`.
6. **Port Isolation Proof (`vm3-local-isolation-health.png` & `vm3-remote-port-isolation.png`):** Probing `127.0.0.1:8000` & `127.0.0.1:5432` with `nc -vz` (`Connection refused`) and scanning `192.168.67.30` with `nmap -Pn -p 22,80,443,8000,5432` confirm ports `8000` and `5432` are **`closed`** outside `lab-net`, while `curl -sk -i https://localhost/api/v1/health` traverses `443 -> clinic-web -> api:8000 -> db:5432` and returns `200 OK` (`{"hostname":"43ea1175b7da","ip":"192.168.67.30","db_reachable":true}`).

---

## 5.3 Compare VMs and Containers (5-Row Comparison Table)

| Aspect | Two VMs (Parts 2 to 4) | Docker Containers (Part 5) |
| :--- | :--- | :--- |
| **IP assignment** | Each VM is assigned a static RFC 1918 IPv4 address (`192.168.67.10/24` and `.20/24`) manually in `/etc/netplan/*.yaml` on a hypervisor-emulated NIC (`ens34` / `ens37`). | Docker Engine's built-in IPAM dynamically assigns each container an ephemeral private IPv4 address (e.g., `172.18.0.x/16`) from the `lab-net` bridge subnet on a `veth` interface when the container starts. |
| **Name resolution** | Static host-to-IP mappings must be maintained manually in `/etc/hosts` (`192.168.67.20 api.lab.local`) on VM1 (or via an external DNS server). | Docker runs an embedded DNS server at `127.0.0.11` inside every container on user-defined `lab-net`, automatically resolving Compose service names (`api`, `db`, `web`) to current container IPs. |
| **Isolation / firewalling** | Each VM runs a separate Linux kernel with full hardware virtualization; network access is restricted via host-level stateful UFW rules (`8000/tcp` from `.10` only) and `127.0.0.1` socket binding. | Containers share VM3's single Linux kernel and are isolated via Linux namespaces (`net`, `pid`, `mnt`, `uts`) and cgroups; network isolation comes from placing containers on private `lab-net` without publishing internal ports. |
| **How a port is exposed** | A service binds directly to the VM's NIC IP (`0.0.0.0:443` or `192.168.67.20:8000`) and is permitted externally by adding an explicit `ufw allow` rule on that VM. | Only ports declared under `ports:` (`"443:443"` on `web`) are exposed on VM3 via `iptables -t nat` `DOCKER` `DNAT` rules (and `docker-proxy`), leaving `api:8000` and `db:5432` completely unreachable from the host or LAN. |
| **Start-up time and resources** | Booting two full Ubuntu Server VMs takes 20–40 seconds and reserves fixed hypervisor RAM (1 GB + 2 GB = 3 GB) and full guest OS kernels/systemd daemons per VM. | Containers start in 1–3 seconds as lightweight host processes sharing VM3's kernel, consuming only the memory/CPU actually used by Nginx, Uvicorn, and PostgreSQL (`postgres:16-alpine`). |

---

## 5.4 Part 5 Written Answers

1. **Why can containers reach each other by name on a user-defined network (`lab-net`), but not on the default `bridge` (`docker0`)?**
   - On a **user-defined bridge network** (`lab-net`), Docker Engine configures each container's `/etc/resolv.conf` with `nameserver 127.0.0.11`, pointing to an embedded DNS resolver built into the Docker daemon. Whenever containers start, stop, or restart on `lab-net`, Docker dynamically registers and updates their service names and container names (`api`, `db`, `web`) in that internal DNS table (while forwarding external domain queries upstream).
   - On the **default `bridge` (`docker0`)**, Docker preserves legacy backward-compatibility behavior: it copies the host's `/etc/resolv.conf` directly into the container without enabling the embedded `127.0.0.11` service-discovery DNS daemon. Consequently, containers on the default `bridge` can only reach each other by raw IPv4 address unless manually linked with the deprecated `--link` flag (which merely injected static `/etc/hosts` lines). User-defined bridges also provide clean group isolation and allow attaching/detaching containers on the fly.

2. **What does NAT (port publishing) do to a packet arriving on port `443` of the host (`192.168.67.30:443`)?**
   - When a client (`192.168.67.1`) sends a TCP packet to `192.168.67.30:443`, the packet enters VM3's kernel Netfilter stack and hits the `nat` table's **`PREROUTING`** chain, which jumps to the **`DOCKER`** chain.
   - Matching the published port rule (`-p tcp ! -i br-<id> --dport 443 -j DNAT --to-destination <clinic-web-IP>:443`), Netfilter performs **Destination NAT (DNAT)**: it rewrites the packet's **destination IP address** from `192.168.67.30` to `clinic-web`'s internal `lab-net` IP (e.g., `172.18.0.4:443`) and records this translation in `nf_conntrack`.
   - Because the destination IP is now `172.18.0.4` (not a local host IP), Linux routes the packet through the **`FORWARD`** chain (where Docker's `DOCKER` filter rule permits `-d 172.18.0.4 --dport 443`—bypassing UFW's `INPUT` chain!) across the virtual bridge `br-<id>` and `veth` pair into `clinic-web`.
   - When `clinic-web` sends reply packets from `172.18.0.4:443` back to `192.168.67.1`, `nf_conntrack` automatically reverses the translation (rewriting the **source IP** back to `192.168.67.30:443`) so the client sees a seamless TCP/TLS session with `192.168.67.30:443`.
