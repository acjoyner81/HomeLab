# HomeLab — Specification

> **This file is the source of truth.** `README.md` is a status summary and
> must never contradict this spec. When they disagree, this spec wins — and
> the fix is a commit here first, then in the README.
>
> Spec-driven rules:
> 1. Every numbered requirement (`REQ-*`) has testable acceptance criteria.
> 2. No implementation step starts until its gate (§6) is satisfied or an
>    exception is recorded in §7 (decision log).
> 3. Every commit message cites the requirement IDs it advances
>    (e.g. `phase1: utm vm sizing (REQ-P1-03)`).
> 4. Status is changed only with evidence (command output, capture stats,
>    config file), never on intent.
>
> Source material: BeboSec, *Why I Tell Everyone to Build a Homelab*
> (https://www.youtube.com/watch?v=Of6RrAalwlU) — staged ladder: start with
> what you have → always-on node → own the network.

## 1. Goal

Build a homelab as a staged capability ladder — validating skills and
workloads on existing hardware before buying always-on compute or taking
ownership of the network edge.

Non-goals: a production-grade rack, an always-on router/firewall on the
daily laptop, or a Proxmox clone on Apple Silicon (see C-1).

## 2. Constraints (verified 2026-12-24)

| ID | Constraint | Evidence |
| --- | --- | --- |
| C-1 | Proxmox VE is x86_64-oriented and does not run natively on Apple Silicon; Phase 1 uses UTM with an ARM64 guest as a learning/control plane | Host is `arm64` |
| C-2 | Host = MacBook Pro, Apple M1 Pro, 16 GB RAM, macOS 27.0.1 (26A434); VM must leave headroom for macOS + host tools | `sysctl hw.memsize` = 17179869184 |
| C-3 | Disk: ~18 GiB free of 460 GiB (96% used) at spec inception — **blocks** the Phase 1 VM disk (GATE-P1) | `df -h .` |
| C-4 | UTM 5.0.9 is the Phase 1 hypervisor (`utmctl` bundled in `/Applications/UTM.app`); Docker and Wireshark/`tshark` 5.0.1 are available on host | `ls /Applications`, `which` |
| C-5 | Secrets, VM images, and packet captures are never committed (`.gitignore`); captures may contain tokens/device IDs | `.gitignore`, `capinfos` on `JellyFish-Verified.pcapng` |

## 3. Phase 1 — Day-Zero Linux VM on the M1 (current)

| ID | Requirement | Acceptance criteria (testable) |
| --- | --- | --- |
| REQ-P1-01 | Guest is ARM64 Ubuntu Server (headless) on UTM | `uname -m` in guest = `aarch64`; SSH-only access works from host |
| REQ-P1-02 | Resource envelope fits a 16 GB host | VM ≤ 4 vCPU, ≤ 6 GB RAM, disk per GATE-P1; host remains responsive (no sustained swap pressure while VM runs) |
| REQ-P1-03 | VM disk exists before install proceeds | GATE-P1 satisfied (see §6) |
| REQ-P1-04 | SSH hardening before any service exposure | Key-only auth (`PasswordAuthentication no`), non-default hardening recorded, verified by a fresh-key login |
| REQ-P1-05 | Baseline update + snapshot discipline | `apt` updates applied; a UTM snapshot/checkpoint taken and restorable (Phase 4 rule, applied from day one) |
| REQ-P1-06 | Docker Engine + Compose in guest | `docker ps` runs; `docker compose version` succeeds |
| REQ-P1-07 | Exactly one pilot workload first (Immich *or* Jellyfin), small dataset | Container healthy via Compose; data on a named volume; reverse-proxy or port exposure documented; backup/restore of the volume demonstrated once |
| REQ-P1-08 | Wireshark drill against the guest | New capture of guest traffic produced and compared against baseline `JellyFish-Verified.pcapng` (4,632 pkts, Jellyfin TCP/8096, `bridge100` 192.168.64.1→.3); findings noted in repo docs, capture itself **not** committed |

Status at inception: ISO present (SHA-256 `45fec674…b4de`), baseline capture
analysed (REQ-P1-08 partially evidenced on host side). REQ-P1-01…07 pending GATE-P1.

## 4. Phase 2 — Always-on compute & storage

Trigger: services/backups/media must run without the laptop awake.

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| REQ-P2-01 | Used/thrift x86_64 host (e.g. Dell OptiPlex-class) preferred over new retail | Purchase recorded with price/platform quirks checked (RAM-slot NIC-drop issues, PCIe lane limits flagged in video) |
| REQ-P2-02 | Proxmox VE on x86_64 host | VE installed; ≥1 VM/LXC running; snapshots working |
| REQ-P2-03 | Workload migration criteria defined before moving REQ-P1-07 app | Written keep/move decision per service; no dual-running without a rollback note |

## 5. Phase 3 — Network segmentation & telemetry; Phase 4 — operations

Phase 3 requirements (trigger: multiple nodes/IoT needing east-west containment):

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| REQ-P3-01 | OPNsense on dedicated dual-NIC hardware — never inline on the daily laptop | Trusted/IoT/lab/management VLANs pass traffic; inter-VLAN policy test documented |
| REQ-P3-02 | DNS filtering/sinkholing active | Test query to a blocked domain is sinkholed/filtered, evidenced |
| REQ-P3-03 | Zenarmor and/or Wazuh layered only after baseline routing stable | REQ-P3-01/02 pass first; telemetry arriving in collector evidenced |

Phase 4 requirements (apply from Phase 1, mandatory always):

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| REQ-P4-01 | Document as you build | Every phase change lands as spec/README/diagram commit in the same change set |
| REQ-P4-02 | Snapshot before kernel/firewall/agent changes | Snapshot ID recorded before the change; rollback demonstrated or explicitly waived in §7 |
| REQ-P4-03 | Secrets handled outside git | No secret material in `git ls-files` output; `.gitignore` covers keys/`*.env` |

## 6. Gates

| Gate | Condition | Blocks |
| --- | --- | --- |
| GATE-P1 | ≥ 60 GiB free on host disk, **or** an approved smaller/thin disk recorded in §7 | REQ-P1-01…07 (VM creation) |
| GATE-P2 | Phase 2 trigger met (24/7 need) and hardware sourced per REQ-P2-01 | Proxmox work |
| GATE-P3 | REQ-P3-01 routing baseline stable | Zenarmor/Wazuh (REQ-P3-03) |

## 7. Decision log

| Date | Decision | Rationale / evidence |
| --- | --- | --- |
| 2026-12-24 | UTM over VMware Fusion for Phase 1 | Already installed (5.0.9); free/open-source; Fusion not installed |
| 2026-12-24 | Baseline traffic evidence = host `tshark` capture of Jellyfin (:8096) | `JellyFish-Verified.pcapng`: 4,632 pkts / 371 s on `bridge100` |

## 8. Traceability

| Work item (commit/task) | Requirement(s) |
| --- | --- |
| Repo init + README + `.gitignore` (`1e35f23`) | REQ-P4-01, REQ-P4-03 |
| This spec | REQ-P4-01 |
| Free disk / GATE-P1 evidence | GATE-P1 → REQ-P1-03 |
| UTM VM creation | REQ-P1-01, REQ-P1-02 |
| SSH hardening + snapshot | REQ-P1-04, REQ-P1-05, REQ-P4-02 |
| Docker + pilot app | REQ-P1-06, REQ-P1-07 |
| Guest capture drill | REQ-P1-08 |

## 9. Change process

1. Edit this spec (new/changed `REQ-*`, gate, or §7 entry) in its own commit.
2. Implement; cite requirement IDs in the commit message.
3. Attach evidence; then update status here and in `README.md` together.
4. Never weaken an acceptance criterion silently — record why in §7.
