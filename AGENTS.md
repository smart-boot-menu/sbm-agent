# AGENTS.md — `sbm-agent`

Follow the universal Smart Boot Menu agent rules in [`smart-boot-menu/.github/AGENTS.md`](https://github.com/smart-boot-menu/.github/blob/main/AGENTS.md) (locally `../.github/AGENTS.md`).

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
