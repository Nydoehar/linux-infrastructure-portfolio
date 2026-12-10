# Samba File Server (Docker)

A containerized **Samba** SMB file server running on **Ubuntu Server** via the `dockurr/samba` image (managed with **Portainer**), backed by a host bind mount, customized via `smb.default`, and mounted on Linux clients using `systemd.automount`.

## Architecture & Mount Flow

```text
Linux Client (/mnt/smb_share via systemd automount + CIFS)
      │
      ▼ (TCP 445)
Ubuntu Server Host (Docker port publish)
      │
      ▼ (/mnt/samba -> /shared)
Samba Container (dockurr/samba)
      │  • Authenticates SMB user (UID/GID 1000)
      │  • Applies custom /etc/samba/smb.default
      ▼
Host Storage (/mnt/samba)
```

## Repository Contents

* `docker-compose.yml` — Parameterized Compose definition for the `samba` service, port `445/tcp`, user/group mapping (`UID`/`GID` `1000`), and persistent storage mount.
* `.env.example` — Template of required environment variables, share settings, and storage paths (using placeholder credentials).
* `smb.default` — Custom Samba configuration template disabling printing and MS-DFS (`host msdfs = no`), enforcing `server min protocol = SMB2`, and configuring extended attributes (`ea support = yes`) and macOS `vfs_fruit` options.
* `README.md` — Deployment steps, security/permission notes, client `/etc/fstab` automount configuration, and verification commands.

## Key Configuration & Operational Details

* **UID/GID Alignment:** Running the container with `UID=1000` and `GID=1000` (and matching `uid=1000,gid=1000` on client CIFS mounts) avoids file ownership mismatches between the host filesystem and SMB clients.
* **Persistent `smb.default` Override:** Binding a custom `smb.default` file into `/etc/samba/smb.default` preserves global Samba tuning (`host msdfs = no`, `server min protocol = SMB2`, `disable spoolss = yes`, and `vfs_fruit` settings) across container recreations.
* **On-Demand Client Mounting (`/etc/fstab`):** Using `_netdev`, `x-systemd.automount`, and `x-systemd.idle-timeout=60min` mounts the share automatically on access, disconnects after inactivity, and prevents boot hangs if the file server is unreachable.

## Deployment (Portainer)

1. Place your customized `smb.default` file in your persistent config directory on the host (for example, `/srv/docker/samba/smb.default`).
2. In **Portainer**, go to **Stacks** -> **Add stack** and paste `docker-compose.yml`.
3. Add the variables from `.env.example` into Portainer's **Environment variables** section, replacing `SAMBA_PASS` and storage paths with your environment's values.
4. Deploy the stack and verify that the `samba` container reaches a `healthy` status.

## Client `/etc/fstab` Automount Configuration

1. Create a restricted credentials file on the Linux client (`chmod 600 ~/.smbcredentials`):
   ```ini
   username=YOUR_SAMBA_USER
   password=YOUR_SAMBA_PASSWORD
   ```

2. Add the automount entry to `/etc/fstab` (adjusting the server IP, share name, mount point, and `uid`/`gid` as needed):
   ```text
   //192.0.2.10/samba /mnt/smb_share cifs credentials=/home/youruser/.smbcredentials,_netdev,uid=1000,gid=1000,iocharset=utf8,x-systemd.automount,x-systemd.idle-timeout=60min 0 0
   ```

3. Reload `systemd` and activate the automount unit:
   ```bash
   sudo mkdir -p /mnt/smb_share
   sudo systemctl daemon-reload
   sudo systemctl restart remote-fs.target
   ```

## Verification & Troubleshooting

* **Check container status and built-in SMB3 healthcheck:**
  ```bash
  docker ps --filter "name=samba"
  docker inspect --format='{{.State.Health.Status}}' samba
  ```
* **Validate active Samba configuration syntax inside the container:**
  ```bash
  docker exec samba testparm -s
  ```
* **Verify share visibility and authentication from a client:**
  ```bash
  smbclient -L //192.0.2.10 -U YOUR_SAMBA_USER
  ```
