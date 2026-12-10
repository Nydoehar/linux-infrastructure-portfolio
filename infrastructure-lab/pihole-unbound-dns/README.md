# Pi-hole + Unbound Recursive DNS Stack

A containerized DNS sinkhole and recursive resolver deployment running on **Ubuntu Server** (managed via **Portainer**), pairing **Pi-hole** for ad/tracker filtering with **Unbound** acting as a local recursive DNS resolver using a downloaded `root.hints` file.

## Architecture & Traffic Flow

```text
LAN / LXD Clients
      │
      ▼ (TCP/UDP 53)
Ubuntu Server Host (<HOST_LAN_IP>, managed with UFW)
      │
      ▼ (Docker port publish)
Pi-hole Container (<PIHOLE_IPV4_ADDRESS>:53)
      │  • Filters domains via blocklists
      │  • Forwards non-blocked queries to Unbound
      ▼ (UDP/TCP 5335 on dns_net)
Unbound Container (<UNBOUND_IPV4_ADDRESS>:5335)
      │  • Resolves recursively starting from /var/lib/unbound/root.hints
      │  • Enforces DNSSEC hardening and private-address filtering
      ▼
Authoritative Root / TLD / Authoritative Name Servers
```

## Repository Contents

* `docker-compose.yml` — Parameterized Compose stack defining the isolated `dns_net` bridge network (`172.23.0.0/16`), `pihole`, and `unbound` services.
* `.env.example` — Template of required environment variables, host bindings, network addresses, and bind-mount paths.
* `unbound.conf` — Recursive resolver configuration listening on port `5335` (IPv4 enabled, IPv6 disabled), using `/var/lib/unbound/root.hints`, DNSSEC hardening, prefetching, private-range protection, and access control restricted to `127.0.0.0/8` and `172.23.0.0/16`.

## Key Configuration & Operational Details

* **Explicit Host IP Binding:** Port `53` (TCP/UDP) and the Pi-hole web UI port (`${PIHOLE_WEB_PORT}` -> `80`) are bound to `${HOST_LAN_IP}` rather than `0.0.0.0` to avoid port collisions with other services (such as LXD or host DNS listeners).
* **Isolated Internal DNS Network:** Both containers communicate over a dedicated `dns_net` bridge network (`172.23.0.0/16`), with Unbound reachable at `172.23.0.2#5335` and Pi-hole assigned `172.23.0.3`.
* **Local Root Hints & DNSSEC:** Unbound references a local `root.hints` file mounted at `/var/lib/unbound/root.hints` and enables `harden-glue` and `harden-dnssec-stripped`, while disabling IPv6 (`do-ip6: no`) and `use-caps-for-id: no`.
* **Persistent State:** Host bind mounts preserve Pi-hole state (`etc-pihole`, `dnsmasq.d`) and Unbound configuration/root hints across container recreations and updates.

## Prerequisites

1. **Free Port 53 on the Target Host IP:** Ensure no other service (such as `systemd-resolved` stub listener or `dnsmasq`) is bound to `${HOST_LAN_IP}:53`.
2. **Download Root Hints:** Fetch the current root server list into your persistent storage directory before starting the stack (so Docker does not create an empty directory where a file is expected):
   ```bash
   mkdir -p /srv/docker/pihole-unbound
   curl -o /srv/docker/pihole-unbound/root.hints https://www.internic.net/domain/named.root
   ```
3. **Firewall Rules (UFW):** Allow DNS queries from your LAN/bridge subnets to `${HOST_LAN_IP}` on TCP/UDP port `53` (and web UI access on `${PIHOLE_WEB_PORT}` if managed remotely).

## Deployment (Portainer)

1. Place `unbound.conf` and the downloaded `root.hints` file inside your `${STACK_DATA_DIR}` directory on the host.
2. In **Portainer**, go to **Stacks** -> **Add stack** and paste the contents of `docker-compose.yml` (or link your Git repository).
3. Load the variables from `.env.example` into Portainer's **Environment variables** section, updating `${HOST_LAN_IP}`, `${STACK_DATA_DIR}`, `${TZ}`, and `${FTLCONF_WEBSERVER_API_PASSWORD}` for your environment.
4. Deploy the stack and confirm both `unbound` and `pihole` containers start cleanly.

## Verification & Troubleshooting

* **Test recursive resolution and DNSSEC directly against Unbound:**
  ```bash
  docker exec pihole dig @172.23.0.2 -p 5335 cloudflare.com +dnssec
  ```
* **Test Pi-hole DNS resolution from the host or a LAN client:**
  ```bash
  dig @<YOUR_HOST_LAN_IP> example.com
  ```
* **Check container status and recent logs:**
  ```bash
  docker ps --filter "name=pihole" --filter "name=unbound"
  docker logs unbound --tail 50
  ```
* **Related Troubleshooting Notes:** See `runbooks-troubleshooting/` in this repository for documented root causes and fixes covering port `53` collisions with LXD, `ufw` incoming/routed rules on bridge interfaces, and container guest DNS resolution.