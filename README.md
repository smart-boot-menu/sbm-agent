# Optional Guest OS Background Agent (`sbm-agent`)

Lightweight optional Rust daemon running inside installed Linux, Windows, and macOS operating systems for boot-success confirmation, health reporting, and authorized remote reboot coordination.

> **Project Status:** Phase 0 initialized — ready for dedicated engineering agent implementation targeting **SBM 0.1**.

## Scope & Responsibilities

- Confirm healthy OS startup by updating ESP `last_attempt.json` (`status = Confirmed`, `consecutive_failures = 0`) and reporting `BootSuccessReport` to optional `sbm-server` (closing the A/B rollback loop).
- Coordinate signed `BootCommand` one-shot next-boot staging and graceful OS reboots.
- Ship clean packaging for `systemd`, Windows Service, and macOS `launchd`.

## Canonical Documentation & Contracts

- Central coordination & roadmap: [`smart-boot-menu/sbm`](https://github.com/smart-boot-menu/sbm)
- Normative specifications & ADRs: [`smart-boot-menu/docs`](https://github.com/smart-boot-menu/docs)
- Primary-source technical research: [`smart-boot-menu/research`](https://github.com/smart-boot-menu/research)
- Shared Rust types & JSON Schemas: [`smart-boot-menu/sbm-common`](https://github.com/smart-boot-menu/sbm-common)
- Agent guide: [AGENTS.md](AGENTS.md)

## License

Original code and documentation in this repository are dual-licensed under [MIT](LICENSE-MIT) OR [Apache-2.0](LICENSE-APACHE), subject to third-party licensing requirements for bundled external components.
