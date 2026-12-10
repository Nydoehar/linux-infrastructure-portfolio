# Runbook: LXD Containers + Pi-hole (Docker) — Port 53, DHCP, Routing and DNS Conflicts

| | |
|---|---|
| **Category** | Linux / Networking / Troubleshooting |
| **Stack** | Ubuntu Server, LXD, Docker, Pi-hole, `ufw`, `dnsmasq` (LXD-managed), NetworkManager |
| **Last updated** | 2026-07-05 |
| **Audience** | Sysadmins running Pi-hole in Docker on the same host as LXD |

---

## 1. Overview

### Scenario

An Ubuntu server runs **Pi-hole in Docker** and **LXD** side by side. The goal is for LXD containers on the `lxdbr0` bridge to use Pi-hole as their DNS server.

### Initial symptom

`sudo lxd init` fails because Pi-hole's container is bound to `0.0.0.0:53`, so port 53 is already taken on the host.

### Environment values used in this runbook

| Item | Value | Notes |
|---|---|---|
| Host LAN IP (Pi-hole) | `192.168.1.50` | Replace with your server's LAN IP |
| LXD bridge | `lxdbr0` | |
| Bridge subnet | `10.200.39.0/24` | Bridge address `10.200.39.1/24` |
| DHCP range | `10.200.39.2-10.200.39.254` | Must sit inside the bridge subnet |
| Example containers | Alpine (`apk`), Fedora 44 (`dnf`) | |

### Issue summary

| # | Symptom | Root cause | Fix (short) |
|---|---|---|---|
| 1 | `lxd init` fails, port 53 in use | Pi-hole published on `0.0.0.0:53` | Bind Pi-hole to the LAN IP only |
| 2 | Containers get IPv6 but no IPv4 | DHCP range on a different subnet from the bridge | Align `ipv4.dhcp.ranges` with the bridge subnet |
| 3 | DHCP requests sent, no reply | `ufw` default `deny (incoming)` drops UDP 67/68 | `ufw allow in on lxdbr0` |
| 4 | DNS works, `apk`/`dnf` time out | `ufw` default `deny (routed)` blocks forwarding | `ufw route allow in on lxdbr0` |
| 5 | Fedora container uses the wrong DNS | NetworkManager manages `resolv.conf` | Restart, or set DNS per connection with `nmcli` |

---

## 2. Quick triage checklist

Run these first to locate which problem you are hitting.

```bash
# 1. Who owns port 53 on the host?
sudo ss -lntup | grep ':53 '

# 2. Bridge address vs DHCP range
lxc network show lxdbr0 | grep -E 'ipv4.address|ipv4.dhcp.ranges|dns.mode|raw.dnsmasq'

# 3. Do containers have an IPv4 address?
lxc list -c n4 6

# 4. Firewall policy and rules
sudo ufw status verbose

# 5. DNS inside a container
lxc exec <container> -- cat /etc/resolv.conf
lxc exec <container> -- nslookup example.com 192.168.1.50   # or: dig @192.168.1.50 example.com

# 6. Internet access from inside a container
lxc exec <container> -- ping -c 3 1.1.1.1
```

| If you see… | Go to |
|---|---|
| `lxd init` fails or `address already in use` on port 53 | [Problem 1](#problem-1-pi-hole-occupying-port-53-on-all-interfaces) |
| Container has only an IPv6 address | [Problem 2](#problem-2-containers-get-an-ipv6-address-but-never-an-ipv4-address), then [Problem 3](#problem-3-dhcp-requests-sent-but-no-response) |
| `ping 1.1.1.1` fails but the container has an IPv4 address | [Problem 4](#problem-4-dns-resolves-but-package-updates-time-out) |
| Name resolution works but points at the wrong server | [Problem 5](#problem-5-fedora-container-keeps-using-the-wrong-dns-server) |

---

## 3. Troubleshooting procedures

### Problem 1: Pi-hole occupying port 53 on all interfaces

**Symptom**
`sudo lxd init` fails; port 53 is already in use on the host.

**Diagnose**
```bash
sudo ss -lntup | grep ':53 '
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```
Look for Pi-hole published as `0.0.0.0:53->53/tcp` and `0.0.0.0:53->53/udp`.

**Root cause**
Pi-hole's `docker-compose.yml` binds port 53 on `0.0.0.0`, which conflicts with any other service on the host that needs port 53, including LXD.

**Fix**
Bind Pi-hole's port 53 to the host's specific LAN IP instead of all interfaces:

```yaml
ports:
  - "192.168.1.50:53:53/tcp"
  - "192.168.1.50:53:53/udp"
```

Replace `192.168.1.50` with your server's actual LAN IP, then recreate the container:

```bash
docker compose up -d
```

**Verify**
```bash
sudo ss -lntup | grep ':53 '        # should show 192.168.1.50:53 only, not 0.0.0.0:53
sudo lxd init                        # should now complete
```

**Rollback**
Restore the original `ports:` entries (`"53:53/tcp"`, `"53:53/udp"`) and run `docker compose up -d`.

---

### Problem 2: Containers get an IPv6 address but never an IPv4 address

**Symptom**
`lxc list` shows an IPv6 address for the container and no IPv4 address.

**Diagnose**
```bash
lxc network show lxdbr0
```
Compare `ipv4.address` against `ipv4.dhcp.ranges`:

```
ipv4.address: 10.200.39.1/24
ipv4.dhcp.ranges: 10.62.195.2-10.62.195.254   # wrong subnet, unreachable from the bridge
```

**Root cause**
The bridge address and the DHCP range handed out by LXD's `dnsmasq` were on two different subnets. `dnsmasq` started without error but could never issue a valid lease. IPv6 still worked because it uses SLAAC, not DHCP.

**Fix**
Set the DHCP range to match the bridge's own subnet, then restart the container:

```bash
lxc network set lxdbr0 ipv4.dhcp.ranges="10.200.39.2-10.200.39.254"
lxc restart <container>
```

**Verify**
```bash
lxc list -c n4 6
lxc network list-leases lxdbr0
```
If the container still has no IPv4 address, continue to Problem 3.

**Rollback**
```bash
lxc network unset lxdbr0 ipv4.dhcp.ranges
```
This returns to LXD's default behavior of using the whole bridge subnet.

---

### Problem 3: DHCP requests sent, but no response

**Symptom**
Containers send DHCP discover packets but never receive an offer, so there is still no IPv4 address after fixing the DHCP range.

**Diagnose**
```bash
sudo ufw status verbose
sudo tcpdump -ni lxdbr0 port 67 or port 68
```
Expected in the capture: DHCP discovers from the container and no offers from the bridge. In `ufw status`, the default shows `deny (incoming)` and no rule permits UDP 67/68.

**Root cause**
`ufw`'s default policy is `deny (incoming)`. Only port 53 was explicitly allowed. DHCP (UDP 67/68) was not, so requests arriving on `lxdbr0` were dropped silently before `dnsmasq` could respond.

**Fix**
Allow incoming traffic on the LXD bridge interface:

```bash
sudo ufw allow in on lxdbr0
sudo ufw reload
```

More surgical alternative: allow only DHCP on the bridge instead of all traffic:

```bash
sudo ufw allow in on lxdbr0 to any port 67 proto udp
sudo ufw allow in on lxdbr0 to any port 68 proto udp
```

> If you use the surgical option, also allow DNS (port 53) on `lxdbr0` if containers query a resolver on the host.

**Verify**
```bash
lxc restart <container>
lxc list -c n4 6
```
The container should now show an IPv4 address in `10.200.39.0/24`.

**Rollback**
```bash
sudo ufw status numbered
sudo ufw delete <rule-number>
```

---

### Problem 4: DNS resolves, but package updates time out

**Symptom**
Name resolution works, but `apk` and `dnf` time out when reaching repositories.

**Diagnose**
```bash
lxc exec <container> -- ping -c 3 1.1.1.1          # fails: no forwarding
lxc exec <container> -- nslookup example.com       # works: DNS is fine
sudo ufw status verbose                            # look for "deny (routed)"
```

**Root cause**
`ufw`'s default policy is `deny (routed)`. This blocks traffic forwarded from the container, through `lxdbr0`, out to the internet. It is a separate chain from the one that blocked DHCP in Problem 3.

**Fix**
Allow routed (forwarded) traffic from the LXD bridge:

```bash
sudo ufw route allow in on lxdbr0
sudo ufw reload
```

**Verify**
```bash
lxc exec <container> -- ping -c 3 1.1.1.1
lxc exec <alpine-container> -- apk update
lxc exec <fedora-container> -- dnf check-update
```

**Rollback**
```bash
sudo ufw status numbered
sudo ufw delete <rule-number>
```

---

### Problem 5: Fedora container keeps using the wrong DNS server

**Symptom**
A Fedora container (NetworkManager) ignores the DNS server supplied by DHCP, and manual edits to `/etc/resolv.conf` do not persist.

**Diagnose**
```bash
lxc exec fedora-44 -- cat /etc/resolv.conf
lxc exec fedora-44 -- nmcli dev show | grep DNS
```

**Root cause**
Fedora uses NetworkManager, which manages `/etc/resolv.conf` dynamically. It can ignore or overwrite DHCP-supplied DNS settings, so manual file edits are lost.

**Fix, option A: pick up DHCP-supplied DNS after a restart**
```bash
lxc restart fedora-44
lxc exec fedora-44 -- cat /etc/resolv.conf
```

**Fix, option B: set DNS explicitly on the connection**
```bash
lxc exec fedora-44 -- nmcli con show                       # find the connection name
lxc exec fedora-44 -- nmcli con mod "System eth0" ipv4.dns "192.168.1.50"
lxc exec fedora-44 -- nmcli con up "System eth0"
```

**Verify**
```bash
lxc exec fedora-44 -- cat /etc/resolv.conf                 # should list 192.168.1.50
lxc exec fedora-44 -- resolvectl status 2>/dev/null || true
lxc exec fedora-44 -- getent hosts example.com
```
Confirm the query appears in the Pi-hole query log.

**Rollback**
```bash
lxc exec fedora-44 -- nmcli con mod "System eth0" ipv4.dns ""
lxc exec fedora-44 -- nmcli con up "System eth0"
```

---

## 4. Final working configuration

### Pi-hole (`docker-compose.yml`)

```yaml
ports:
  - "192.168.1.50:53:53/tcp"
  - "192.168.1.50:53:53/udp"
```

### LXD bridge

```bash
lxc network create lxdbr0
lxc network set lxdbr0 dns.mode=none
lxc network set lxdbr0 ipv4.dhcp.ranges="10.200.39.2-10.200.39.254"
lxc network set lxdbr0 raw.dnsmasq="dhcp-option=option:dns-server,192.168.1.50"
lxc profile device add default eth0 nic network=lxdbr0 name=eth0
```

What each setting does:

| Setting | Purpose |
|---|---|
| `dns.mode=none` | LXD's `dnsmasq` does not serve DNS, which avoids a port 53 conflict with Pi-hole |
| `ipv4.dhcp.ranges` | DHCP pool inside the bridge's own subnet |
| `raw.dnsmasq` with `dhcp-option=option:dns-server,...` | Hands Pi-hole's IP to containers as their DNS server via DHCP |
| `lxc profile device add ...` | Attaches new containers to `lxdbr0` by default |

### Firewall (`ufw`)

```bash
sudo ufw allow in on lxdbr0
sudo ufw route allow in on lxdbr0
sudo ufw reload
```

---

## 5. End-to-end verification

```bash
# Pi-hole bound only to the LAN IP
sudo ss -lntup | grep ':53 '

# Bridge configuration
lxc network show lxdbr0

# Firewall rules present
sudo ufw status verbose

# Fresh container gets IPv4 and the correct DNS
lxc launch images:alpine/edge test-dns
lxc list test-dns -c n4 6
lxc exec test-dns -- cat /etc/resolv.conf
lxc exec test-dns -- nslookup example.com
lxc exec test-dns -- apk update

# Cleanup
lxc delete test-dns --force
```

**Success criteria**

- The container receives an IPv4 address in `10.200.39.0/24`.
- `resolv.conf` points to `192.168.1.50`.
- DNS queries appear in the Pi-hole query log.
- Package manager updates complete without timeouts.

---

## 6. Lessons learned

- **Check both subnets whenever DHCP "starts fine" but leases never arrive.** `dnsmasq` does not warn when the DHCP range is unreachable from the bridge.
- **IPv6 working does not prove DHCP works.** SLAAC is independent of DHCP, so an IPv6-only container is a strong hint about DHCP.
- **`ufw` has separate chains for incoming and routed traffic.** Fixing one does not fix the other. Symptom differences: no IPv4 lease points to *incoming*, working DNS but failing package updates points to *routed*.
- **Bind containerized DNS to a specific IP** when the host runs other network services.
- **Do not hand-edit `resolv.conf` on NetworkManager systems.** Configure DNS through `nmcli` or DHCP instead.

---

## 7. References

- LXD network configuration: https://documentation.ubuntu.com/lxd/en/latest/reference/network_bridge/
- LXD and firewalls: https://documentation.ubuntu.com/lxd/en/latest/howto/network_bridge_firewalld/
- Pi-hole Docker documentation: https://github.com/pi-hole/docker-pi-hole
- `ufw` manual: `man ufw`
