# Changelog

All notable changes to Crewix Free release artifacts and documentation.

## 1.0.0-rc319 — 2026-12-17

### Fixed
- Final PATH sync in the installer: every shipped tool is linked under `/usr/local/bin` after installation (fixes missing command links on a cold install, including doctor, alert, send, distill, listen, speak, local-registry and accept).

### Added
- Prebuilt VM image `crewix-free-1.0.0-rc319.qcow2` (3.09 GiB compressed qcow2, boots to fresh setup wizard; SHA256 `f6f458e1b3f2868dc797400c052284efad2ac5c8cea1d10c04645172ae7f308d`), with Proxmox / QEMU / libvirt import instructions in `docs/PREBUILT_VM.md`.
- Illustrated installation guide (`docs/INSTALLATION_GUIDE.md`), technical specification (`docs/TECHNICAL_SPEC.md`) and Pro upgrade guide (`docs/WHY_CREWIX_PRO.md`).
- Quick start (`docs/QUICKSTART.md`) and FAQ (`docs/FAQ.md`).
- One-line upgrade helper at `https://downloads.crewix.dev/install.sh` (existing installations only; downloads and verifies the pinned `.run`).
- `SHA256SUMS` now lists both the full ISO and the `.run` upgrade package.
- Security policy (`SECURITY.md`), support guide (`SUPPORT.md`), contributing guide and issue templates.

### Verified
- Cold install from `crewix-installer-1.0.0-rc319.iso`: installer `rc=0`; `crewix-doctor` PASS 28 / 0 FAIL; Dashboard, Telegram and OCR checks passed.
- ISO SHA256: `1a19080ce0b6b424e785e5430463926651483280aa8e04c1293a6a31d23c7228`
- `.run` SHA256: `520b7251d0caf47fdbe8e4f8a37a328b04e6bef03f49ff1953be22cab4c084fc`

### Downloads
- ISO: https://downloads.crewix.dev/crewix-installer-1.0.0-rc319.iso
- Upgrade `.run`: https://github.com/wfong1399/crewix/releases/tag/v1.0.0-rc319
- Checksums: https://downloads.crewix.dev/SHA256SUMS
