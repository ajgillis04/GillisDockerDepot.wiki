# Server 2: AI Desktop

The main GPU machine. It runs the work that needs a big graphics card. Nothing on it is essential: if it's off, the house keeps working.

## The Machine

| Part | What it is |
|---|---|
| OS | Windows 11 Pro, with Docker running in WSL 2 |
| CPU | Intel Core i7-11700K (8 cores / 16 threads) |
| Motherboard | ASUS ROG Maximus XIII Hero (Z590) |
| Memory | 32 GB |
| GPU | NVIDIA RTX 3060, 12 GB |
| Storage | 1 TB NVMe SSD (Windows and Docker) + 8 TB hard drive |

## Why It Runs What It Does

| Service | What it does | Why here |
|---|---|---|
| [[Ollama Setup Guide]], llama.cpp | Run the large chat models | 12 GB of VRAM is enough for mid-size models. The other machines' GPUs are too small. |
| [[OpenWebUI Setup Guide (WSL2 Docker)|OpenWebUI-Setup-Guide-(WSL2---Docker)]] | The chat interface | Sits next to its models. It sends small background tasks and voice to [[Server 8 Linux Workstation]] so this GPU keeps the chat model loaded. |
| [[SearXNG Setup Guide]] | Private web search for Open WebUI | Used only by Open WebUI. |
| [[ComfyUI Setup Guide]] | Image generation and editing | Needs the big GPU. |
| [[Jupyter Sandbox Setup Guide]] | A sandbox for running code from chats | Kept apart from everything else. |
| [[LLM Backup Setup Guide]] | Nightly copy of Open WebUI's chats, settings and uploads to another drive | Open WebUI's data sits inside WSL's virtual disk, which normal Windows backups don't see. |
| [[Kometa Setup Guide]] | Builds Plex collections and posters | Runs on a schedule and talks to Plex on server1 over the network, so it doesn't add load to the NAS. |
| [[Tdarr Node Setup Guide]] | GPU transcoding worker | The RTX 3060's encoder is the fastest in the house. |
| [[WireGuard Setup Guide]] (Windows service) | The private VPN for phones, laptops and remote sites | Always-on machine with a public port forward. |

[Back to Home](Home)
