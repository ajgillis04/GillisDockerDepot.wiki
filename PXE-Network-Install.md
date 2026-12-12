# PXE Network Install

## Introduction
The `pxe` container lets a PC install Windows 11 straight from the network: turn on network boot in the PC's firmware, power it on, and it starts the [Windows11-Unattended](https://github.com/ajgillis04/Windows11-Unattended) installer. **Secure Boot stays on**, because the PC is handed Microsoft's own signed boot manager.

It is dnsmasq running as a **proxy-DHCP + TFTP** server only. It never hands out IP addresses and does no DNS, so it runs next to your existing DHCP server (router or Pi-hole) without changing it. It only answers PCs that ask to network-boot.

A PC with **one disk and no partitions** partitions and installs on its own. Any other PC stops at Windows Setup's disk page, so nothing is wiped by accident.

![PXE boot](https://raw.githubusercontent.com/ajgillis04/Windows11-Unattended/main/docs/images/pxe-boot.png)

How the build itself works, the screenshots of an install, and how to make the boot files are all in the [Windows11-Unattended wiki](https://github.com/ajgillis04/Windows11-Unattended/wiki/Network-Install-PXE).

---

## Step 1: Pick the host
Any always-on Linux box on the same LAN works; a Raspberry Pi 4 is plenty (in this stack it runs on [server3](Server-3-Raspberry-Pi)). It needs about 10 GB of disk for a copy of the Windows build.

The container uses **host networking** (DHCP is broadcast). Don't run it on a host where a Pi-hole has DHCP turned on: both want port 67.

---

## Step 2: Add the service
`compose/server3/pxe.yaml` builds a small local image (`scripts/pxe/Dockerfile`, Alpine + dnsmasq). Copy it to your server folder if needed and add it to the `include:` list:

```yaml
include:
  - ${COMPOSE_DIR}/pxe.yaml
```

It uses `SERVER_IP` from `.env` (the host's LAN address) and, optionally, `PXE_INTERFACE` (default `eth0`).

---

## Step 3: The SMB share
Windows Setup reads the installation files from a read-only share on the same host. With Samba installed on the host:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin pxe
sudo pdbedit -a -u pxe            # set a password: letters and digits, 16+ characters
```

If `smbpasswd` or `pdbedit` hangs, your `smb.conf` has `unix password sync = yes`; run `pdbedit --option="unix password sync=no" -a -u pxe` instead.

Add to `/etc/samba/smb.conf`, then `sudo smbcontrol smbd reload-config`:

```ini
[win11]
path = /path/to/appdata/pxe/win11
browseable = no
read only = yes
valid users = pxe
```

---

## Step 4: Copy the files
On the Windows build machine, build the ISO and the network files (see the [Windows11-Unattended wiki](https://github.com/ajgillis04/Windows11-Unattended/wiki/Network-Install-PXE)). Then copy:

| From (build machine) | To (this host) |
|---|---|
| `build\pxe\tftp\*` | `${DOCKERDIR}/pxe/tftp/` (world-readable) |
| `build\Windows 11\*` + `build\pxe\autounattend-pxe.xml` + `autounattend-wipe.xml` | `${DOCKERDIR}/pxe/win11/` (readable by the `pxe` group only: it holds your product keys) |

```bash
sudo chown -R $USER:pxe ${DOCKERDIR}/pxe/win11
sudo chmod -R u=rwX,g=rX,o= ${DOCKERDIR}/pxe/win11
```

---

## Step 5: Start it

```bash
docker compose -f docker-compose-server3.yaml up -d --build --no-deps pxe
docker logs -f pxe.${HOST_NAME}
```

You should see `DHCP, proxy on subnet ...` and `TFTP root is /tftp`. When a PC network-boots, each request and file shows up in the log (`sent /tftp/bootmgfw.efi`, `sent /tftp/sources/boot.wim`, ...). A few `file ... not found` lines for optional boot files are normal.

---

## Step 6: Each PC (once)
In the firmware setup turn on **network boot** (PXE / Network Stack / UEFI network boot). Leave Secure Boot on. A PC with a blank disk then boots from the network by itself; a PC that already has Windows needs the boot menu (often F12).

---

## Notes
- The share password is inside `boot.wim`, which any device on the LAN can download over TFTP. Use an account that can only read this one share.
- The boot image is about 600 MB over TFTP: roughly a minute on a Pi 4.
- After Setup's first restart the PC boots from its disk; Setup puts itself first in the boot order.

[Back to Home](Home)
