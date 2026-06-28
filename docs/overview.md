# Rocinante Lab — Architecture Overview

**Snapshot:** June 2026  
**Status:** Stable — post-gaming-rearchitecture / optimization phase

---

## Purpose

Single Proxmox host running always-on home services (media, automation, cameras, ingress) alongside an occasional-use **Windows gaming theater** with dedicated GPU passthrough. Local LLM is **planned** on the gaming VM; a separate Ollama-on-LXC path was retired after GPU/host stability issues.

---

## Hardware

| Component | Detail |
|-----------|--------|
| Chassis | Fractal Design North (ATX) |
| Motherboard | ASUS Z890 AYW Gaming WIFI W |
| CPU | Intel Core Ultra 7 265K (20 threads) |
| RAM | 32 GiB (64 GiB upgrade on backlog) |
| **iGPU** | Intel Arrow Lake → `i915` — host console, Plex QuickSync, future Frigate |
| **dGPU** | NVIDIA RTX 5060 Ti 16 GB → `vfio-pci` at boot — **VM passthrough only** |
| **USB PCIe** | VIA VL805 → `vfio-pci` — passthrough to gaming VM (controllers, BT dongle) |

### Storage

| Tier | Role |
|------|------|
| NVMe (1 TB) | Proxmox OS, local VM/CT roots, ISOs |
| NVMe ZFS pool (~2 TB) | Fast datasets; gaming VM disk |
| ZFS mirror (~20 TB) | Bulk pool — photos, media libraries, backups bind-mounted to media LXC |

**Safety:** Export the bulk ZFS pool before swapping HDDs or major hardware work.

---

## Network (logical)

- LAN segment on a single bridge (`vmbr0`), private RFC1918 range (e.g. `192.168.x.0/22`)
- **Ingress:** Cloudflare Tunnel + Tailscale on the networking LXC (no inbound port forwards required)
- **Admin:** SSH to host, HAOS SSH add-on, and Windows VM SSH — avoid routine use of Proxmox web console

Hostnames and roles (no fixed IPs in this doc):

| Hostname / role | ID | Type | Purpose |
|-----------------|-----|------|---------|
| `roci` (Proxmox) | host | — | Hypervisor, PVE 9.1, kernel 6.17 |
| `docker-media` | CT100 | LXC | Plex, Immich, *arr, download clients, Portainer |
| `networking` | CT109 | LXC | Cloudflare Tunnel, Tailscale, Uptime Kuma, Homepage |
| `haos` | VM101 | VM | Home Assistant OS — automations, voice, Reolink, Matter/Zigbee |
| `win11-gaming` | VM200 | VM | Windows 11 gaming theater — GPU + USB passthrough |

**Retired (destroyed):** CT103 OpenWebUI, CT104 Ollama, CT110 work-lab, CT120 evergreen-hub, CT121 Linux gaming/Steam, VM102 legacy Windows gamer.

---

## GPU architecture (critical design choice)

```
Host boot
   │
   ├─ iGPU (i915) ──► Proxmox console
   │                  CT100 Plex transcode (QuickSync)
   │                  Frigate / OpenVINO (planned)
   │
   └─ dGPU (vfio-pci) + USB controller (vfio-pci)
                        │
                        └─► VM200 Windows only
                              ├─ HDMI → TV
                              ├─ USB → Xbox controller dongle
                              └─ Local LLM (planned)
```

- Host **does not load** NVIDIA drivers for the gaming GPU
- `vfio-pci` binds GPU + audio function + USB controller at boot
- Eliminates historical full-host panics from host and passthrough fighting over one GPU

---

## Software stacks

### CT100 — Media (Docker)

- Plex, Immich (+ Postgres/Redis/ML), Sonarr, Radarr, Prowlarr, SABnzbd, qBittorrent, Flaresolverr, Portainer
- Bind mount: bulk ZFS pool → `/data` inside container
- iGPU render node mapped for hardware transcode

### CT109 — Networking

- Cloudflare Tunnel (external access to selected services)
- Tailscale
- Uptime Kuma, Homepage dashboard
- Portainer (networking stack)

### VM101 — Home Assistant

- Zigbee / Matter hub, Reolink integration, voice pipeline
- Whisper + Piper + openWakeWord addons
- Assist pipeline uses **native HA conversation** (local Ollama integration retired)
- Apple Music via Music Assistant; room-targeted media scripts
- Reolink Home Hub + doorbell + garage camera on LAN; WAN lockdown for cameras **planned**

### VM200 — Windows Gaming

- Windows 11, NVIDIA driver, Steam Big Picture
- GlosSI, AntiMicroX (controller mapping), OpenSSH
- Console auto-login for controller-only TV use (blank local password + Winlogon autologon)
- **Planned:** Revit, Sunshine for remote viewing, local LLM (LM Studio / koboldcpp / similar)

### Host services

- OpenRGB SDK server for motherboard Aura RGB (clients: Windows VM, HA) — does not use passthrough GPU

---

## Data flows

| From | To | What |
|------|-----|------|
| ZFS bulk pool | CT100 | Media files, photo libraries |
| CT100 Plex/Immich | LAN clients | Streaming, photos |
| Reolink hub/cams | VM101 HA | Events, clips, automations |
| VM101 | LAN devices | TTS, notifications, Sonos, locks, climate |
| VM200 GPU | TV | Gaming display (HDMI) |
| CT109 tunnel | Internet | Selected HTTPS services |

---

## Operational guidelines

1. **Assume host shell** unless a guest is specified.
2. **LXC:** `pct exec <id> -- <cmd>` — not interactive `pct enter` from automation.
3. **Gaming:** Play on TV via VM200 console/HDMI; RDP/Windows App is a separate session (admin only).
4. **GPU reboot rule (updated):** Old “OpenRGB locks GPU” issue obsolete with vfio boot-bind; verify `vfio-pci reset done` in kernel log if VM200 fails to start.
5. **Health checks:** HTTP 200 from HA, Plex identity endpoint, Immich ping — from any LAN client.

---

## Backlog (friend-relevant)

| Item | Status |
|------|--------|
| Reolink camera WAN lockdown (dedicated VLAN/SSID) | Planned — user config in router app |
| VM200 stop/start GPU reset validation | Optional |
| Revit on gaming VM | Planned |
| Local LLM on gaming VM | Planned |
| Frigate on host iGPU | Optional / deferred |
| Split CT100/109 into one-LXC-per-app | Deferred optimization |
| RAM upgrade to 64 GiB | Recommended before Frigate + heavy concurrent load |

---

## Lessons learned (worth copying)

1. **Do not share one consumer GPU** between host AI services and passthrough — bind to `vfio-pci` at boot and dedicate it to one VM.
2. **Keep always-on services off the gaming VM** — Proxmox + LXCs stay up while gaming.
3. **iGPU handles cheap always-on video work** — transcode now, camera AI later.
4. **Console auto-login** matters for HDMI-only / controller-only theater use; plan offline SAM/registry recovery before you need it.
5. **QEMU guest agent is unreliable** at login and under load — SSH is the admin path.
