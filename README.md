# HomeLab

> **Spec-driven:** [`SPEC.md`](SPEC.md) is the source of truth — numbered
> requirements (`REQ-*`), acceptance criteria, gates, and a decision log.
> This README is the status summary; if the two disagree, `SPEC.md` wins.

A staged homelab built following BeboSec's
[*Why I Tell Everyone to Build a Homelab*](https://www.youtube.com/watch?v=Of6RrAalwlU):
start with what you already have, move to an always-on node, and own the
network only once workloads justify it — rather than opening with a
rack-buying spree.

> **Hard constraint:** Proxmox VE is x86_64-oriented and will not run natively
> on Apple Silicon. On this machine the Linux VM is a *learning / control
> plane*, not a Proxmox clone. Proxmox arrives in Phase 2, on x86_64 hardware.

## Current host

| Item | Value (verified 2026-12-24) |
| --- | --- |
| Machine | MacBook Pro, Apple M1 Pro, 16 GB RAM |
| macOS | 27.0.1 (26A434) |
| Hypervisor | UTM 5.0.9 (`/Applications/UTM.app`, `utmctl` bundled inside) |
| Also available | Docker, Wireshark / `tshark` 5.0.1 |
| Guest ISO | `ubuntu-26.10-live-server-arm64.iso` (2.9 GB, see below) |
| Disk free | **⚠️ only ~18 GiB of 460 GiB (96% used) — see blocker below** |

### Local artifacts (not committed — see `.gitignore`)

| File | Notes |
| --- | --- |
| `ubuntu-26.10-live-server-arm64.iso` | Ubuntu Server 26.10 arm64, bootable. SHA-256: `45fec674fbce001b46447747a6d36964de3d2da2a5fbe2ece111b72dd769b4de` |
| `JellyFish-Verified.pcapng` | 4,632 packets, 371 s, captured 2026-12-24 on `bridge100` (192.168.64.1 → 192.168.64.3). Jellyfin traffic on TCP/8096 (`/System/Info`, `/UserViews`, `/Branding/Configuration`, …). SHA-256: `e39639a39889eb338519008265f8efec832752cc054e68e0ce5436f64dc6d8df`. May contain device IDs/tokens — never commit. |

## Phased plan

(Requirements and acceptance criteria: [`SPEC.md`](SPEC.md) — phases below are the summary.)

### Phase 1 — Day-Zero Linux VM on the M1 ✅ in progress

Goal: validation, Linux CLI, packet capture, lightweight containers.

- [x] Reassess existing hardware (M1 Pro / 16 GB) — no purchases yet
- [x] Download ARM64 Ubuntu Server ISO (above)
- [x] Capture/verify a real workload's traffic (`JellyFish-Verified.pcapng`, Jellyfin :8096)
- [ ] **Blocker: free disk space.** Only ~18 GiB free. A 32–64 GB virtual
      disk does not fit yet. Free space, offload media/archives, or start
      with a thin/12–16 GB disk and grow later.
- [ ] Create UTM VM: ARM64 Ubuntu Server, headless/SSH
  - CPU: 2–4 vCPUs · RAM: 4–6 GB (leave headroom for macOS/host tools) · Disk: 32–64 GB target
  - Bridged or host-only networking matching the capture above (`bridge100`, 192.168.64.0/24)
- [ ] First hardening pass: SSH key-only login, `fail2ban`/ufw, unattended updates, snapshot
- [ ] Docker Engine + Compose inside the guest; deploy **one** app first
      (Immich *or* Jellyfin), small dataset, with a reverse proxy + volume backups
- [ ] Wireshark drills against the guest (reproduce / compare with `JellyFish-Verified.pcapng`)

### Phase 2 — Always-on compute & storage

Trigger: background services/backups/media must run without the laptop awake.

- Buy used office desktops (e.g. Dell OptiPlex) / e-recyclers — thrift-first, per the video.
- Watch platform quirks: maxing RAM slots causing NIC drops on older towers, PCIe lane limits.
- Install Proxmox VE on x86_64 (VMs/LXCs); optional multi-node quorum experiments
  (e.g. Raspberry Pi QDevice tiebreaker).

### Phase 3 — Network segmentation & security telemetry

Trigger: multiple nodes/IoT devices needing real east-west containment.

- OPNsense on a dedicated dual-NIC box (never inline on the daily laptop).
- VLANs: management / trusted / IoT / lab. DNS filtering & sinkholing.
- Layer Zenarmor and/or Wazuh (SIEM) only after baseline routing is stable.

### Phase 4 — Operational discipline (from day one)

- Document as you build: network diagrams, IP/VLAN tables, secrets handling, rollback notes.
- Snapshot/checkpoint before every kernel, firewall, or agent upgrade.
- This repo is that paper trail: commits = runbook history.

## Tool mapping (video → enterprise analog → here)

| Layer | Video | Enterprise analog | On this M1 |
| --- | --- | --- | --- |
| Virtualization | Proxmox VE | VMware / Nutanix | UTM (Phase 1) → Proxmox on x86 (Phase 2) |
| Firewall / edge | OPNsense + Zenarmor | FortiGate / Palo Alto | Deferred to dedicated hardware (Phase 3) |
| Packet inspection | Wireshark | Network taps / SPAN | Host + guest; see `JellyFish-Verified.pcapng` |
| SIEM / telemetry | Wazuh, Security Onion, ELK | Enterprise SIEM | One lightweight collector at a time; defer until headroom proven |
| Self-hosted apps | Nextcloud, Immich, Jellyfin/Plex | Internal apps / object storage | Pilot 1–2 containers, small datasets |

## Starter stack (minimal footprint)

1. ARM64 Ubuntu Server VM via UTM
2. Wireshark for protocol/traffic analysis
3. One self-hosted workload (Immich *or* Jellyfin — Jellyfin traffic already captured)
4. Wazuh — deferred until RAM/storage headroom is verified

## Repository conventions

- **Never commit:** ISOs, VM disk images (`.qcow2`/`.utm`), packet captures,
  secrets/keys. Enforced by `.gitignore`; double-check before every `git add`.
- Packet captures routinely leak tokens, device IDs, and internal hostnames —
  treat `*.pcapng` as sensitive even when it looks boring.
- Prefer small, descriptive commits per lab change, citing requirement IDs
  (e.g. `phase1: utm vm sizing (REQ-P1-02)`). They double as the change log /
  rollback notes required by Phase 4 / `REQ-P4-01`.
- Spec changes land before implementation changes (see `SPEC.md` §9).

## Next action

Free disk space (target ≥ 60 GiB free), then create the UTM VM per Phase 1
and run the SSH-hardening + Docker smoke test.
