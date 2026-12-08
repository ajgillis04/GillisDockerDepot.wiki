# Server 8: Linux Workstation

This page explains what server8 runs and **why those services live here** rather than on the NAS (server1) or the main GPU desktop (server2). The setup guide for each service is linked from the table.

---

## The Machine

| Part | What it is |
|---|---|
| CPU | Intel Core i7-3770K (3rd generation, 2012): 4 cores / 8 threads, **no AVX2** |
| Memory | 32 GB |
| GPU | NVIDIA GTX 1650, **4 GB** (Turing, has NVENC) |
| Storage | RAID 1 (an SSD mirrored with a hard drive) for Docker data |
| OS | Ubuntu 26.04 LTS, NVIDIA driver from Ubuntu's prebuilt kernel modules |

It's an older desktop that is on all day anyway. It's too slow for big AI models, but it has spare CPU cores, a GPU that can encode video, and it isn't the NAS. That makes it useful for three kinds of job:

1. **Taking small jobs off server2**, so server2's bigger GPU (RTX 3060, 12 GB) can stay on the work only it can do.
2. **Adding a second worker** for jobs that scale out, such as transcoding.
3. **Holding a second copy** of something critical, on a different machine from the NAS.

---

## What Runs Here, and Why

| Service | What it does here | Why on server8 |
|---|---|---|
| [[Ollama Setup Guide]] (helper node) | Runs one small model (`qwen2.5:3b`, about 2 GB of VRAM) for Open WebUI's **background tasks**: naming chats, tagging them and writing web-search queries. | Open WebUI on server2 fires these tasks after almost every message. If they ran on server2, its GPU would keep swapping the big chat model out for a tiny one and back. Here they run on a separate card while the chat model stays loaded on server2. |
| [[Speaches Setup Guide]] | Speech-to-text (Whisper) and text-to-speech (Kokoro) for Open WebUI's voice mode, and audio transcription for [[Mealie Setup Guide]] recipe imports from videos. | It runs on the **CPU**: GPU mode crashed on this 4 GB card. This machine has 8 idle threads, so voice works without touching server2 at all. |
| [[Tdarr Node Setup Guide]] | A transcoding worker for the media library stored on server1 (read over the network). | Tdarr spreads work across nodes. The GTX 1650's NVENC encoder adds a second GPU worker next to server2's. |
| Vaultwarden standby ([[Vaultwarden Setup Guide]]) | A second Vaultwarden holding **last night's copy** of the live password vault. Vaults stay encrypted exactly as on the live server. | If the NAS is down, passwords are still reachable. That only works if the standby is on a different machine. |
| [[Repo Updater Setup Guide]] | Monthly check for new commits to this repo, with an email and an Upgrade button. | Every server runs its own. |
| Watchtower | Pulls newer images for the containers. | Every server runs its own. |

---

## How the AI Work Is Split Between server2 and server8

```
Open WebUI (server2)
 ├── chat models        → Ollama on server2   (RTX 3060, 12 GB)
 ├── background tasks   → Ollama on server8   (GTX 1650, small model)
 └── voice in / out     → Speaches on server8 (CPU)
```

* **Use different model names on the two Ollama nodes.** Open WebUI load-balances models that have the same name across all its Ollama connections, which would send some chats to the slow card.
* In Open WebUI, the background-task model is set under **Admin Settings → Interface → Task Model** (Local model). Voice is set under **Admin Settings → Audio**.

---

## Sharing One 4 GB GPU

Ollama, the Tdarr node and Speaches all share this machine, so the settings are deliberately small:

* **Ollama:** one model loaded (`OLLAMA_MAX_LOADED_MODELS=1`), one request at a time (`OLLAMA_NUM_PARALLEL=1`), an 8K context and a quantised KV cache (`q8_0`). The model stays loaded for 24 hours, so tasks don't wait for a reload.
* **Tdarr node:** uses NVENC, which is a separate part of the chip from the one Ollama uses, so they rarely compete. Keep the node's GPU worker count low.
* **Speaches:** CPU only, so it doesn't use the GPU at all.

---

## Things to Know About This Hardware

* **Kernel and NVIDIA driver must be updated together.** The driver comes as prebuilt modules for each kernel. If a new kernel is installed without its matching NVIDIA module, the machine boots to a black screen. Leave kernel and NVIDIA packages out of automatic updates and upgrade them together by hand, naming the NVIDIA packages so apt can't hold them back:
  ```bash
  sudo apt update && sudo apt full-upgrade nvidia-driver-595-open linux-modules-nvidia-595-open-generic-hwe-26.04
  ```
* **Ollama's MLX library crashes on this CPU and GPU.** Ollama 0.40 crashes at start-up on a GTX 1650 with a 3rd-generation Intel CPU while its optional MLX engine is visible. The compose file hides that folder, and models run on the normal CUDA engine. See `compose/server8/ollama.yaml`.
* **No AVX2.** CPU-only AI tools that need AVX2 won't run here, or run very slowly. Measure before moving CPU work to this machine.
* **Old firmware.** The 2012 motherboard froze during the Secure Boot certificate update (Microsoft UEFI CA 2011 → 2023) offered by the Linux firmware updater, so that update is switched off here.

---

[Back to Home](Home)
