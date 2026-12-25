# HomeLab

## Stack

- **Host**: MacBook Pro, Apple M1 Pro, 16 GB RAM, macOS 27.0.1 (arm64)
- **Hypervisor (Phase 1)**: UTM 5.0.9; guest ARM64 Ubuntu Server 26.10 (headless)
- **Guest tooling**: Docker Engine + Compose, systemd, OpenSSH
- **Analysis**: Wireshark / tshark 5.0.1 on host
- **Later phases**: x86_64 used desktop + Proxmox VE (Phase 2), dedicated dual-NIC OPNsense box (Phase 3)
- Mirrors `SPEC.md` §2 (constraints C-1…C-5); Proxmox does not run natively on Apple Silicon

## Build approach

**Journey** — build the full path one phase at a time: VM first, pilot workload second, always-on compute third, owned network last. No phase starts before its gate in `SPEC.md` §6 passes.

## Commands

```bash
# Host checks and evidence
df -h .                                # GATE-P1: need >= 60 GiB free (or a logged exception)
shasum -a 256 ubuntu-26.10-live-server-arm64.iso
capinfos JellyFish-Verified.pcapng     # baseline capture stats (never commit the capture)
tshark -r JellyFish-Verified.pcapng    # read baseline traffic

# Guest smoke checks (once VM exists, see SPEC.md REQ-P1-01..08)
ssh <user>@<guest-ip> 'uname -m; docker ps'
```

## Specs

`SPEC.md` at repo root is the architecture spec (source of truth, requirements
`REQ-*`, gates, decision log). JSM `/architect` output belongs in `docs/specs/`
for new decisions; link them from `SPEC.md` §7/§8 instead of forking the truth.
Scope (what and in what order) lives in `docs/scope/scope.md`.

## Rules

- Spec first: edit `SPEC.md` (or a `docs/specs/` entry) before implementing; cite `REQ-*` IDs in commit messages (`phase1: utm vm sizing (REQ-P1-02)`)
- Evidence before status: a requirement flips only with command output, capture stats, or config in hand — never on intent
- Never commit ISOs, VM images, packet captures, or secrets (`.gitignore` enforces; captures leak tokens/device IDs)
- Snapshot the VM before kernel, firewall, or agent changes; record the snapshot and rollback in the commit/docs (REQ-P4-02)
- Keep the guest inside its envelope: ≤4 vCPU, ≤6 GB RAM on this 16 GB host (REQ-P1-02)
- One pilot workload at a time in Phase 1 (Immich *or* Jellyfin), small dataset, named volume, backup shown once (REQ-P1-07)
- Update `SPEC.md`, `README.md`, and `docs/scope/scope.md` status together in the same change set (REQ-P4-01)

## Git

- integration: on
- branch prefix: `feat/`
- commit: per-milestone (push and PRs always confirm first)

## Agent skills

- [audit](~/.agents/skills/audit/): `jsmastery-pro/skills`, writes and maintains these AGENTS.md context files
- [scope](~/.agents/skills/scope/): `jsmastery-pro/skills`, living coarse plan in `docs/scope/`
- [architect](~/.agents/skills/architect/): `jsmastery-pro/skills`, load-bearing decisions as build specs
- [develop](~/.agents/skills/develop/): `jsmastery-pro/skills`, builds from an approved spec, gates back to architect if a decision is owed
- [check](~/.agents/skills/check/): `jsmastery-pro/skills`, verify against spec and review before merge
- [test](~/.agents/skills/test/): `jsmastery-pro/skills`, test suite for what changed (here: guest smoke checks)
- [document](~/.agents/skills/document/): `jsmastery-pro/skills`, PR text and changelogs from the real diff
- [sync](~/.agents/skills/sync/): `jsmastery-pro/skills`, keeps AGENTS.md, scope, and spec statuses current
- [debug](~/.agents/skills/debug/): `jsmastery-pro/skills`, root-cause loop when something breaks

## Context files

_Drafted by /audit (JSM Mastery) from SPEC.md and the repo, worth a quick human pass. Edit freely: once a line stops matching this draft, later runs treat it as curated and will flag rather than overwrite it._
