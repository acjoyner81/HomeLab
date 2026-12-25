# Scope: HomeLab

A staged homelab on existing hardware first: prove the skills and workloads on an
M1 Pro VM, then earn always-on compute, then own the network. Built following
BeboSec's capability ladder, governed by `SPEC.md` (requirements `REQ-*`).

**Build approach:** Journey (full path one phase at a time; each phase's gate in `SPEC.md` §6 must pass before the next starts).
**Workflow:** Alpha (/check verify after /develop; add /test smoke checks per feature where useful). `/architect` is the recommended first stop for a feature with a real decision, but skippable when you already know the build. Any feature can carry its own tag (e.g. `· GA`) to do more or less.

_These are recommendations to keep your build orderly, not requirements. Skip anything that does not fit: if you already know how to build a feature, use `/develop` and skip `/architect`. You decide when a feature is `done`._

## At a glance

| # | Feature | Phase | Status |
|---|---------|-------|--------|
| 1 | Coding standards & context (this file's companion `AGENTS.md`) | Foundation | done |
| 2 | Phase 1 VM: ARM64 Ubuntu on UTM, hardened, Docker ready | Phase 1 | in-progress |
| 3 | Pilot workload: one app (Immich or Jellyfin) with backup shown once | Phase 1 | planned · needs a decision |
| 4 | Guest traffic/Wireshark drill vs baseline capture | Phase 1 | planned |
| 5 | Always-on x86_64 host + Proxmox VE | Phase 2 | planned · needs a decision |
| 6 | OPNsense segmentation (VLANs, DNS filtering) | Phase 3 | planned · needs a decision · GA |
| 7 | Telemetry: Zenarmor and/or Wazuh after routing is stable | Phase 3 | planned · needs a decision |

## Foundation

### 1. Coding standards & context · done
Context files so every later skill (and session) reads the same truth.
**Done when:** root `AGENTS.md` mirrors `SPEC.md` stack/constraints and `CLAUDE.md` points to it.
- [x] Capture conventions: `/audit`
Spec: `SPEC.md` · code in `AGENTS.md`, `CLAUDE.md`

## Phase 1: Day-zero VM on the M1

### 2. Phase 1 VM · in-progress
ARM64 Ubuntu Server guest on UTM, SSH hardened, snapshot taken, Docker + Compose working, inside the 16 GB host envelope.
**Done when:** REQ-P1-01…06 acceptance criteria pass with evidence (guest `uname -m` = aarch64, key-only SSH verified, `docker ps` runs).
- [x] Design it (spec): `/architect` outcome recorded in `SPEC.md` §3 (REQ-P1-01…08)
- [ ] Build it: `/develop phase 1 vm`
   - [ ] Satisfy GATE-P1: free ≥60 GiB or log a thin-disk exception in `SPEC.md` §7 (REQ-P1-03)
   - [ ] Create UTM VM (≤4 vCPU, ≤6 GB RAM), install Ubuntu Server ARM64 (REQ-P1-01, REQ-P1-02)
   - [ ] SSH key-only hardening + snapshot (REQ-P1-04, REQ-P1-05)
   - [ ] Docker Engine + Compose smoke test (REQ-P1-06)
- [ ] Verify it: `/check verify phase 1 vm`
- [ ] Test it: `/test phase 1 vm` (guest smoke checks)
Spec: `SPEC.md` §3 · code in repo docs/config only (VM and captures stay local, `.gitignore`)

### 3. Pilot workload · needs a decision
Exactly one self-hosted app first, small dataset, named volume, reverse proxy documented, backup/restore demonstrated once.
**Done when:** REQ-P1-07 passes (healthy container, volume backup shown once).
- [ ] Decide it (spec): `/architect pilot workload` (Immich vs Jellyfin, exposure, backup method)

### 4. Guest Wireshark drill · planned
Capture guest traffic and compare with `JellyFish-Verified.pcapng` (Jellyfin :8096 baseline, 4,632 pkts).
**Done when:** REQ-P1-08 done: new capture analysed, findings written up, capture itself not committed.
- [ ] Build it: `/develop guest wireshark drill`
- [ ] Verify it: `/check verify guest wireshark drill`

## Phase 2: Always-on compute

### 5. Always-on host + Proxmox · needs a decision
Trigger: services must run without the laptop awake (REQ-P2-01…03).
**Done when:** used x86_64 host runs Proxmox VE with ≥1 VM/LXC and working snapshots; migration criteria written before moving the pilot app.
- [ ] Decide it (spec): `/architect always-on host` (hardware quirks: RAM-slot NIC drops, PCIe lanes)

## Phase 3: Own the network

### 6. OPNsense segmentation · needs a decision · GA
Dedicated dual-NIC box, VLANs (management/trusted/IoT/lab), DNS filtering/sinkholing (REQ-P3-01, REQ-P3-02).
**Done when:** inter-VLAN policy tested and a blocked-domain query is evidenced filtered.
- [ ] Decide it (spec): `/architect opnsense segmentation`

### 7. Telemetry · needs a decision
Zenarmor and/or Wazuh layered only after baseline routing is stable (GATE-P3, REQ-P3-03).
**Done when:** telemetry evidenced arriving in the collector.
- [ ] Decide it (spec): `/architect telemetry`

## Deferred

- **Multi-node Proxmox quorum experiments** (e.g. Pi QDevice): revisit in Phase 2 design
- **Full SIEM stack** (Security Onion/ELK): only if Wazuh-lite proves insufficient
- **Second pilot app**: after REQ-P1-07 passes and the VM envelope is proven

## Legend

**The decision box.** Every feature carries exactly one, the sub-task whose label ends with `(spec)`. Its wording varies (`Design it (spec)` normally, `Decide it (spec)` when a choice is still open), so skills locate it by that `(spec)` suffix.

**Feature lifecycle**: `planned` → `in-progress` → `done`, plus `existing` (pre-workflow) and `dropped` (kept for history).

- **Next step** = the first unticked box (always a command or a tracked milestone).
- **needs a decision** = run `/architect` first; otherwise straight to `/develop` (or `/audit` for standards & tooling).
- **Atomic build tasks live in the spec's `## Build plan`, not here**: the scope carries only the milestone rollup. In this repo the spec is `SPEC.md` (REQ-P1-01…08); new `/architect` output goes in `docs/specs/` and is linked from `SPEC.md` §7/§8.
- **Workflow** (header line) is the project default: **Alpha** = `/check verify` after `/develop`. **GA** adds `/check review` + `/document`.
- **Pointer line** (`spec … · code in …`): the spec link added by `/architect`, the code path by `/develop`.
