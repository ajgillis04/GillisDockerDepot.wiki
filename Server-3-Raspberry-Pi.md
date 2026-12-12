# Server 3: Raspberry Pi

A small, always-on backup for the network.

## The Machine

| Part | What it is |
|---|---|
| Model | Raspberry Pi 4 Model B, 4 GB |
| OS | Raspberry Pi OS (Debian 12) |
| Storage | 64 GB card |

## Why It Runs What It Does

| Service | Why here |
|---|---|
| [[Pi‐hole Setup Guide]] (secondary DNS) | Every device gets two DNS servers: the NAS and this Pi. If the NAS restarts, names still resolve. It uses a few watts, so it's always on. |
| [[Nebula-Sync Setup Guide]] | Copies the NAS Pi-hole's block lists and settings here, so both behave the same. |
| [[PXE Network Install]] | Network-boot Windows 11 installs. A tiny always-on box is all it needs, and it holds a copy of the build for PCs to install from. |
| [[Watchtower Setup Guide]], [[Repo Updater Setup Guide]] | Updates, as on every server. |

[Back to Home](Home)
