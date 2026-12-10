# Linux Systems Administration Portfolio (`Nydoehar`)

Practical Linux infrastructure deployments, service configurations, and real-world troubleshooting runbooks built and validated on **Ubuntu Server** using **Docker / Portainer**, **LXD**, and **UFW**.

## Repository Structure

```text
linux-infrastructure-portfolio/
├── README.md
├── .gitignore
├── infrastructure-lab/
│   ├── pihole-unbound-dns/      # Recursive DNS resolver & network-wide sinkhole (Docker/Portainer)
│   └── samba-file-server/       # Containerized SMB file server & systemd client automounts
└── runbooks-troubleshooting/
    └── lxd-pihole-dns-dhcp-ufw.md  # Root-cause diagnostics for LXD, Pi-hole port 53, DHCP, & UFW
```

## Architecture Overview

```text
LAN Clients & LXD Containers (lxdbr0)
        │
        ├──► DNS (TCP/UDP 53) ──► Ubuntu Host (UFW) ──► Pi-hole ──► Unbound (5335) ──► Root DNS
        │
        └──► SMB (TCP 445)    ──► Ubuntu Host (UFW) ──► Samba Container ──► Host Storage (${SAMBA_HOST_PATH}:/shared:rw)
```

## Projects & Runbooks Index

| Path | Stack / Tools | Core Sysadmin Skills Demonstrated |
| :--- | :--- | :--- |
| [`infrastructure-lab/pihole-unbound-dns/`](infrastructure-lab/pihole-unbound-dns/) | Ubuntu Server, Docker, Portainer, Pi-hole, Unbound | Recursive DNS resolution with `root.hints`, DNSSEC hardening, isolated bridge networking, explicit IP port binding (`53`), and `.env` templating |
| [`infrastructure-lab/samba-file-server/`](infrastructure-lab/samba-file-server/) | Ubuntu Server, Docker, Portainer, Samba (`dockurr/samba`), CIFS, `systemd` | SMB2/SMB3 file sharing, custom `smb.default` tuning, `UID`/`GID` permission alignment, and client `/etc/fstab` `x-systemd.automount` configuration |
| [`runbooks-troubleshooting/lxd-pihole-dns-dhcp-ufw.md`](runbooks-troubleshooting/lxd-pihole-dns-dhcp-ufw.md) | Ubuntu Server, LXD (`lxdbr0`), `dnsmasq`, `UFW`, Docker, `NetworkManager` | Multi-layer network debugging: port `53` collisions, DHCP subnet mismatches, `UFW` incoming vs. routed chains, and guest resolver overrides |

## Core Competencies Demonstrated

* **DNS & Network Services:** Deploying an upstream recursive resolver (`Unbound`) behind a filtering forwarder (`Pi-hole`) without leaking queries to third-party DNS providers.
* **Containerized Service Management:** Managing multi-container and standalone services via **Docker Compose** and **Portainer** with persistent bind mounts, healthchecks, and sanitized environment variable templates.
* **Linux Storage & File Sharing:** Configuring **Samba** shares with host `UID`/`GID` mapping and resilient client mounts via `systemd` automount units and restricted credentials files.
* **Host Networking & Firewalling:** Diagnosing and resolving interface binding conflicts, virtual bridge (`lxdbr0`) DHCP ranges, and `UFW` ingress/forwarding rules.

## Contact

* **GitHub:** [Nydoehar/linux-infrastructure-portfolio](https://github.com/Nydoehar/linux-infrastructure-portfolio)
* **LinkedIn:** [linkedin.com/in/Nydoehar](https://www.linkedin.com/in/yann-silva-melo/)
* **Email:** `bunger2@hotmail.com`
