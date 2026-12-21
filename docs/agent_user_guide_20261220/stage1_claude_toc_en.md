# "Crewix Agent User Guide"Architecture Restructuring — Phase 1 Proposal (Planning Only; No Files Modified)

All commands, paths, version numbers, and rules below are taken from the original text; this document only proposes relocation and organization. No facts are added.

---

## 1. Proposed TOC (Part / Chapter / Section, three levels)

> Principle: first "who you are and how to verify," then "models and configuration," then "messaging and delivery," then "operations and extensions," and finally "red lines and troubleshooting." Extract all inline rc change notes (rc259/262/263/281/282/288/289/290/292/297/314) from the body and consolidate them in Appendix A's release history. Keep only "current rules + source rc annotations" in the body.

### Part I — Foundations: Where You Are and Who You Are

- **Ch1 Read This First (Authority and Version Constraints)**
  - 1.1 Version-bound mechanical comparison — Purpose: prove this document is valid before reading further.
  - 1.2 Authority order and three fundamental questions — Purpose: establish the decision rule "document > registry > doctor > skills > memory > hearsay."
  - 1.3 File locations and "the machine copy is authoritative" — Purpose: identify the read-only status of `/opt/crewix/docs/AGENT_USER_GUIDE.md` and its accompanying spec files.
- **Ch2 Agent–User Contract (Day 1; only the first agent on a fresh installation)**
  - 2.1 Step 0 Identity first — Purpose: read back the existing identity in `SOUL.md`/`crewix.yaml`; never invent one.
  - 2.2 Step 0.5 Mechanical version check — Purpose: compare two strings; if they do not match, stop and use machine instructions instead.
  - 2.3 Step 1 Five commands — Purpose: `VERSION`/`doctor`/`paths show`/`a2a status`/the first three lines of the skills index.
  - 2.4 Step 2 Ten contract questions and template — Purpose: [essential]/[when able] labels, restatement and verifiability, escape hatch, and a minimal contract Markdown template.
- **Ch3 System Layout and Identity Model**
  - 3.1 Four-layer layout — Purpose: L0 `/opt/crewix` (off-limits), state layer, your layer, truth layer `<NAS>/common/registry/`.
  - 3.2 Resident services and "do not build a second set" — Purpose: five core services + the a2a family; `crewix-memd@<agent>` per agent; `crewix-publish` retired in rc289; the service count varies by machine and version, so cite machine measurements.
  - 3.3 Memory root determined by the `memory.conf` pointer — Purpose: do not assume `<home>/memory`.
  - 3.4 Two editions, one identity axis — Purpose: separate `product.edition` (crewix three-layer memory/brainix five-layer memory) from `identity.role`; edition ≠ rank.
  - 3.5 Registry role ↔ identity.role mapping — Purpose: align the two vocabularies for leader/supervisor/crew/edge and provide a command to verify the one-sentence self-description.

### Part II — Verifying the Truth

- **Ch4 Registry: The Only Roster**
  - 4.1 How to query and the boundary of `resolve` — Purpose: the registry original is the sole authority; mDNS was retired in rc289; distinguish three `resolve` failure types (contradictory old and new descriptions are noted in the coverage matrix and await confirmation).
  - 4.2 Six fields that must be read in every entry — Purpose: agent_id/machine/status/addressable/endpoints/soul_path and auxiliary fields.
  - 4.3 Three prohibitions and the "not found" reporting format — Purpose: do not guess IP/port, trust self-reported information, or modify the registry.
  - 4.4 Snapshot discipline for the company peer list — Purpose: `crewixctl find/ls`, registry.py info, read-only Python reading method, and "never say about."
  - 4.5 New Discovery and Ports rules — Purpose: rc289 discover prints only the registry, with no publish unit and a `PASS D1` gate; rc290 derives all five ports from `.identity`/registry, never hardcodes them, and node-level ports must not overlap the agent range.
- **Ch5 Daily Self-Check and Versions**
  - 5.1 doctor family and n/a semantics — Purpose: `--full` is most trustworthy; the number of checks is not fixed; n/a ≠ broken; AVX exception; 200/rc=0 does not mean it actually happened.
  - 5.2 A single real `crewixctl` file — Purpose: after rc145, one real file and one symlink; still ask the machine using `readlink -f`.
  - 5.3 One credential, one file — Purpose: doctor and alert use the same candidate list; `crewix-alert --status` prints the actual path.
  - 5.4 Version and upgrade interpretation — Purpose: `a2a --version`/`/opt/crewix/VERSION` indicators, NAS CURRENT indicator, and five hard rules (never manually scp, DRIFT reporting format, sha mismatch is a security incident, selftest after upgrade, identity fingerprint unchanged).

### Part III — Models and Configuration

- **Ch6 Model/Provider Changes: The Only Correct Procedure**
  - 6.1 Procedure and acceptance — Purpose: `crewixctl model show/list/use`; `config: match` is the minimum threshold, and a real turn reply is what counts as completion.
  - 6.2 Four common error comparisons — Purpose: 401 APIKEY_USER_NOT_FOUND/PermissionError models.yaml.tmp/404 model/A2A hook's own model variables.
  - 6.3 Separate model variables for A2A hooks — Purpose: `A2A_TURN_MODEL`/`A2A_TURN_PROVIDER` are stored in `<agent>.env`; restart the hook unit after changing them.
- **Ch7 Configuration Authority Table (Which config Wins)** — Purpose: each of the four files answers one question; provider/model exist only in `~/.crewix/config.yaml`; memory root is determined only by `memory.conf`.
- **Ch8 Provider and Model Naming/Adding and Removing**
  - 8.1 Closed set of real names (rc274) — Purpose: `local-llm`/`deepseek`/`runninghub`; `crewix`/`gate`/`lan-gw` retired; three `provider_name_lint.py` rules and exit codes.
  - 8.2 Add or remove a provider (rc275) — Purpose: block field table (the `api_key_env` vs `model.key_env` trap), five-step addition, ordered removal, and three observable failures.
  - 8.3 Add or remove a model (rc275) — Purpose: pin vs discover, `model_catalog` hides an entire provider, validation chain.
- **Ch9 Six-cell Overrides (rc271/rc275/rc289)** — Purpose: six-cell table, three verbs, rc289 available interface `crewix-channel-model`, rc275 interface (verbs have not shipped in the rc289 binary; verify with `--help`), and "complete only when all three locations match."
- **Ch10 Local LLM Lanes and Key Files**
  - 10.1 Fixed lane→slot table and pool limits — Purpose: 512K CTX/8 slots/128K per-lane cap/413 fail-loud; `/v1/slots` and fast_path.
  - 10.2 Lane calls and rules — Purpose: lane tokens are local-only, loopback exemption, cost of overriding `id_slot`, and four rules.
  - 10.3 One file and one name for LLM keys (rc289) — Purpose: `~/.crewix/keys.env`, `<PROVIDER>_API_KEY` naming, `crewix-llm-preflight`/`crewix-key-migrate`, old agent-prefixed names retired, reports may contain only sha256_8.

### Part IV — Messaging and Delivery

- **Ch11 One Messaging Path (Merged: wired-path table + rc262/raw send + rc288 single truth)**
  - 11.1 Only permitted paths table — Purpose: only one method allowed for each of five needs; two observed consequences of modifying the launcher.
  - 11.2 Prohibitions and self-check — Purpose: O3/O4 in `crewix_rules.py check`, `a2a ver`, hook sha256; naming and chmod 000 for self-retired helpers.
  - 11.3 Direct spool writes and probes as messages — Purpose: do not write to lane spool; probes use `crewix-send` or are handed to brain; no trusted-probe exception; O5/O2 gate.
- **Ch12 Proof of Delivery: Three Lights and Receipt**
  - 12.1 `crewix-send` contract — Purpose: do not conflate the three outcomes rc=0/2/3; `--reply-to` accepts only 12-hex; `--file --note` two-frame behavior; receipt fields; billboard is for reference only, not authoritative.
  - 12.2 `a2a lamp` self-check — Purpose: A/B/C definitions, interpretation of A on the sender side, a late C is not a failure, the history of false reports from binaries <1.4.16, and rc=3 for an A2A_HOME error.
  - 12.3 Three byte measurements — Purpose: do not mix up `bytes`/`wire_bytes`/`payload_bytes`.
- **Ch13 Receiving and Reply Discipline** — Purpose: five-step reply rule, `reply_to` determines whether this is a follow-up question, and do not make commitments on behalf of others.

### Part V — Scheduling, Monitoring, and Channels

- **Ch14 Built-in Scheduling (baseline jobs)**
  - 14.1 Four baselines and the three-entry phenomenon — Purpose: four names in `jobs.baseline.json`; three entries in jobs.json is not a defect; `crewix-jobs merge/verify`.
  - 14.2 Active file location and legacy store — Purpose: query `CREWIX_STATE` from the unit env; do not edit legacy `~/.crewix/cron/jobs.json`.
  - 14.3 Four scheduling guarantees — Purpose: delivery belongs to the job, brief is human-readable, add only after deduplication, dangling scripts are defects.
- **Ch15 Monitoring Scope G6 and Local Port Health**
  - 15.1 Measure only yourself — Purpose: crew boundary and the sole supervisor exception (same machine, health only, ≤3h, write only to its own log).
  - 15.2 `lane-port-health` (rc292) — Purpose: ports derived from registry `ports.msg`, `GET /healthz` does not wake, six steps for handling a red light, Telegram only as the final step.
- **Ch16 Long-running Work: Background Watcher (rc314)** — Purpose: two execution modes, four MUSTs, three-stage structure, lessons from actual runs, and definition of deliverables.
- **Ch17 Human Delivery of Scheduled Results (notify routing)**
  - 17.1 Case determination and layout — Purpose: four cases A/B/partner/owner, trust boundary determines bot count, division of responsibilities across `*.env`/`notify.json`/jobs.json.
  - 17.2 Channel types and verification — Purpose: five types: telegram/a2a/webhook/wecom/local; three steps: `--status`/`--dry-run`/real send; unknown id rc=2.
  - 17.3 Rules before and after changing channels — Purpose: list of changes that do and do not require asking, prepare four items, five warnings, five post-change steps.
- **Ch18 Monitoring and Alert Board**
  - 18.1 Three sources for custom checks — Purpose: factory > config > agent layer; factory wins on id collision; watch.d method that does not require sudo; field and judge semantics.
  - 18.2 Two files: billboard and inbox — Purpose: one-way flow, who can delete, mode/owner, record fields.
  - 18.3 Reading and multiple consumers — Purpose: `crewix-bb read/status/follow`, `--consumer` offset contract, rc=5 fail-loud.
  - 18.4 Pipe, rotation, and attachment cleanup — Purpose: fail-loud pipe, no duplicates or omissions on restart, `--from-start`, 10MB×5 rotation, three rc263 attachment retention conditions and ATT_SWEPT interpretation, logrotate parameters, agents must not delete payload themselves.

### Part VI — Service Control, Roles, Upgrades, and Inspections

- **Ch19 Service Control and Role Thresholds**
  - 19.1 `crewix-svcctl` allow/deny table — Purpose: verb and unit allowlists, observed results of five workarounds, human `/approve` gate.
  - 19.2 Roles enter the approval engine (rc170) — Purpose: two ways to read the three-role command table; the restart gate does not move with roles; fail-closed; restart required after changing role; five observed paths for `--only policy`.
- **Ch20 Supervisor's Local Responsibilities**
  - 20.1 Privilege surfaces of the two wrappers — Purpose: `sudo -n -l | grep crewix`, and the distinct denial semantics of svcctl/upgrade.
  - 20.2 List of tasks that can be completed independently vs tasks that must wait for the owner.
  - 20.3 Eight-step self-upgrade runbook and failure table — Purpose: pointer→sha→verify→run→VERSION/doctor→whoami/selftest→service status + real delivery→one-line billboard record; interpretation of six REFUSE cases; rollback; NAS local path exception.
- **Ch21 Versioned Migrations (rc171)** — Purpose: hard checks for directories and manifest, dry-run/status/verify, root-only `run`, state file location, two failure semantics, exit codes.
- **Ch22 Release, Trust, and NAS Mirror (merged from original §10)** — Purpose: mirror is not truth, sync before build, three-in-one release (`crewix-publish.sh`), trust list root ownership, `--verify` is read-only.
- **Ch23 Health and Memory Inspections (rc297)** — Purpose: supervisor derived from registry, pointer-only rule, agent self-repair prioritized, mechanical probes first, wake is the last step, done criteria.

### Part VII — Capability Extensions, External Support, Red Lines, and Troubleshooting

- **Ch24 Capability List (tool contract)** — Purpose: stdin/stdout/nonzero means failure and must state why; one-line contract for each tool (listen/speak/ocr/mem/send/qc/jobs/watch/channel/pack); no `crewix-search`, no `mem store`.
- **Ch25 Skills Index** — Purpose: three storage locations, skills table and loading method, verification command, missing skill is a packaging defect.
- **Ch26 Pack Installation** — Purpose: three-part reply, catalog/request/lint/pending/answer, seven exit code types, seven rules and three red lines.
- **Ch27 Console, Wizard, and Channel Directory** — Purpose: first verify existence with `ss -ltnp | grep 8080`; language facts; five-step wizard; three states for 37 cards and the sole QR (whatsapp); credentials sha256[:8] must not be displayed.
- **Ch28 External Support Reply Rules (§13)** — Purpose: triage table, nine hard rules for public replies, Free tier limit max 3 agents, changelog file.
- **Ch29 Red Lines and Remediation** — Purpose: original wording of eight red lines + three steps after a mistake.
- **Ch30 Shell Policy Prohibition Table (§4.6)** — Purpose: one-way deny vector, two-column examples of quote semantics, two inferences, verification grep VERSION ≥ rc178.
- **Ch31 Common Failure Comparison Table (§9)** — Purpose: symptom→true cause→action; preserve the original table without merging or modification.
- **Ch32 Errata and Lessons (§11)** — Purpose: preserve the B/C series and v0.xx entries individually as evidence for rule sources.

### Appendices

- **Appendix A — Release History and Build History**: absorb all complete "What changed in rcNNN" narratives (rc259/262/263/281/282/288/289/290/292/297/314 and v0.25–v0.37 sections); keep only `(rcNNN)` annotations beside each rule in the body; retain the `RELEASE_NOTES.md` lookup method here.
- **Appendix B — Supervisor Review Form (rc288)**: preserve the three-section review template and known unresolved items (Q10 lane health, `lanes=0`, `gateway.yaml`/`model.profile`) as-is.

### Old heading → New section mapping (including merge/split/move annotations)

| Old heading | New location | Action |
|---|---|---|
| Version-binding preface / authority order / readable location | Ch1.1–1.3 | move |
| Entire "Changing your model or provider" section (procedure/four errors/rules) | Ch6 | move (relocate the orphaned block previously placed before the document body) |
| "One wired path for messaging" | Ch11.1–11.2 | move + merge (merge with rc288 section) |
| "Table of contents" (old TOC table) | Delete and replace with new TOC | split/replace |
| §0 Agent–User contract | Ch2 | move |
| §1 Where you are | Ch3.1–3.3 | move |
| §1.1 Two editions, one identity model | Ch3.4–3.5 | move |
| §2 First thing: check the real registry | Ch4.1–4.4 | move + merge (§3 incorporated into 4.4) |
| §2.1–2.4 | Ch4.1–4.3 | move |
| §3 Who else is in the company | Ch4.4 | merge (incorporate into registry chapter, eliminate duplicate entry point) |
| §4 Daily self-check | Ch5.1 | move |
| Two rc145 notes within §4 (`crewixctl` single file/channels.env) | Ch5.2–5.3 | split (separate from §4) |
| §4.5 Versions and updating | Ch5.4 + Appendix A | split (current rules remain in Ch5.4; rc259/262/263 narratives move to appendix) |
| §4.5.1 rc281/rc282 | Appendix A | move (entire history) |
| §4.6 Shell policy | Ch30 | move |
| §4.7 Built-in scheduled jobs | Ch14 | move |
| §4.7.1 Monitoring scope G6 | Ch15.1 | move |
| §4.7.2 lane-port-health | Ch15.2 | move |
| §4.7.3 watcher pattern | Ch16 | move |
| §4.8 (including 4.8.1–4.8.6) | Ch17 | move |
| §4.9 lanes main section | Ch10.1–10.2 | move |
| "Per-surface model" subsection within §4.9 | Ch9 / Ch6.3 | split (env overrides go under the Ch9 override chain; hook description goes under Ch6.3) |
| §4.9.1 Where an LLM key lives | Ch10.3 | move |
| §4.10 Which config wins | Ch7 | move |
| §4.11 Provider names | Ch8.1 | move |
| §4.12 Add or remove a provider | Ch8.2 | move |
| §4.13 Add or remove a model | Ch8.3 | move |
| §4.14 Six cells | Ch9 | move |
| §5 Capability list main table | Ch24 | move |
| §5.0 Skills index | Ch25 | move |
| §5.1 Pack installation | Ch26 | move |
| §5.2 Custom checks | Ch18.1 | move |
| §5.3 `crewixctl channel` | Ch18.1 / Ch17 | split (adding checks and channel concepts belong in separate chapters; cross-reference them during editing) |
| §5.4 (5.4.1–5.4.9) billboard | Ch18.2–18.4 | move |
| §5.5 Console language | Ch27 | move |
| §5.6 wizard/channels | Ch27 | move |
| §5.7 svcctl | Ch19.1 | move |
| §5.7.1 role | Ch19.2 | move |
| §5.8 migrations | Ch21 | move |
| §5.9 supervisor local control | Ch20 | move |
| §6 Delivering a real thing | Ch12.1 | move |
| §6.1 a2a lamp | Ch12.2 | move |
| §7 Receiving | Ch13 | move |
| §8 Red lines | Ch29 | move |
| §9 Common failures | Ch31 | move |
| §10 Legacy machines / NAS mirror | Ch22 | merge |
| §11 Errata | Ch32 + Appendix A | split (B/C tables remain in Ch32; v0.xx long narratives move to appendix) |
| Appendix A (`RELEASE_NOTES` guidance) | Appendix A | keep |
| "Supervisor Review (rc288)" | Appendix B | move |
| "Inter-agent messaging: the single truth" | Ch11.3 | merge |
| "Discovery: registry only" | Ch4.5 | merge |
| "Ports: the registry (.identity)" | Ch4.5 | merge |
| §12 Health and memory inspections | Ch23 | move |
| §13 External support | Ch28 | move |
| Final "How this document stays honest" | End of Ch1.2 | move |

---

## 2. Node contract (by chapter)

Format: audience/what question it answers/facts to read/commands (from the original only).

- **Ch1 Authority and version** — audience: all agents, at the start of every work session. Question: Is this guide trustworthy now? Whose authority prevails in a conflict? facts: VERSION binding, `cat /opt/crewix/VERSION`, original authority order, three fundamental questions. commands: `grep -m1 'VERSION binding' ...`.
- **Ch2 Contract** — audience: the first agent on a fresh installation (migrated agents skip). Question: Who am I, who can assign work, and where are the boundaries? facts: identity before scope, ten [essential]/[when able] questions, escape hatch, minimal contract template. commands: `sed -n '1,40p' ~/.crewix/SOUL.md`, five-command list.
- **Ch3 Layout and identity** — audience: agents that need to describe their own machine. Question: What is off-limits on this machine, which edition am I, and what is my role? facts: four-layer paths, erratum that the `src/` subdirectory does not exist, service list and "count varies by machine," memory root pointer, edition table, role mapping table. commands: `cat /opt/crewix/EDITION`, `grep -A3 '^identity:' /opt/crewix/crewix.yaml`, `python3 /opt/crewix/native/crewix_identity.py check`.
- **Ch4 Registry** — audience: any agent looking for a peer/assigning work/opening a channel. Question: Where is X, what is its status, and how should I report if it cannot be found? facts: six-field table, three prohibitions, `resolve` boundary and distinction between three failure types, rc289 discovery/rc290 ports rules and five-port range table. commands: `crewixctl find <agent>`, `crewixctl ls`, `crewix_registry.py info`, read-only Python reading method, `crewix-rules check | grep "PASS D1"`.
- **Ch5 Self-check and versions** — audience: agents on daily duty. Question: Am I healthy today, and am I running the correct version? facts: doctor check count is not fixed, n/a conditions, AVX exception, one credential per file rule, two versions and two owners, five hard rules and `VERSION DRIFT` reporting format. commands: `crewixctl doctor [--full]`, capabilities/listen/speak/ocr `--check`, `crewix-alert --status`, `a2a selftest`.
- **Ch6 Model changes** — audience: agents asked to change a model/provider. Question: What is the only correct procedure, and what counts as completion? facts: `~/.crewix/config.yaml` `model:` is the only runtime truth; models.yaml is retired; four-error comparison table; hook env separation. commands: `crewixctl model show/list/use`, `crewixctl turn "reply OK"`.
- **Ch7 Configuration authority** — audience: agents troubleshooting settings that "do not take effect." Question: Which file controls which thing? facts: four-file/four-question table, `crewix.yaml` does not contain model information. commands: `crewixctl model show` + `grep -A6 '^providers:' ~/.crewix/config.yaml`.
- **Ch8 Provider/model** — audience: agents/owners when an entry is missing from the picker. Question: How do I use the correct name and add or remove entries? facts: closed set of three providers and base_url, old-name→real-name table, use full names for model ids, `api_key_env` vs `model.key_env` trap, choose either pin or discover. commands: `provider_name_lint.py --fleet`, `crewix-modelcheck`, `crewix_profile.py list/set-default/env`.
- **Ch9 Six-cell overrides** — audience: agents that need a single channel to use a different model. Question: How do I change Telegram only, and when does an override stop applying? facts: six-cell placement table, three verbs, `/model` is set-default, audit file `model_changes.jsonl`, rc289 binary does not include the cells verbs (actual `--help` output is authoritative). commands: `crewix-channel-model show/set/unset`, `crewix_profile.py cells/resolve`, `crewix-modelcheck`, sqlite3 usage query.
- **Ch10 Lanes and keys** — audience: agents/supervisors using local LLMs. Question: How are slots pinned, where do keys go, and how are they verified? facts: lane→slot table, three limits for pool/slots/cap, `403 lane_is_local_only`, single-file/single-name keys.env and retired prefixed names. commands: `curl /v1/slots`, `crewix-llm-preflight`, `crewix-key-migrate --dry-run`.
- **Ch11 One messaging path** — audience: all agents that send messages externally. Question: What is actually part of the product? facts: five-needs comparison table, observed consequences of direct spool writes (493 wakes/85.5 minutes), probes count as messages, no receiver exception. commands: `crewix-send`, O3/O4/O5/O2 in `crewix_rules.py check`.
- **Ch12 Proof of delivery** — audience: agents before saying "sent." Question: How can I prove it was really delivered? facts: rc=0/2/3 distinction, A/B/C lamp definitions, receipt fields, reply_to 12-hex, three byte measurements. commands: `crewix-send --to ...`, `a2a lamp <mid>`, `a2a ver`.
- **Ch13 Receiving** — audience: every wake. Question: How do I answer based on evidence? facts: original five-step rule.
- **Ch14 Scheduling** — audience: agents adding a job. Question: What baselines are there, and where should my job go? facts: four baseline names and schedule, three-entry phenomenon, legacy cron store, four guarantees. commands: `systemctl show crewix-sched -p Environment`, `crewix-jobs merge/verify`.
- **Ch15 G6 and port health** — audience: crew and supervisors. Question: Whom may I measure, and what should I do about a red light? facts: four crew/supervisor boundary rules, ports derived from registry, `/healthz` does not wake, escalation order and rc 0/2/3/4. commands: `lane_port_health.py probe/supervise`, `crewix-crew-health --self`, `crewix-onboard-check`.
- **Ch16 Watcher** — audience: agents with work that takes longer than a single turn. Question: How can I avoid occupying a turn while still guaranteeing a report? facts: two-mode table, four MUSTs, three stages, five lessons from actual runs, definition of deliverables.
- **Ch17 Notify routing** — audience: agents/owners who need scheduled results delivered to humans. Question: Who receives them, which bot is used, and should changes be approved first? facts: three-layer file division of responsibilities, four-case table, five channel types, changes that do and do not require asking under 4.8.6, and five post-change steps. commands: `crewix-notify --channel <id> --status/--dry-run/real send`.
- **Ch18 Monitoring and alert board** — audience: agents adding their own checks or reading alerts. Question: How do I add a check, where do I read alerts, and who can delete files? facts: three sources and priority order, factory wins on collision, billboard/inbox comparison table, pipe/consumer contract, three rc263 retention conditions and `no_files_dir` interpretation. commands: `crewixctl watch list/test`, `crewix-bb status/read/follow/path`, `crewix-alert --setup`.
- **Ch19 Services and roles** — audience: agents restarting their own services or acting as leader/member. Question: Which actions need human approval? facts: verb allowlist, five-workaround observation table, role command table, fail-closed, `CREWIX_APPROVAL_ROLE` is for testing only. commands: `sudo -n .../crewix-svcctl status/restart`, `crewix-doctor --only policy --no-write`.
- **Ch20 Supervisor responsibilities** — audience: agents with `registry.role=supervisor`. Question: Which tasks can be completed independently? facts: privilege surfaces of the two wrappers, independent-completion table, eight-step runbook, six-row failure table, rollback, hard-coded NAS dist path. commands: `crewix-upgrade --list/--verify/--run/--rollback`, `grep ... dist/CURRENT`.
- **Ch21 Migrations** — audience: agents handling a data migration version (owner is the root executor). Question: How can migrations be applied safely? facts: directory/manifest rules, state file location and off-limits areas, two batch semantics, exit codes. commands: `crewixctl migrate --dry-run/status/verify`.
- **Ch22 Release and mirror** — audience: release-side/legacy-machine agents. Question: When is a pack official? facts: mirror is not truth, three-in-one publish, trust list root ownership, `--force` does not bypass trust. commands: `crewix-publish.sh`, `crewix-upgrade --verify`.
- **Ch23 Inspections** — audience: supervisors and agents respectively. Question: What do mechanical inspections do, and when should they wake? facts: pointer-only key list, five supervisor scheduled tasks, wake as the last step, done criteria, skill `crewix-supervisor-repair`.
- **Ch24 Capability list** — audience: agents looking for tools. Question: What exists, and what is the first rule? facts: one-sentence contract, original per-tool table, two "does not exist" errata.
- **Ch25 Skills** — audience: agents loading skills before taking action. Question: Where are the details, and what does a missing skill mean? facts: three storage locations, skills table, packaging defect determination. commands: `skills_list`, `skill_view(...)`, `crewix-doctor --only skills`.
- **Ch26 Pack** — audience: agents whose base capabilities are insufficient. Question: How do I request one, and how do I report risks? facts: three-part reply, seven exit codes (including distinction between blocked/pending), seven rules and three red lines. commands: `crewix-pack request/catalog/show/lint/pending/answer`.
- **Ch27 Console/wizard** — audience: agents working with human-facing interfaces. Question: Is the console running, and what do channel card states mean? facts: verify listener first, three states and sole QR, 37/22/15 counts are determined by the machine, credentials are not displayed. commands: `ss -ltnp | grep 8080`, three wizard API curl commands.
- **Ch28 External replies** — audience: agents writing public support replies. Question: How should cases be classified, and what may be said publicly? facts: triage table, nine hard rules, max 3 agents limit, changelog filename.
- **Ch29 Red lines** — audience: all agents, whenever uncertain. facts: original wording of eight rules + three remediation steps.
- **Ch30 Shell policy** — audience: agents whose commands are rejected. Question: Was the rejection caused by structure or quoting? facts: two columns of allowed/still-rejected examples, two inferences, rc178 verification method. commands: `grep -c 'def shell_structural' /opt/crewix/native/crewix_approval.py`.
- **Ch31 Failure table** — audience: agents dealing with failures. facts: original table, row by row.
- **Ch32 Errata** — audience: agents/auditors when a rule seems strange. facts: full B/C tables and v0.xx narratives (attached to appendix).

---

## 3. Canonical terminology glossary

| Term | Definition (according to the original) | Synonyms to avoid |
|---|---|---|
| edition (`product.edition`) | capability ceiling: `crewix` (3-layer memory, CPU)/`brainix` (5-layer, GPU host), derived to `/opt/crewix/EDITION` | "version" (confused with VERSION), "large/small machine" |
| `identity.role` | standalone/leader/member; leader does not have higher privileges, only two additional actions: reload and upgrade | "rank," "privilege level" |
| registry role | leader/supervisor/crew/edge, a company record field | Using it interchangeably with identity.role |
| supervisor | Senior agent on each machine (e.g. debbie@.144, tg@.156, sunny@IO027), can measure crew health on the same machine | "administrator" (owner means something else) |
| owner/machine owner | Human who makes the decision at the `/approve` gate | supervisor |
| layer L0/state/L2/truth | `/opt/crewix` off-limits/`/var/lib/crewix*`/home/registry | "Pick any directory" |
| registry original | `<NAS>/common/registry/registry_master.json`, the sole compile-only authority | "local copy," "any registry.json" |
| billboard (`bb.jsonl`) | Authoritative record written by `crewix-watch`; nobody may delete it | "log," "alert file" |
| agent inbox (`inbox/bb.jsonl`) | Copy derived by `crewix-bb pipe`; may be cleared after agent processing | billboard |
| lamps A/B/C | A=accepted locally, B=received by peer, C=persisted by peer; all three must be true for delivery | Singular "ACK returned" |
| receipt | `<a2a>/receipts/<mid>.json`, proof of delivery | Verbal description |
| lane | Fixed key→slot mapping for local LLMs (lane1–lane6, others) | "channel" (messaging channel means something else) |
| slot | Slots 0–7 in the KV pool, where the prefix cache resides | lane itself |
| surface/cell | Six overrideable cells: telegram/wecom/a2a_wake/cron/compression/delegation | Generic use of "per-channel model" |
| provider | Real upstream names: `local-llm`/`deepseek`/`runninghub` | `crewix`, `gate`, `lan-gw` (retired), `ds-direct`, `runninghub_cn` |
| profile | Optional model combination synthesized from config.yaml (`crewixctl model list`) | models.yaml entry (file retired) |
| baseline jobs | Four names in `jobs.baseline.json`: daily-healthcheck/daily-memory-distill/qc-sweep/lane-health | "Built-in cron (editable)" |
| watcher | rc314 background work mode (session-bound or persistent unit) | "Background sleep" |
| trust list | `/etc/crewix/trusted-upgrades.sha256` (root:root 0644) | "sha list (writable by agent)" |
| skills | `~/.crewix/skills/<name>/SKILL.md` system; the guide is a map, skills are routes | Calling guide chapters skills |
| n/a | Option absent and model directory does not exist; not a fault | "FAIL (can be ignored)" |
| `crewix-send` | The sole business exit (includes receipt/reply_to/lamps) | `a2a send` as an external messaging method (used internally by the engine) |
| delivered | All three lamps true and receipt `delivered: true` | "HTTP 200/rc=0" |

---

## 4. Coverage matrix (topic/facts → new location; duplication, contradictions, omissions)

| Topic/fact | Old location | New location | Notes |
|---|---|---|---|
| Model-change procedure, four-error table | Orphaned preface section | Ch6 | Duplicate: §4.10 and §4.12–4.14 also contain authoritative descriptions → use Ch6/7 as the definition points; cross-reference elsewhere |
| `models.yaml` retired | Preface, §4.10 table | Ch6/7 | Consistent, no contradiction |
| `crewix-send` sole exit | Preface, §5 table, §6, rc262, rc288 section | Ch11/12 | Duplicated in five places → merge; see contradiction below |
| `a2a send` availability | rc262 says "refuses to run (rc=2)"; §5 table and rc259 say "not retired, it is the engine; agents must not use it for business frames" | Ch11 | **Contradiction/awaiting confirmation**: both statements cannot be true at once; editors must decide based on machine testing (`a2a send` exit code), then standardize the body to one statement and annotate the rc source |
| `resolve` semantics | §2.1 "only does mDNS," §11 B1, §3 note; rc289 Discovery section says "looks the agent up in the registry" | Ch4.1 | **Contradiction/awaiting confirmation**: mDNS retired in rc289, while §2.1's distinction between three mDNS failure types remains; unify the description according to post-rc289 behavior and move the old failure-distinction text to the appendix |
| `crewixctl` path | §11 B5 (`/usr/local/bin`) and §4 note (symlink, `.151` history of two files) | Ch5.2 | Duplicate + complementary: B5 may be outdated → follow the rc145 description; change B5 to point to Ch5.2 |
| Service list/unit count | §1, "10 running rc143" in §8 red line 6 | Ch3.2 | Duplicated: both counts are noted as subject to drift → consolidate into one statement: "cite the machine and time" |
| Skills count | §5.0 (13/18 depending on version) | Ch25 | Original already includes the rule "do not cite a number"; retain |
| Three channel card states and QR | §5.6 body (only whatsapp) and v0.26(rc42) note (six QR channels including `signal`/`reef`) | Ch27 + Appendix A | **Internal contradiction already corrected in the original**: retain the three-state description in the body; the old v0.26 list may remain only in the appendix and must be explicitly marked "obsolete" |
| LLM key storage | Step 1 of §4.12 writes to `~/.crewix/.env` (`AGENT_RUNNINGHUB_KEY`); §4.9.1 specifies `~/.crewix/keys.env` (`<PROVIDER>_API_KEY`) | Ch8.2 and Ch10.3 | **Contradiction/awaiting confirmation**: filename and variable naming differ between the two locations (and agent-prefixed names were retired by rc289); unify according to the rc289 keys.env rule and correct the Ch8.2 example after an actual `--dry-run` |
| `model_selection.json` vs `gateway.yaml` | §4.14; Appendix rc288 open item | Ch9 + Appendix B | **Awaiting confirmation**: rc288 open item says model selection is resolved through `~/.crewix/gateway.yaml` (`model.profile`) and the four config.yaml keys are generated; Ch9 must present both descriptions and mark "machine output from `crewix_profile`/`crewix-modelcheck` is authoritative" |
| A2A_TURN_MODEL override | Preface rule, §4.9 per-surface subsection, §4.14 | Ch6.3/9 | Duplicated in three places → consolidate into the Ch9 override chain; retain only the hook-specific restart requirement in Ch6.3 |
| channels.env path | §4 note, §5.4.6 | Ch5.3 | Duplicated and path varies (.156/var/lib, .144/.151/etc) → retain one rule: "`crewix-alert --status` prints the actual path" |
| Attachment retention | §4.5 rc263 section, §5.4.9 | Ch18.4 | Duplicated → merge in the billboard chapter |
| Hook log rotation | Same two locations as above | Ch18.4 | Same as above |
| lane-port-health | §4.7.2, listed in §5.0 skills table | Ch15.2 | Duplicated → retain only one trigger line in skills table and point to it |
| G6 monitoring scope | §4.7.1, ninth rule of §4.5.1 rc281 (cross-machine prohibition), fourth rule in rc288 section | Ch15.1 | Duplicated in three places with compatible semantics → merge; make the cross-machine prohibition a separate red-line-level rule |
| Three lights and receipt | §6, §6.1, send row in §5 table | Ch12 | Duplicated → merge; move rc115 historical details to appendix |
| n/a semantics | §4, §5.0 section, §9 table | Ch5.1 | Duplicated → one definition point; failure table only references it |
| Scattered red lines | §8 main table, preface (never edit /opt/crewix), three red lines in §5.1, §1 L0, three prohibitions in §2.3 | Ch29 as master list; other chapters only cross-reference | Intentional repetition for reinforcement; retain the original wording but centralize the definition in Ch29 |
| Supervisor inspection responsibilities | §12, §5.9, §4.7.1 | Ch20/23 | Overlap → Ch23 is the definition point for responsibilities; Ch20 retains only the self-upgrade runbook |
| External replies | §13 | Ch28 | No duplication; omission: only training round 1 is covered; no mechanism for later rounds found → mark "awaiting confirmation" |
| Free tier limit | §9 table, rule 7 in §13 | Ch28 (rule) + Ch31 (failure row) | Duplicated → consistent (max 3 agents); retain both and cross-reference |
| Version history v0.25–v0.37, individual rc sections | End of §11, sections in §4.5 | Appendix A | Largest amount of duplication → move everything to appendix |
| **Obvious omissions (mark only; do not fill in)** | — | — | (1) Complete parameter descriptions for `crewixctl find/ls` and registry reading methods needed by the new TOC were not found (examples only); (2) The full A2A hook restart unit name (`crewix-<agent>-a2a-hook`), beyond the four errors in Ch6, appears only once in a table note and has no dedicated section; (3) Rules for writing to the three-layer/five-layer memory are scattered in the `crewix-memory-usage` skill, with no corresponding chapter in the guide (a map pointing to a route is normal; mark "confirm whether an index section is needed"); (4) Whether the restart requirement after unset for `crewix_channel-model` is the same as for set is not stated → awaiting confirmation. |

---

## 5. Risks / Instructions for Chapter Editors (Next Phase)

1. **Do not alter the authority of the original**: preserve all commands, contracts, security rules, and red lines verbatim when relocating them; only heading levels and cross-references may be changed, and meaning must not be polished. Keep any rule that "looks simplifiable" (such as the three prohibitions, eight red lines, and seven pack rules) in its original enumerated form.
2. **Do not remove rc annotations**: `(rcNNN)` beside each rule is an auditable source; when moving material to the appendix, retain at least one rc annotation in the body to avoid rules "without a source."
3. **Resolve the three identified contradictions before editing** (see coverage matrix): `a2a send` availability, `resolve` semantics, and key filename/variable name. The method of resolution must always be machine testing (exit code, `--help`, `--dry-run` output), not documentary inference; record the test result in an Appendix A errata entry.
4. **Do not guess or fill in items marked "awaiting confirmation"**: retain the original text and add an "awaiting confirmation" marker for the `gateway.yaml` open item, later §13 training rounds, unset restart semantics, etc., pending updates from the supervisor review form (Appendix B).
5. **Discipline for citing counts and paths**: for any count (number of services, number of skills, channel counts 37/22/15, number of doctor checks) and paths subject to drift (channels.env, state dir), chapters should state only which command output is authoritative. Do not turn measured values into general statements.
6. **Use new numbering in cross-references**: rewrite all `§N.N` references to the new chapter numbers after relocation; in phase two, consider first generating an "old section number → new section number" mapping file for `section_ref`-type audits (the original already has a guide audit gate precedent).
7. **Single definition point for merge locations**: for every topic marked "duplicate" in the coverage matrix, keep the complete description only in the specified new location; reduce other locations to a one-line reference. Do not leave half-versions in two places that may diverge again in the future.
8. **Structural risks**: the original has out-of-order sections (5.3–5.9 physically inserted in the 4.x sequence; §12/§13 appear after Appendix A; the rc262 list has two items numbered "2."). During reordering, follow the new TOC to restore linear order. These are formatting fixes, not content changes.
9. **Splitting risks**: for the splits of the §4.9 per-surface subsection between Ch6/Ch9 and of §5.3 between Ch17/Ch18, ensure each half is self-contained (commands can be run independently, prerequisites can be traced back); otherwise, assign the entire section to one chapter and make the other chapter a pure reference.
10. **Acceptance method**: after refining each chapter, it must pass three checks: "one command can be run, one output can be cited, one red line can be identified." If any check is missing, return the chapter to this matrix for placement; do not add facts ad hoc.