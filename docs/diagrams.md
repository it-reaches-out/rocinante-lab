# Rocinante Lab — Logical Diagrams

ASCII boxes-and-lines overview. No host-specific IP addresses.

---

## System context

```
                         ┌─────────────────────────────────────┐
                         │           INTERNET / CLOUD          │
                         └─────────────────┬───────────────────┘
                                           │
                              HTTPS (Cloudflare Tunnel)
                                           │
                         ┌─────────────────▼───────────────────┐
                         │  CT109  networking                  │
                         │  • Cloudflare Tunnel                │
                         │  • Tailscale                        │
                         │  • Uptime Kuma                      │
                         │  • Homepage                         │
                         └─────────────────┬───────────────────┘
                                           │
    ═══════════════════════════════════════╪═══════════════════════════════════════
                              LAN (private subnet, vmbr0)
    ═══════════════════════════════════════╪═══════════════════════════════════════
           │              │              │              │
  ┌────────▼────────┐ ┌───▼───────────┐ ┌▼─────────────┐ ┌▼──────────────────────┐
  │ CT100           │ │ VM101 HAOS    │ │ VM200        │ │ Reolink Home Hub      │
  │ docker-media    │ │               │ │ win11-gaming │ │ + cameras (LAN)       │
  │                 │ │               │ │              │ │                       │
  │ • Plex          │◄┼─ MQTT/REST ──►│◄┼─ Integrations│◄┼── events / clips      │
  │ • Immich        │ │ • Zigbee/Matter│ │              │ │                       │
  │ • *arr stack    │ │ • Automations │ │ • Steam      │ └───────────────────────┘
  │ • Downloads     │ │ • Voice Assist│ │ • GlosSI     │
  └────────┬────────┘ └───────┬───────┘ │ • OpenSSH    │
           │                  │         │              │
           │                  │         │  ┌───────────┐ │ HDMI
           │                  │         └──┤ RTX GPU   ├─┼──────────►  TV
           │                  │            │ (passth.) │ │
           │                  │            └─────▲─────┘ │
           │                  │                  │       │
           │                  │            ┌─────┴─────┐ │
           │                  │            │ USB PCIe  │◄┼── game controllers
           │                  │            └───────────┘ │
           │                  │         Local LLM       │
           │                  │         (planned)       │
           │                  ▼                         │
           │         ┌─────────────────┐                │
           └────────►│ Voice PE, Nest, │◄───────────────┘
                     │ Sonos, Ecobee,  │   LAN IoT clients
                     │ locks, plugs…   │
                     └─────────────────┘
```

---

## Proxmox host boundary

```
┌────────────────────────────────────────────────────────────────────────────┐
│  PROXMOX HOST  "roci"  —  PVE 9.x / Linux 6.17                           │
│                                                                            │
│   CPU: Intel Core Ultra 7 265K          RAM: 32 GiB (64 planned)          │
│                                                                            │
│   ┌─────────────────────────────┐    ┌──────────────────────────────────┐  │
│   │  iGPU  (Intel / i915)       │    │  dGPU  RTX 5060 Ti  (vfio-pci)   │  │
│   │  • Host console             │    │  NOT used by host kernel         │  │
│   │  • Plex QuickSync → CT100   │    │  → VM200 passthrough only        │  │
│   │  • Frigate (planned)        │    │  + USB controller → VM200        │  │
│   └─────────────────────────────┘    └──────────────────────────────────┘  │
│                                                                            │
│   GUESTS ON HOST                                                           │
│   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐                         │
│   │ CT100   │ │ CT109   │ │ VM101   │ │ VM200   │                         │
│   │ media   │ │ network │ │ HAOS    │ │ gaming  │                         │
│   └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘                         │
│        └───────────┴───────────┴───────────┘                               │
│                         vmbr0 (LAN bridge)                                 │
│                                                                            │
│   STORAGE                                                                  │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────────┐   │
│   │ fast NVMe    │  │ ZFS bulk     │  │ boot pool / local-lvm        │   │
│   │ pool         │  │ mirror HDDs  │  │ CT + VM root disks           │   │
│   │ (VM200 disk) │  │ → CT100/data │  │                              │   │
│   └──────────────┘  └──────────────┘  └──────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Data & control flows

### Media

```
┌──────────────┐     media files      ┌──────────────┐     transcode (iGPU)     ┌─────────┐
│ ZFS bulk     │ ──────────────────► │ CT100        │ ───────────────────────► │ LAN     │
│ pool         │     photos           │ Plex/Immich  │                          │ clients │
└──────────────┘                      └──────────────┘                          └─────────┘
```

### Home automation & cameras

```
┌──────────────┐     LAN events       ┌──────────────┐     actions / TTS        ┌─────────┐
│ Reolink      │ ──────────────────► │ VM101 HAOS   │ ───────────────────────► │ Phones  │
│ hub + cams   │                      │              │                          │ speakers│
└──────────────┘                      └──────┬───────┘                          │ displays│
                                             │                                  └─────────┘
                                             └──► Sonos, Ecobee, locks, Apple Music, etc.
```

### Gaming & planned LLM

```
┌──────────────┐     vfio passthrough   ┌──────────────┐     HDMI + USB           ┌─────────┐
│ Host (no     │ ──────────────────► │ VM200 Win11  │ ───────────────────────► │ TV +    │
│ NVIDIA drv)  │                      │              │                          │ pads    │
└──────────────┘                      └──────┬───────┘                          └─────────┘
                                             │
                                             └──► Local LLM (planned) — same GPU, same VM
```

---

## Layer summary

| Layer | Role | Components |
|-------|------|------------|
| Hypervisor | Runs everything | Proxmox on `roci` |
| Always-on compute | Services stay up during gaming | CT100, CT109, VM101 |
| Dedicated GPU tier | Games + future LLM | VM200 |
| Host iGPU tier | Transcode + future camera AI | i915 → CT100 now; Frigate planned |
| Bulk storage | Shared media/photos | ZFS → CT100 bind mount |
| Ingress | Remote access without port forwards | Cloudflare on CT109 |
| Cameras | LAN-only hub; HA for alerts | Reolink; WAN lockdown planned |

---

## Suggested build order (for a copycat lab)

```
1. Proxmox + ZFS bulk pool + LAN bridge
2. CT100 media stack (Plex/Immich/*arr) on bind-mounted /data
3. VM101 HAOS + Zigbee/Matter
4. vfio-pci boot-bind GPU + USB → VM200 Windows gaming
5. CT109 ingress (Cloudflare, monitoring)
6. Reolink hub + cameras → HA integration
7. (planned) Camera VLAN lockdown
8. (planned) Local LLM inside VM200
9. (optional) Frigate on iGPU
```
