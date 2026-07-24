# Rocinante Home Lab

High-level architecture for a Proxmox-based home server: media stack, Home Assistant, Reolink cameras, and a dedicated Windows gaming VM with GPU passthrough.

**Audience:** Reference for rebuilding a similar setup. No host-specific IP addresses or credentials in this repo.

**Last updated:** June 2026

## What's in here

| Doc | Contents |
|-----|----------|
| [docs/overview.md](docs/overview.md) | Hardware, guests, storage, software stack, design rationale, backlog |
| [docs/diagrams.md](docs/diagrams.md) | ASCII logic diagrams (Visio-style boxes and lines) |

## One-line summary

Proxmox on the **Intel iGPU** runs always-on media (LXC), ingress/monitoring (LXC), and Home Assistant (VM). The **RTX GPU** is boot-bound to a **Windows gaming VM** (HDMI + USB passthrough). Bulk media lives on **ZFS** bind-mounted into the media container. Local LLM on the gaming VM is **planned**, not deployed.

## Related

Operational runbooks, scripts, config snapshots, and host-specific notes live in a separate private repo — not here. This repo is documentation only; it is not the source of truth for the running system.
