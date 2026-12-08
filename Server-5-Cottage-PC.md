# Server 5: Cottage PC

A small, low-power Ubuntu PC that runs the cottage's network on its own, so the cottage works even when the link home is down.

## The Machine

| Part | What it is |
|---|---|
| Model | Lenovo ThinkCentre M93p (small form factor) |
| CPU | Intel Core i5-4570T (4th generation, 4 cores, low power), Intel HD 4600 graphics |
| Memory | 8 GB |
| Storage | 500 GB hard drive |
| OS | Ubuntu 24.04 LTS |
| Network | The internet provider's router at the cottage, with Pi-hole handing out addresses on the main network; guests stay on the provider's router |

## Why It Runs What It Does

| Service | Why here |
|---|---|
| [[Pi‐hole Setup Guide]] (DNS and DHCP) | Ad blocking and fixed addresses for the cottage's own devices. |
| [[Remote Site VPN Setup Guide]] | The cottage's own WireGuard VPN, and a client connection to the home VPN for alerts, backups and a way in. |
| [[Guacamole Setup Guide]], [[Guacd Setup Guide]], [[MariaDB Setup Guide]] | Remote desktop from a browser if the VPN isn't an option. |
| [[Homepage]] | A start page for the cottage's devices. |
| [[Cloudflared Tunnel Setup]], [[Cloudflare DDNS Setup Guide]] | Outside access and a name that follows the cottage's IP. |
| [[Tdarr Node Setup Guide]] | Extra transcoding capacity. |
| [[Watchtower Setup Guide]], [[Repo Updater Setup Guide]], [[Portainer Setup Guide]] | Upkeep. |

[Back to Home](Home)
