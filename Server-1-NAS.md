# Server 1: NAS

The main server. It holds the data and runs everything the household relies on day to day.

## The Machine

| Part | What it is |
|---|---|
| Model | QNAP TVS-682 |
| CPU | Intel Core i7-7700 (4 cores / 8 threads, Intel HD 630 graphics) |
| Memory | 32 GB |
| Storage | About 49 TB of hard-drive storage, plus an SSD volume for apps |
| Network | 10 Gb Ethernet to the core switch |
| Power | On a UPS, which warns Home Assistant and can shut the NAS down cleanly |

## Why It Runs What It Does

The rule here: **if it must always be up, or it needs the data close by, it runs on the NAS.**

| Group | Services | Why here |
|---|---|---|
| Media | [[Plex Media Server Setup Guide]], [[Sonarr Setup Guide]], [[Radarr Setup Guide]], [[Lidarr Setup Guide]], [[Prowlarr Setup Guide]], [[Bazarr Setup Guide]], [[Seerr Setup Guide]], [[Tautulli Setup Guide]], [[Maintainerr Setup Guide]], [[Profilarr Setup Guide]], [[Cleanuparr Setup Guide]], [[Soulseek Setup Guide]], [[Spotify‐to‐Plex Setup Guide]] | They read and write the library directly. Plex uses the CPU's built-in graphics for transcoding. |
| Downloads | [[SABnzbd Setup Guide]], [[Gluetun and Transmission Setup Guide]] | Downloads land straight on the storage they're imported into. Torrents only go out through the VPN container. |
| Transcoding | [[Tdarr Server Setup Guide]] and a node | The Tdarr server lives with the library; nodes on other machines add GPU workers. |
| Home | [[Home Assistant Setup Guide]], [[Mosquitto Setup Guide]], [[Govee2MQTT Setup Guide]], [[Frigate NVR Setup Guide]] | Home automation and cameras must keep running when the desktops are off. Frigate uses the Intel graphics for video decoding. |
| Files and family | [[Nextcloud Setup Guide]], [[Photoprism Setup Guide]], [[Mealie Setup Guide]], [[Syncthing Setup Guide]] | Files, photos and recipes live on the NAS storage. Syncthing copies backups to an offsite server. |
| Passwords | [[Vaultwarden Setup Guide]] | The live vault. A nightly standby copy runs on [[Server 8 Linux Workstation]]. |
| Network | [[Pi‐hole Setup Guide]] (primary DNS and the home's DHCP) | Always on. A second Pi-hole on [[Server 3 Raspberry Pi]] keeps DNS working during a NAS restart. |
| Websites and access | [[PHP‐Apache Setup Guide]], [[MariaDB Setup Guide]], [[Cloudflared Tunnel Setup]], [[Cloudflare DDNS Setup Guide]], [[Guacamole Setup Guide]], [[Homepage]] | Public sites and the way in from outside, protected by [[Cloudflare Access: Zero Trust]]. |
| Upkeep | [[Watchtower Setup Guide]], [[Repo Updater Setup Guide]], [[Portainer Setup Guide]] | Image updates, repo updates and a management UI. |

[Back to Home](Home)
