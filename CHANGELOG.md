## 1.0.0-rc335 — 2026-12-28

- Fix sched job `ctx-index-tools` (on pve/brain33: `FAIL build-tools-live: ModuleNotFoundError: No module named 'ruamel'`): `crewix-ctx-index build-tools-live` now re-execs under `/opt/crewix/agent-core/.venv/bin/python` before importing `model_tools` (system python3 on the fleet lacks ruamel).
- Verified on pve: `built-tools agent=brain33 count=25 elapsed=1.8s`.
- ISO: `crewix-installer-1.0.0-rc335.iso` 3,701,125,120 B sha256 `4da2ad4daabe8d4418c856b00294ee2ed42986b5012c58446220498594c8ebed`
- .run: 10,651,325 B sha256 `ccd7c617c1f2ede5b9cdbb24670752672c9bd195dfb3eeda8cfa8591477a6e33`

## 1.0.0-rc334 — 2026-12-27

- Z1 fix found by the real rc333 11Q (12/12 agents Q9 non-PASS): 4 CJK lines in `AGENT_USER_GUIDE.md` (§7/§13 text added by rc331) replaced with English; shipped surface passes `crewix-rules` Z1 on all 7 hosts.
- 11Q rerun after rc334: 132/132 PASS (Q9 12/12; windy Q6; mandy Q4–Q6; brain33 Q1 after its own SOUL Agent ID fix).
- ISO: `crewix-installer-1.0.0-rc334.iso` 3,662,047,232 B sha256 `6194b861ee126e2d5aaee0b57438fa75d34bf6d208a8e53c7f820b0399d07b27`
- .run: 10,639,131 B sha256 `eaf52683a635357d0fe5188f37d603f54f59f5d84459cf8f3563b928a8bf89e9`

## 1.0.0-rc333 — 2026-12-27

- Design canon updated to the new A2A state: rulebook §6 **A5 No auto-reply** (`A2A_AUTO_REPLY=0` fleet default; reply explicitly with `crewix-send --to <caller> --reply-to <mid>`, one reply per frame, no receipt frame) and **A6** (replies inherit their thread root; `<=2` rounds per thread binds); rulebook pin, guide §13 / rc323 note, wake-guard contract v1 change record.
- `crewix-publish.sh`: new `--remote-dist` so the guard-install verification uses the target host's mount path when the local mirror uses another mount (`/mnt/agentNAS-rw` vs `/mnt/agentNAS`).
- ISO: `crewix-installer-1.0.0-rc333.iso` 3,623,030,784 B sha256 `8bd0b1819f860899148dbdb10509e8fc373a84e5e7cda3cbe103f6c5e2f29471`
- .run: 10,627,709 B sha256 `cdb61c95d825b670d9466a5acc738d5fc566e82f67dfa04ec2f6614173163850`

## 1.0.0-rc332 — 2026-12-27

- A2A thread-root inheritance for explicit `crewix-send` receipts: receipts also live in `/home/<agent>/.crewix/receipts` (full schema, `peer_message_id` = reply target); both locations are linked and the policy root walk falls back to the receipt. Fixes `explicit_linked=0` found in the rc331 live test.

## 1.0.0-rc331 — 2026-12-27

- **A2A ping-pong root fix.** The hook now honours `A2A_AUTO_REPLY` (fleet default `0`: no turn-end auto-send; logs `AUTO_REPLY_OFF`). Replies are recorded as children of the inbound frame (`p:<sent>` / `t:<root>`), the spool frame `reply_to` is read from `frame.params.message.metadata.reply_to`, and the wake prompt starts with `【A2A 訊息｜mid=…｜reply_to=…｜caller=…】` plus the explicit `crewix-send --reply-to <mid>` instruction. Guide §13 documents the change.
- `crewix-supervisor-check`: one runner per host (falls back to the lowest-slot local agent when `/opt/crewix/supervisor` is absent).
- Verified after the 2026-12-26 11Q fan-out (48 roots, 901 wakes / ≈US$11.4 fleet-wide): auto-reply off, thread-root cap binds, live round-trip ends without a new auto frame.

## 1.0.0-rc330 — 2026-12-26

- `crewix-supervisor-check` no longer treats the expected `POLICY_ROUND_CAP` receipt as an unhealthy issue.

## 1.0.0-rc329 — 2026-12-26

- Core context coverage, memd archive headers and the midterm-fresh gate.

## 1.0.0-rc328 — 2026-12-26

- `crewix-lane-warm`: send `Authorization: Bearer <LOCAL_LLM_API_KEY>` (read from `~/.crewix/keys.env`, falling back to env; keys.env wins so a long-running service's stale pre-rotation env key cannot shadow the current key). Gateway at .160:18083 turned LAN keyless off on 2026-12-25 08:00 HKT, so the hourly warm job was failing http=401 on every host since then; 401 now prints a fail-loud hint naming the keys file and whether a key was loaded.
- Verified: brain slot0 `WARM ... http=200 bytes=639`; no-key negative still `FAIL ... http=401`; fleet 7 hosts upgraded to 1.0.0-rc328.
- ISO: crewix-installer-1.0.0-rc328.iso 3,779,549,184 B sha256 9de3e8762c8d4fbfc06807904ee7c092d2a394a13e5c07acd30ef82a40b81ab3
- .run: 10,679,500 B sha256 05612ad82ed8792988592eb508dc04de60f7f96ffd3605aebd06274e2ab17209

## 1.0.0-rc327 — 2026-12-26

- Rebuilt from rc326 with remaining #2/#3 context/memory work:
  - #2: tools table bootstrap (`build-tools-live` + 04:40 job), `crewix-context plan` missing-table fallback and budget breakdown, `--dry-run`/`--strict`; held-out tool top-k shadow eval (62 cases) and fixed-prefix/dynamic-tail budget split + core-coverage warning.
  - #3: B1 recall URL fallback (background8 port) + unbound fix; B2 warning rc propagation + writable audit path + legacy memd-dup path; upper-targets brain33 `memory_root` repair; V2 manifest authority/content-window/hash-scope/valid-empty metadata; recall latency/duplicate benchmark tool.
- Carries rc326 fixes: app loopback bind migration + watch unit enable on upgrade; supervisor-check per-agent identity ports; backlog_clear rc=0/jitter/HTTPError detail.
- ISO: crewix-installer-1.0.0-rc327.iso 3,740,327,936 B sha256 23a3e4a7519110764cb65fc2364bbd5a269a81beb70d50d93236b494140b8043
- .run: 10,668,335 B sha256 5fbe9b0368e33f125bb7a306757c1023b45281972b4097dffe6b435a30472779

## 1.0.0-rc325 — 2026-12-25

- A2A hook B+C: per-caller coalescing of unread text frames (window 2s, max 20) and survey spool (`X-CREWIX-SURVEY` first line, no turn); cross-thread caller budget opt-in (`POLICY_CALLER_BUDGET`).
- `crewix-notify --channel local` resolves per-agent state dir from paths.conf (fixes multi-agent outbox Permission denied).
- `crewix-modelcheck` finds model_selection under `/var/lib/crewix-<agent>`/config dir and prefers populated cells; fixes false RUNTIME WENT ELSEWHERE alerts.
- Shipped changelog translated to English (Z1 clean); doc/guide binding rc325.
- Carries memd root unify (installer+upgrade), watch restart on upgrade, sched history append lock, config permission/group fixes.
- ISO: crewix-installer-1.0.0-rc325.iso 3,661,832,192 B sha256 c82f23f81650e149d711889bc912da3ab4a9727d21f178c996bfc7c5914f8f47
- .run: 10,636,806 B sha256 2c8ba0339805526af2293dd1ddbcc0070b4b72e3a4be9b6f1fe4d2147a9313d9

## 1.0.0-rc324 — 2026-12-24

### Added / Changed
- Agent guide updated: new rc323–rc324 section (open A2A + anti-ping-pong, job baseline frequencies, l5 producer preset LLM + local distilled input, config permissions, watch cooldown identity, per-agent unit memory env).

### Fixed
- Per-agent `watch`/`sched`/`app` units now receive `CREWIX_MEMORY_ROOT` + `CREWIX_PATHS_FILE` (upgrade shape drop-ins); fixes multi-agent memd status pointing at primary agent root (alerts on alpha/rita/wendy/windy/duoduo/steve/sunny).
- Watch alert cooldown keyed by stable check identity (`ext:<id>` / builtin prefix) instead of full dynamic alert message; legacy alert_last keys migrated; corrupt state guarded (GPT patch, Claude review PASS, 7 tests).
- `agent-l5-producer`: reads local per-agent Crewix distilled (`<YYYY-MM-DD>.md`) with legacy NAS fallback, skips <300 B placeholder; fixes `no distilled` for rita/wendy/steve/sunny (real backfill verify=ok).
- Carries rc323 fixes: config.json permissions (accept self-test preserves uid/gid; shared group `crewix` on multi-agent hosts), open A2A, anti-ping-pong orphan bucket/fail-closed, supervisor-check no-sudo + 5m window, baseline frequency reduction.

### Known
- rc324 published/deployed 2026-12-24; agent-local customisations (Mandy TTS endpoints, Mandy cron consolidation) remain local, not in pack.

## 1.0.0-rc323 — 2026-12-24 (rebuild fd0c362b)

### Changed
- Fleet-wide open A2A: upgrade removes `CREWIX_HOOK_ALLOW_PEERS` allowlist drop-ins for every agent (no whitelist); anti-ping-pong remains mechanical (ack-only drop, per-thread ROUND_CAP=2, per-caller orphan bucket for unknown reply_to, caller required/auth-only) + tests/test_a2a_policy_pingpong.py.
- `agent-l5-producer`: provider-agnostic — reads each agent `config.yaml` (`model.default`, `base_url`, `key_env`), no DeepSeek hardcode (alias only when base_url is api.deepseek.com); writes bigpicture to per-agent `memory/bigpicture` (writable, not NAS).
- jobs.baseline.json frequencies lowered fleet-wide: daily-memory-distill 2/day (00:30,12:30); qc-sweep / crew-health / background8-ingest every 6h; l0-skill-renew Mon 05:05 (from 05:00).
- Mandy local consolidation (agent-local): Hermes cron 58→21 (6 intake guards + demo watch merged to mandy-intake-all 5m; 2 sentinels → mandy151-sentinel 15m; disabled jobs removed; upload-notify 15m; reddit watch daily); sched supervisor-crew-health disabled; backups kept.

### Fixed
- build/publish gates: no-sudo jobs.baseline gate (build+publish); fleet_baseline_gate drift check; publish `--replace-sha` when matching sole trust line; CIFS cp fallback; DIST path; RULES_TOUCHED declaration; manifest includes native/crewix_upper_sync_runner.sh.
- supervisor-check: no sudo in sched job, skip unreadable cross-crew hook.log, 5-minute timestamp window (old wake_rc=2 false alerts).
- background8 setup derives service user from agent unit (brain33 runs User=brain).
- config.json permission root cause fixed (crewix_accept restore preserves uid/gid; upgrade uses shared group crewix); fleet hotfixed 13/13 readable: crewix_accept.py restore no longer loses uid/gid; upgrade permission block uses shared group `crewix` so all agents on multi-agent hosts can read config.json (live fleet hotfixed 13/13 readable).

### Known issues
- none (config.json fix shipped in this rebuild).
- rita/wendy/steve/sunny l5-producer backfill blocked "no distilled" (separate memory distill gap).

## 1.0.0-rc323 — 2026-12-23 (initial)

### Changed
- Fleet-wide open A2A: upgrade removes `CREWIX_HOOK_ALLOW_PEERS` allowlist drop-ins for every agent (no whitelist); anti-ping-pong remains mechanical (ack-only drop, per-thread ROUND_CAP=2, per-caller orphan bucket for unknown reply_to, caller required/auth-only).

## 1.0.0-rc322 — 2026-12-23 (rebuild: baseline synced)

### Fixed (rebuild)
- jobs.baseline.json: supervisor-crew-health no longer calls `sudo -n` (sched runs with NoNewPrivileges=yes → rc=1 every 5 min on all 13 agents); script skips unreadable cross-crew hook.log and filters stale (>5 min) hook entries.
- Pack ships native/crewix_upper_sync_runner.sh (referenced by Brain upper-memory-sync job); build gate guard test added (tests/test_jobs_baseline_no_sudo.py).

## 1.0.0-rc322 — 2026-12-23 (original)

### Added
- Background-8 3+5 v2: skip gate (trivial/cooldown), 2200-char budget, 350 chars/entry, layer caps, cross-pool dedupe, compact provenance format, inject flag.
- Default-on policy: background8 sidecar install/enable for fresh install and upgrade; background8 ingest job; agent L5 producer job; Brain upper-memory-sync job + upper targets generator; memory-anchor builder + recall integration + job.
- L0 P1: 79 remaining items fixed across listen/wake_retryd/local_registry/packs/bootstrap/install/channel/hook/bb/rules/app/lane-health/ledger/lamp/send/qr.

### Fixed
- Memory plugin sync_turn passes --source (raw write had silently stopped fleet-wide after gateway restart); fail-loud on rc/timeout; 30s append budget.
- crewix-mem flush subcommand restored; crewixctl/doctor/profile manifest refreshed (file_versions auto-bless at build + publish gate).
- outbound-dispose-queue resolves app port from identity (24020-24023) instead of hardcoded 8791.
- upgrade now installs jobs.baseline and merges new jobs into every local agent; rollback removes newly added files.
- discovery mdns multicast join + registry HTTP sha256 pin; brainix-migrate test isolation.

## 1.0.0-rc321 — 2026-12-22

### Added
- Background-8 (3+5) core: curated universal pool + relevant layers, local two-pool HTTP sidecar, opt-in runtime hook.
- Upper memory sync: L4/L5 local-copy materializer and SSH push transport.

### Fixed
- rc321 staging fixes: memory.conf fail-loud doctor check; memd template preflight; Telegram getMe consecutive-failure threshold; model-use sync to crewix.yaml and per-agent unit; approval policy reload and merged defaults; outbound state-dir/inbox diagnostics; 3-hour distill baseline; numeric/None timestamp tolerance.

### Changed
- Agent User Guide updated: VERSION binding 1.0.0-rc321; 113-page PDF; zero CJK.

### Downloads
- Upgrade `.run`: https://github.com/wfong1399/crewix/releases/tag/v1.0.0-rc321
- SHA256 `6d574967a99271b746010de6ab52e41f069014c6e4330ab1ae38a33126825a15`

## 1.0.0-rc320 — 2026-12-21

- Full-source QC P0 fixes: bootstrap env pass-through; SSH host-key checking; publish TRUST/GATE defaults; backlog_clear rc check; lane-health unit validation/list-form; recallsvc agent path validation; upgrade rollback SHA256 verification; supervisor sudoers role gate; send bare-path error mapping/--no-bb.
- Agent User Guide English refinement: 32 chapters + appendices, 112-page PDF, 0 CJK, VERSION binding 1.0.0-rc320; included under `docs/agent_user_guide_20261220/` and release assets.
- Upgrade pack: `crewix-upgrade-1.0.0-rc320.run` (SHA256 `5273a0bcc784563e8c86f96478fd1bdce6f1b98672150ee9b0cdee7b3748a38b`).
- Upgrade `.run`: https://github.com/wfong1399/crewix/releases/tag/v1.0.0-rc320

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
