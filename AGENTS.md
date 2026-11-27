# AGENTS.md — `sbm-agent`

## Canonical Organization Policy (Read First)

Before designing or implementing changes, read the canonical organization-wide engineering rules in [`smart-boot-menu/.github/AGENTS.md`](https://github.com/smart-boot-menu/.github/blob/main/AGENTS.md) (local workspace: `../.github/AGENTS.md`), the operational checklists in [`.github/agent-reference.md`](https://github.com/smart-boot-menu/.github/blob/main/agent-reference.md) (`../.github/agent-reference.md`), and the **Open-Source Reuse & Engineering Principles** in [`ADR-010`](https://github.com/smart-boot-menu/docs/blob/main/architecture-decisions/ADR-010-open-source-reuse-and-engineering-principles.md) (`../docs/architecture-decisions/ADR-010-open-source-reuse-and-engineering-principles.md`).

> **Standalone / Single-Repo Agents:** If you were launched inside this repository alone and `../.github/AGENTS.md` is not present locally, fetch and follow the GitHub URLs above before proceeding. Do not recreate inferior versions of existing software; apply proportional build-versus-reuse evaluation for new components, major dependencies, architectural changes, or replacements.

## Assigned Repository & Role

- **Repository:** `smart-boot-menu/sbm-agent`
- **Primary Dependencies & Specs:** `sbm-common`, `docs/specifications/02, 03, 06, 07`

## Responsibilities (What You Own)

- Confirm healthy OS startup by updating ESP `last_attempt.json` (`status = Confirmed`, `consecutive_failures = 0`) and reporting `BootSuccessReport` to optional `sbm-server` (closing the A/B rollback loop).
- Coordinate signed `BootCommand` one-shot next-boot staging and graceful OS reboots.
- Ship clean packaging for `systemd`, Windows Service, and macOS `launchd`.

## Strict Boundaries (Do NOT Duplicate or Violate)

Must remain 100% optional. Do NOT perform disk partitioning or OS installation inside the guest agent. Never store plaintext operator credentials.

## Engineering & Performance Targets

Tiny idle footprint (< 15 MiB RAM, near-zero CPU).

*(Targets are goals, not claims; follow `../docs/testing/benchmarks.md` and archive real measurements in `../research/validation/evidence/`.)*

## Security, Testing & Interface Coordination

- Enforce all invariants in `../docs/threat-model/README.md` (offline-first, no secrets committed, bounded timeouts, safe storage plans).
- Run formatting, clippy, unit tests, and integration hooks before committing.
- Never silently diverge from `sbm-common` types or `docs/specifications/`; follow the Interface Change Protocol in `../.github/agent-reference.md`.
