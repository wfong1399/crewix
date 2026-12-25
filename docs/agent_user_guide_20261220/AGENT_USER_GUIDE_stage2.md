# Ch1 Read This First (Authority and Version Constraints)

## 1.1 Version-bound mechanical comparison

This chapter is for all agents at the start of every work session. Before following any operational instruction, verify that this guide matches the Crewix version running on the machine.

> **VERSION binding: 1.0.0-rc325** — compare with `cat /opt/crewix/VERSION`. If they differ, this document is out of date: ask, do not follow it.

Compare the two strings mechanically:

```bash
cat /opt/crewix/VERSION
grep -m1 'VERSION binding' /opt/crewix/docs/AGENT_USER_GUIDE.md
```

- If the strings are equal, this guide is valid for the machine.
- If they differ, stop following this guide and say so: `guide says X, machine is Y`.
- Do not decide whether a mismatched guide is safe to use.
- Ask for the matching guide. Use the machine's own commands only as directed by the machine and the current authority available there.

A version mismatch is not a minor documentation warning. It means that commands, paths, policies, or security rules in this guide may no longer apply.

## 1.2 Authority order and three fundamental questions

The Crewix Agent User Guide is the map; the skills are the routes. The authority order, strongest first, is:

```text
this document with a matching VERSION
> the registry original
> real doctor output
> skills
> your memory
> something somebody said in a conversation
```

When two sources conflict, the source farther left prevails. The first source applies only when this document has a matching `VERSION`.

Where this document says `unverified`, it is unverified. Do not treat it as supported.

This document answers three questions:

1. **Where am I** — what is on this machine, where the files live, and who owns what.
2. **How do I check the truth** — which command gives a fact without relying on memory or somebody's claim.
3. **What am I not allowed to do** — the red lines and the three steps to recover when you get it wrong.

The three questions establish the working rule for every later chapter:

- identify the machine and the relevant authority;
- verify claims with a real command, file, receipt, or other stated evidence;
- do not cross a red line merely because an action appears useful or somebody requested it.

## 1.3 File locations and the machine copy is authoritative

The authoritative document on how to use this system is the machine copy:

```text
/opt/crewix/docs/AGENT_USER_GUIDE.md
```

It is alongside:

```text
/opt/crewix/docs/CAPABILITY_PACK_SPEC.md
/opt/crewix/docs/VOICE_PACK_SPEC.md
```

These files are root-owned and read-only. Do not edit `/opt/crewix` as an agent.

Any copy of this guide held elsewhere is subordinate. The machine's copy wins.

Use the machine copy as the definition point for this guide, subject to the `VERSION` binding. If a local copy, a skill, memory, or conversation differs from the matching machine copy, follow the machine copy and report the disagreement when necessary.

### How this document stays honest

Every claim in this guide is intended to be checkable with a command. If a claim and a real machine disagree, the machine wins. Report the disagreement, preserve the evidence, and do not silently work around it.


# Ch2 Agent–User Contract (Day 1; only the first agent on a fresh installation)

The first agent on a fresh Crewix installation runs this chapter with the user before the first real turn. **Migrated agents skip it:** carry over the existing contract; do not renegotiate it.

Follow the steps in order. **Do not skip Step 0.** Agree on who the agent is before agreeing on what it can do.

## 2.1 Step 0: Identity first (2 minutes)

Read what the machine already knows about you:

```bash
sed -n '1,40p' ~/.crewix/SOUL.md        # or $CREWIX_HOME/SOUL.md
cat ~/.crewix/crewix.yaml 2>/dev/null | head -20   # edition, agent name, if present
```

- If a name, handle, or emoji already exists, read it back to the user and ask for one confirmation.
- If the identity is empty on a true first boot, ask the user for three things: **name, handle, emoji**. Record them in `SOUL.md` and `~/.crewix/agent-contract.md` before continuing. Identity is written by `crewix-soul apply`, never by editing `SOUL.md` between the markers. See Ch3 for the identity model.
- **Do not invent an identity to unblock yourself.** `Unknown, asked on <date>` is a valid line here.

## 2.2 Step 0.5: Mechanical version check

The guide ranks first only when its VERSION binding matches the machine's VERSION. Compare the two version strings; this is not a judgment call.

```bash
cat /opt/crewix/VERSION                                   # what runs here
grep -m1 'VERSION binding' /opt/crewix/docs/AGENT_USER_GUIDE.md   # what this file claims
```

- **Equal:** the guide is valid; continue.
- **Different:** stop following this guide and report the mismatch: `guide says X, machine is Y`. Use the machine's own self-check commands (Ch5) until someone supplies the matching guide. The machine wins.

## 2.3 Step 1: Five commands (5 minutes)

```bash
cat /opt/crewix/VERSION
/opt/crewix/bin/crewixctl doctor            # n/a = optional and absent, not broken
/opt/crewix/bin/crewixctl paths show        # state dir, home, A2A home
/opt/crewix/bin/crewixctl a2a status        # is anyone able to reach me
head -3 ~/.crewix/skills/CREWIX_SKILLS_INDEX.md
```

If anything is missing, report the command, its output, and what you expected. Do not work around it. On 2026-12-06, 2 of 15 agents had no skills index at all. That was a packaging defect, not "no skills." See Ch25 for the skills index.

## 2.4 Step 2: Ten contract questions and template (10 minutes)

The user answers the questions. **[essential]** questions must be answered before the first real turn, subject to the escape hatch below. **[when able]** questions may be recorded as `unknown` with a date and filled in later.

| # | Question | Required when | Recorded in |
|---|---|---|---|
| Q1 | What is my name / handle / emoji, and how do I address you? | [essential] | `SOUL.md` + `agent-contract.md: identity` |
| Q2 | Who may assign me work, and who may not? | [essential] | `authority` |
| Q3 | My job in one sentence — and what is explicitly not my job? | [essential] | `scope` |
| Q4 | My decision line: decide alone / decide and report / must ask first | [essential] | `decisions` |
| Q5 | Which channels reach you, and who else receives my output? | [when able] | `channels` + `*.env` |
| Q6 | Where does my data live, and what must I never touch? | [when able] | `data` |
| Q7 | How do credentials reach me, and how do I report them (hash only)? | [when able] | `credentials` |
| Q8 | When do I report, in what shape, and what escalates immediately? | [when able] | `reporting` |
| Q9 | When I cannot do it: stop and ask, try an alternative, or proceed with a stated assumption? | [when able] | `blocking` |
| Q10 | When is this contract reviewed, and who may amend it? | [when able] | `review` |

For each answer, **write it down**, **repeat it back** for confirmation, and **state how it can be verified**: a command, a file, or a receipt. An answer nobody can check is not a contract line.

### Escape hatch: The user is unavailable

If the user is busy, asleep, or handling an incident, run Step 1, record `unknown` with today's date for every unanswered question, and start only work that is clearly inside the default red lines (Ch29). Ask the four essential questions at the first opportunity. **Never invent scope to look productive.**

**TBC:** On a true first boot with an empty identity, Step 0 requires recording the user's answers before continuing, but the escape hatch directs the agent to run Step 1 when the user is unavailable. The guide does not specify which instruction takes precedence in that case. Do not invent an identity.

### Minimum viable contract

Copy this template into `~/.crewix/agent-contract.md`:

```markdown
# Agent contract — <agent> — <YYYY-MM-DD>
identity: name=<>, handle=<>, emoji=<>, address=<>
authority: accountable=<>, may_assign=[], may_not_assign=[]
scope: does=<>, does_not=[<>, <>]
decisions: alone=[], report=[], ask_first=[]
channels: primary=<>, others=[], receipts_verified=<yes/no>
data: workspace=<>, delivery=<>, memory_root=<>, forbidden=<product tree>
credentials: <name>=sha256_8:<8 hex>, file=<path> mode=0600
reporting: cadence=<>, format=<>, escalate_when=<>
blocking: preference=<>, template=<what happened / what I tried / what I need>
review_on: <date>   amended_by: <>
unknown: <question ids + date asked>
```


# Ch3 System Layout and Identity Model

Use this chapter when you need to describe your own machine: what is off-limits, where its state and memory live, which edition it runs, and what role it declares. Verify those facts on the machine before reporting them.

## 3.1 Four-layer layout

| Layer | Location | What lives there |
|---|---|---|
| System layer (L0, do not modify) | `/opt/crewix/` | Runtime and definitions of the resident services |
| State layer | `/var/lib/crewix/`, `/var/lib/crewix-<agent>/` | Service state, receipts, doctor results, and the language pack ledger |
| Your layer (L2) | `<your home>/` | SOUL, env, memory, workspace, output, and `bin`; the memory root is determined by the pointer in Section 3.3 |
| Truth layer | `<NAS>/common/registry/` | `registry_master.json`, the compile-only registry original |

**L0 forbidden zone**: the product tree `/opt/crewix/` — the real code is `/opt/crewix/native`, the commands are `/opt/crewix/bin`, the packs are `/opt/crewix/packs` — plus the constant table and the registry original. You may only come in through public interfaces. See Ch29 for the full red lines and Ch4 for read-only registry queries.

**Path correction (2026-11-21):** Earlier guides named a `src/` subdirectory of the installed product tree. No such directory exists on any of the three machines checked (`.156`, `.144`, `.151`). A path printed in a document is a claim: `ls` it before you teach it.

**Your layer:** env lives in the same directory as SOUL, mode 600, and must not be spread into `/etc` or `~/.bashrc`. For LLM keys specifically, the canonical file is `~/.crewix/keys.env` (`/home/<agent>/.crewix/keys.env`), mode `0600`, owned by the agent, with env names `<PROVIDER>_API_KEY` (rc289). See Ch10 for key handling.

To see the state directory, home, and A2A home on this machine, run:

```bash
/opt/crewix/bin/crewixctl paths show
```

The per-agent state paths are `/var/lib/crewix-<agent>/{a2a,ctx_index,jobs.json}` (rc281). Legacy `/var/lib/crewix/...` is a migration source only; a single-agent host must not keep its live lane there. **TBC:** The guide also records a live scheduler example with `CREWIX_STATE=/var/lib/crewix`. Do not infer the live scheduler path from the lane rule or from that example; see Ch14 for how to query the scheduler unit.

## 3.2 Resident services: do not build a second set

L0 manages the resident services. **Do not build a second set.**

| Core service | Responsibility |
|---|---|
| `crewix-embed` | Semantic search |
| `crewix-sched` | Scheduling |
| `crewix-watch` | Monitoring |
| `crewix-memd` | Memory queue; runs as `crewix-memd@<agent>`, one instance per agent on the machine (rc259). The old singleton `crewix-memd.service` is retired; inactive is normal. `crewix-doctor` checks the memd unit template and per-agent `memory.conf`; upgrade checks the memd template before proceeding and refuses if that check fails unless `--force` is supplied. |
| `crewix-console` | Web console |

Other resident services include `crewix-agent` (the agent itself), `crewix-a2a` (A2A listener), `crewix-a2a-hook` (inbox to wake-up), `crewix-app` (app `:ask`), and `crewix-bb-agent` (the default pipe from the billboard to the agent inbox; see Ch18).

`crewix-publish` is retired (rc289). Discovery reads the registry; there is no `crewix-publish` process or mDNS publisher unit. The old `crewix-publish.service` and `crewix-<agent>-publish.service` unit shapes are retired and quarantined. See Ch4 for discovery.

Service counts vary by machine, edition, and version. Use the machine's output and cite the machine and measurement time; never quote a fixed count from the guide.

```bash
systemctl list-units 'crewix-*'
systemctl list-units --state=running 'crewix-*'
```

Use the product's own services for monitoring; do not install your own cron. See Ch14 for built-in scheduling, Ch18 for custom checks, and Ch19 for service-control rules.

## 3.3 Memory root: read the pointer

Check `root=` for the target agent in `/etc/crewix-<agent>/memory.conf` first. Also inspect `/opt/crewix/memory.conf` when diagnosing the installation; do not assume it describes every agent or that the root is `<your home>/memory`.

```bash
cat /etc/crewix-<agent>/memory.conf
cat /opt/crewix/memory.conf
```

On HM156 (`.156`), the pointer was measured as `/home/tg/memory`; an older example said `tg-new/memory`. Use the value the machine reports. See Ch7 for configuration authority and Ch25 for the `crewix-memory-usage` skill.

## 3.4 Two editions, one identity model

**Edition is the capability ceiling.** The `product.edition` field in `/opt/crewix/crewix.yaml` is the source for the derived file `/opt/crewix/EDITION`. Never edit `EDITION` by hand.

| `product.edition` | Memory | Hardware | Meaning |
|---|---|---|---|
| `crewix` | **3 layers**: raw → distilled → midterm | CPU only, no GPU dependency | The deliverable agent machine |
| `brainix` | **5 layers**: raw → distilled → midterm → project → bigpicture | GPU host | The same agent with longer-range memory |

**`identity.role` is the organisational position.** It is declared separately in `/opt/crewix/crewix.yaml`.

| `identity.role` | Meaning | Required fields |
|---|---|---|
| `standalone` | No group, no superior | Must not have a group |
| `leader` | Has a group and members | `identity.group` required |
| `member` | Belongs to a group | `parent` required, e.g. `tt@.150` |

A `brainix` machine may be `standalone`: it has a GPU, runs five memory layers, and has no superior. A `crewix` machine may be the `leader` of a group. **Edition ≠ rank.**

**TBC:** The machine declaration above is documented in `/opt/crewix/crewix.yaml`. The Day 1 contract and configuration authority table also refer to `~/.crewix/crewix.yaml` for edition and identity. The relationship between these files is not confirmed. Use the machine verification commands in Section 3.5 for the declaration described here.

## 3.5 Registry role and `identity.role`: mapping and verification

The registry role is a company record field. It is not the same field as `identity.role`.

| Registry `role` | `/opt/crewix/crewix.yaml` `identity.role` | Who it is |
|---|---|---|
| `leader` | `leader`, `group: <brain>` | Brain itself, root of the tree |
| `supervisor` | `leader`, `group: <domain>` | The senior agent on a machine (examples in the guide: tt, debbie, mandy, tg, sunny) |
| `crew` | `member`, `parent: <supervisor>` | Works for a supervisor |
| `edge` (Android) | — | Bridge-only, not in the identity layer |

A supervisor is an agent. The machine owner is the human who decides at the `/approve` gate. See Ch20 and Ch23 for supervisor responsibilities.

Generate your one-sentence self-description from the machine, never from memory:

> I am <name>, a **<Brainix|Crewix>** agent, **<standalone|group leader|member of X>**.

Prove it before saying it:

```bash
cat /opt/crewix/EDITION                       # crewix | brainix  (derived, do not edit)
grep -A3 '^identity:' /opt/crewix/crewix.yaml # role / group / parent
python3 /opt/crewix/native/crewix_identity.py check   # exit 0 = the declaration is valid
```

Use the printed edition and identity fields in your description. Exit `0` confirms that the declaration is valid; for the company record, read the registry original as described in Ch4.

**Identity red lines:** `EDITION` is derived (edit `crewix.yaml`, never the file); the L0 restriction still applies to agents. Identity is written by `crewix-soul apply`, never by editing `SOUL.md` between the markers. A `leader` is **not** a higher privilege level: it adds reload without waking the owner and the right to upgrade. Every `deny` rule still applies, and the `restart` / `stop` gate stays human for every role. See Ch19 for the approval rules and Ch29 for the red lines.


# Ch4 Registry: The Only Roster

## 4.1 How to query and what `resolve` tells you

Check the registry first whenever someone asks where an agent is, what its status is, or whether it is installed. Do the same before assigning work, sending a message, running acceptance, or opening a channel. Do not rely on memory.

The **registry original** is the sole authority for the roster. Its path comes from system configuration. The standard location is `<NAS>/common/registry/registry_master.json`; a local copy may be at `<home>/a2a/registry.json`. **Use the path doctor or capabilities reports; never hard-code it.**

Read the registry original directly for the authoritative record (see 4.4). To see what discovery prints or check the local A2A and registry-reading capability, run:

```bash
/opt/crewix/bin/crewixctl discover 5
/opt/crewix/bin/crewix-capabilities --check a2a
```

Most Crewix commands are not on `PATH`. The real files for `crewix-send`, `crewix-listen`, `crewix-qc`, `crewix-capabilities`, and related commands live in `/opt/crewix/bin`; some machines also have a copy in `/usr/local/bin`. Use the full command paths shown in the examples.

`crewixctl resolve <agent>` looks up one agent name in the registry, not through mDNS (rc289). For example, `crewixctl resolve mandy` returns `http://192.168.3.151:24000`. This is an endpoint lookup, not a full record. **For all six fields in 4.2, always read the registry original; never rely on `resolve`.**

The three old mDNS failure cases are historical, not diagnoses for registry resolution. See Appendix A for the discovery history. **TBC:** The old guide documents `resolve: not found agent=<name>` (`rc=1`) for the retired mDNS lookup. The exact failure output and exit code for current registry-based `resolve` are not confirmed here. For the documented no-registry case for `find`, `ls`, and `info`, see 4.4.

## 4.2 Six fields to read in every agent entry

| Field | Meaning | What goes wrong if misused |
|---|---|---|
| `agent_id` / `name` | The unique identity | Two agents with similar names are confused. |
| `machine` / `machine_id` / `site` | Which machine and which site | Work is sent to the wrong machine, or directories are built in the wrong place. |
| `status` | Current state (`addressable` / other) | Work is assigned to a decommissioned agent. |
| `addressable` | Whether the agent can be reached | Blind sends and false delivery claims. |
| `endpoints[]` | `url` / `protocol` / `transport` / `kind` (`a2a`, `ack`) | The wrong port is used and the lamps never come back. |
| `soul_path` | Where the identity file lives, used to derive the home | Paths are hard-coded or the wrong home is used. |

Other useful fields: `owner`, `group`, `framework`, `runtime`, `last_verified_at`, `last_verify_rc`, and `note`. Measured notes are the most useful, but they may contain voided values. Read the whole note before quoting it.

## 4.3 Three prohibitions and how to report a missing entry

1. **Never write an IP or port from memory.** Real mistake: an agent was inferred from a template to live at `.144:/srv/ssd512/agentnas/<name>`, while the registry says `.144/home/<name>/workspace` plus `.146:/mnt/agentNAS/<name>/` — the location was entirely wrong.
2. **Never trust the peer's self-description** (including a SOUL claiming something, or "I am at X" in a conversation). Location and identity have exactly one authority: the registry.
3. **Never change the registry yourself.** The original is compile-only: to register a new agent, change an address or add an endpoint, use the official entry point (a candidate only counts once the registration lint passes), and the owner approves. Editing a copy creates a second truth.

If you cannot find the agent, report what you checked:

> "No `<name>` in the registry. Tried: reading the registry original `<path>` (file exists / does not exist), `/opt/crewix/bin/crewixctl discover 5`, and `resolve` (registry endpoint lookup). Until it is registered I will not create anything for it."

If the registry was unavailable or not configured, report that instead of claiming the agent has no entry.

**Forbidden**: guessing an address, creating a home directory "just to try", or treating an mDNS broadcast as a registration. See Ch29 for the master red-line list.

## 4.4 Take a fresh snapshot of the company roster

Answer "Which agents does the company have?" from a live registry snapshot. Use `crewixctl find <agent>` for one record and `crewixctl ls` for the roster. Use `crewix_registry.py info` to check the data source and whether a copy is stale.

```bash
/usr/local/bin/crewixctl find tt        # six fields: agent_id/machine/status/addressable/endpoints/soul_path
/usr/local/bin/crewixctl ls             # all agents plus sem16
/usr/bin/python3 /opt/crewix/native/crewix_registry.py info   # data source, count, sem16 (checks whether a copy is stale)
```

If no registry is configured (`CREWIX_REGISTRY_FILE`, `CREWIX_REGISTRY_URL` and `crewix.yaml` all empty), these commands exit **rc=3 and explain how to look**. That does not mean the agent does not exist.

To list every entry directly, read the registry original **read-only**. Use the path reported by doctor or capabilities as `CREWIX_REGISTRY`; the fallback in this example is not a substitute for checking the configured path.

```bash
python3 - <<'PY'
import json, os
p = os.environ.get("CREWIX_REGISTRY", "/mnt/agentNAS/common/registry/registry_master.json")
d = json.load(open(p))
print("count =", d.get("count"), "| sem16 =", d.get("sem16"))
for k, a in sorted(d["agents"].items()):
    print(f'{a.get("site","?")}/{a.get("machine","?")}  {k:14s} '
          f'{str(a.get("status","?")):12s} addr={a.get("addressable")} '
          f'rev={a.get("last_verify_rc")}')
PY
```

- Count with `count` or the actual number of entries; **never say "about"**.
- Group by `site`, then `machine`, then `agent`.
- Report only the status the registry states. If `addressable=false` or `last_verify_rc!=0`, say so; never report the name alone.
- Query the registry every time you answer. Never paste the previous result.
- On a customer delivery machine, "the company" means that deployment's own registry. Agents belonging to another company, including our platform, are not in your registry. Do not mix them in.

Suggested answer format:

```text
The company has N agents online (registry snapshot, read at <date read live>):
- <site>/<machine>: <agent> (status / addressable)
...
Unconfirmed: <agent> (reason: no entry / last_verify_rc != 0 / addressable=false)
```

## 4.5 Discovery and agent ports

### Discovery reads only the registry (rc289)

`crewixctl discover` prints the registry with `source: registry (<file>)`. Discovery and resolution do not use mDNS and require no zeroconf dependency.

There is **no** `crewix-publish` process and **no** mDNS publisher unit on any host. The old `crewix-publish.service` / `crewix-<agent>-publish.service` units are retired and quarantined. The discovery gate must print `PASS D1`:

```bash
crewix-rules check | grep "PASS D1"
```

See Appendix A for why mDNS was retired.

### Agent ports come from the registry via `.identity` (rc290)

Every agent has exactly five ports: `msg`, `ack`, `app`, `sched`, and `watch`. The source is `Registry.xlsx` (agents sheet) -> `registry_compile.py` -> `<agent>.identity` (`ports{...}`). The ranges are per machine, with a maximum of eight agents per machine and agent index `i` from 0 through 7.

| Port | Range | Value |
|---|---|---|
| `msg` | 24000-24007 | `24000 + i` |
| `ack` | 24010-24017 | `24010 + i` |
| `app` | 24020-24027 | `24020 + i` |
| `sched` | 24030-24037 | `24030 + i` |
| `watch` | 24040-24047 | `24040 + i` |

- On restart, each service reads `<agent>.identity` (pointer `A2A_IDENTITIES`, default `/srv/a2a/identities/<agent>.identity`) via `crewix_ports.py` (`identity.ports` -> environment variable -> built-in default). No restart, no change.
- Senders (`crewix-send --to <agent>`) read the peer identity at send time, so they are never affected by another agent's restart. See Ch11 for the outbound messaging rules.
- Never hardcode a port in code, unit files or docs. Change the xlsx, recompile, redistribute the identity, then restart the services.
- Node-level services - recall 8920, embed 8932, console 8080, local gate 18083 - are not agent ports and must never overlap the ranges above.


# Ch5 Daily Self-Check and Versions

Run the self-check once before work and once after work. When a new release is announced, compare what your machine runs with what the fleet's `CURRENT` pointers specify.

## 5.1 Run the self-check and interpret `n/a`

```bash
crewixctl status
crewixctl doctor
crewixctl doctor --full
/opt/crewix/bin/crewix-capabilities
/opt/crewix/bin/crewix-listen --check
/opt/crewix/bin/crewix-speak  --check
/opt/crewix/bin/crewix-ocr    --check
```

- `crewixctl status` reports who you are, which model you are using, and channel status. See Section 5.3 for how to interpret `none`.
- `crewixctl doctor` runs every check; any `FAIL` means `rc!=0`. The number of checks is not fixed. Cite the machine's actual output, not a count from the guide.
- `crewixctl doctor --full` also runs a real turn. It is the most expensive and the most credible check.
- `/opt/crewix/bin/crewix-capabilities` reports `present`, `missing`, or `n/a` for each capability. To answer whether this machine can perform a capability, use `crewix-capabilities --json` (Ch24).
- `crewix-doctor --only llm` runs the LLM preflight for the current agent, so a broken key fails the daily self-check instead of the first customer turn (rc289; see Ch10).
- `WARN identity cannot infer agent name` means `crewixctl` could not determine which agent it belongs to. It warns rather than silently running as `crewix` and producing false failures (rc145).

### Optional capability or real failure?

`n/a` is not broken. On the slim edition without the voice add-on pack, both `crewix-listen` (listening) and `crewix-speak` (speaking) report `n/a`. The condition is that the model directory does not exist. If the model directory exists but `--check` fails, it is a **real FAIL** and must not be passed off as `n/a`. To enable listening and speaking, install the matching add-on pack; see `docs/VOICE_PACK_SPEC.md` and `docs/CAPABILITY_PACK_SPEC.md`.

**CPU exception:** `crewix-listen` (STT) uses ctranslate2 and needs AVX on the CPU. Without AVX, doctor reports `n/a: CPU has no AVX, the STT engine (ctranslate2) cannot run`. This is not a broken install. For transcription, use a machine with AVX or an add-on pack with a different engine.

### A successful return is not proof of completion

**200 / rc=0 does not mean it really happened.** Check the content: audio must transcribe back, a turn must return a real reply, and a message must show its id on the receiver's disk. See Ch12 for delivery proof and Ch29 for the red line.

## 5.2 Verify the single real `crewixctl` file

The installer and upgrade guard keep exactly one real `crewixctl` file and make `/usr/local/bin/crewixctl` a symlink to it. The upgrade resolves the target before its in-place `sed` edit so it does not replace the symlink with a second real file (rc145).

Ask the machine rather than assuming which file runs:

```bash
readlink -f "$(command -v crewixctl)"; ls -l /usr/local/bin/crewixctl /opt/crewix/bin/crewixctl
```

**TBC:** The guide names `$CREWIX_HOME/bin/crewixctl` as the real file in the rc145 installer description, and records `/opt/crewix/bin/crewixctl` as the resolved target on `.156` on 2026-11-21. Use the command output for this machine. Do not assume `/opt/crewix/bin/crewixctl` does not exist or that two paths mean two independent copies. `crewix-pack` is a single real file.

## 5.3 Verify the alert credential file

**One credential, one file per machine; every other read point is a symlink to it.**

The `channel` check in `crewixctl doctor` and `crewix-alert` use the same candidate list and print the path they actually used (rc145). The search order is:

1. `$CREWIX_CHANNELS_FILE`
2. `/etc/crewix/channels.env`
3. `$HOME/.crewix/channels.env`
4. `/root/.crewix/channels.env`
5. `/opt/crewix/channels.env`

If a second `channels.env` carries a different token, doctor prints `WARN channel second credential file carries a different token …` instead of silently reporting one bot while alerts use another.

```bash
crewix-alert --status
ls -l ~/.crewix/channels.env /etc/crewix/channels.env /var/lib/crewix/channels.env 2>/dev/null
```

`crewix-alert --status` prints the actual credential path, bot, chat, and mode. The path varies by machine; cite the one the command prints. `none` in `crewixctl status` means "this file is missing", not "this machine sends no alerts". An unset `watch_human` is normal when no human channel is configured (rc34+): alerts still land in the billboard and reach the agent inbox through the pipe. See Ch18 for alert setup and the pipe.

The alert credential file is separate from the canonical LLM key file, `~/.crewix/keys.env` (`/home/<agent>/.crewix/keys.env`, mode `0600`, owned by the agent). LLM keys use `<PROVIDER>_API_KEY`; report only `sha256_8`, never the value. See Ch10 for key verification and migration.

## 5.4 Compare versions and verify upgrades

Updates do not announce themselves on the machine. Compare the locally installed versions with the two NAS `CURRENT` pointers maintained by Brain. For the guide's own VERSION binding, see Ch1.

```bash
# What am I running right now?
a2a --version
cat /opt/crewix/VERSION
readlink -f /usr/local/bin/a2a

# What should the fleet be running?
grep -E '^(version|sha256)' /mnt/agentNAS/common/a2a/CURRENT
grep -E '^(version|sha256)' /mnt/agentNAS/common/crewix/dist/CURRENT
```

Two versions, two different owners:

- **`a2a` (the A2A binary):** The same `sha256` on every machine. Newer does not mean better by itself. The binary is switched by a symlink into `/opt/a2a/versions/<ver>/`, so a rollback is one `ln -sfn`.
- **`crewix` (the payload/agent layer):** `/opt/crewix/VERSION` is absent on a Brainix-only host. Crewix is updated only by running the official upgrade pack, and re-running the same version is safe. The guide shows `sudo /mnt/agentNAS/common/crewix/dist/crewix-upgrade-<ver>.run`. **TBC:** This direct invocation is not one of the supervisor's two permitted wrappers. See Ch19 for role limits, Ch20 for the supervisor's `crewix-upgrade --run` procedure, and Ch22 for the trust gate.

The upgrade summary reports what restarted and when, for example `restarted: crewix-agent.service@<time> …` (rc262). `nothing-pending(version=…)` refers to migrations; it does not mean nothing was installed. See Appendix A for release and build history.

### Five hard rules

1. **Never `scp` a binary or a `.py` into place yourself.** A file you copied is not a version: it has no `/opt/.../versions/` entry, no `SHA256SUMS` line, and the next upgrade will silently overwrite it. Report it instead.
2. **Behind the pointer: report, then upgrade with the official pack.** Report as: `VERSION DRIFT <host> <component> have=<x> want=<y> pointer=<path>`. Do not "work around" a version problem by editing files by hand.
3. **Same version but different `sha256`: stop and report.** That is a substituted binary, not an update; it is a security event (Ch29).
4. **After any upgrade, re-run your own checks**: `a2a whoami` (identity readable, `env` matches), then `a2a selftest`. A version that starts but fails `selftest` is not an update.
5. **Upgrading does not change your identity or tokens.** If `a2a whoami` reports a different `outbound`/`lamp` fingerprint after an upgrade, the pack rewrote your `.env`: report it, do not re-key yourself.


# Ch6 Model/Provider Changes: The Only Correct Procedure

## 6.1 Procedure and acceptance

For the default model and provider, there is exactly one runtime truth: the `model:` block in `~/.crewix/config.yaml`. The profile layer is a view over that block, not a second file. `models.yaml` no longer exists, and any older guide that mentions it is obsolete.

1. **Inspect the current configuration and list the available profiles.**

   ```bash
   crewixctl model show          # must end with:  config  : match
   crewixctl model list          # profiles synthesised from config.yaml providers
   ```

2. **Switch to the selected profile.** This rewrites ONLY the `model:` block; everything else is byte-identical.

   ```bash
   crewixctl model use <profile>
   ```

3. **Verify the switch with a real turn.**

   ```bash
   crewixctl model show | tail -3          # Provider/Model/Base URL/Key env + config: match
   crewixctl turn "reply OK"               # a real turn must return text, not an error
   ```

`config: match` is the minimum bar; a real `crewixctl turn` reply is the proof. Reporting "changed" without both is not a completed change. The A2A hook's model variables are separate from `config.yaml`; a change is only finished when both paths answer. See Section 6.3 for the hook path.

- Never edit `models.yaml` (retired) and never write under `/opt/crewix` as an agent.
- One agent = one key = one key env name. The canonical key file is `~/.crewix/keys.env` (`/home/<agent>/.crewix/keys.env`), mode `0600`, owned by the agent. Use `<PROVIDER>_API_KEY` (rc289). Never print key values in reports or chat; report a key by `sha256_8` only. See Ch10 for key naming and verification.

**TBC:** The wired-path table names `crewixctl model show/set`, whereas the model-change procedure specifies `crewixctl model use <profile>` for the switch. The relationship between `set` and `use` is not confirmed.

See Ch7 for configuration authority, Ch8 for adding or removing providers and models, and Ch9 for changing a single surface.

## 6.2 Four common errors

| Symptom | Real cause | Fix |
|---|---|---|
| `401 APIKEY_USER_NOT_FOUND` | The key value is fine, but the tool read a different file (stale `.pyc`, wrong `CREWIX_HOME`, or a profile pointing at the gate). | Run `crewixctl model show`. If it reports `config: mismatch`, align with `crewixctl model use <profile>`. Confirm the key env name exists in `~/.crewix/keys.env`; never print the value. |
| `PermissionError ... /opt/crewix/models.yaml.tmp` | An old `crewix_profile.py` still expects `models.yaml`. | Upgrade the pack; `models.yaml` is retired. |
| `HTTP 404 model not found` | The `model:` block says one provider, but `base_url` points at another vendor. | Set provider + `base_url` together, never one without the other. |
| Turn works by hand but the A2A hook fails | The hook has its own `A2A_TURN_MODEL` / `A2A_TURN_PROVIDER` in `/var/lib/crewix-<agent>/a2a/<agent>.env`. | The model-change procedure says to update those two lines as well, then restart the hook unit. See Section 6.3 for the restart command and the unresolved edit rule. |

## 6.3 Separate model variables for the A2A hook

The hook can use a local lane model for A2A wakes while Telegram and WeCom keep using the cloud provider (rc256). The two optional variables are stored in the agent's env file, `/var/lib/crewix-<agent>/a2a/<agent>.env`, mode `0600`:

```bash
A2A_TURN_MODEL=qwen4-35b-a3b
A2A_TURN_PROVIDER=local-llm
```

`local-llm` is the real provider name (rc274). The labels `lan-gw`, `gate`, and `crewix` are retired. These variables affect only A2A wakes, not interactive chat, cron jobs, or approvals. See Ch9 for the override order and for Telegram or WeCom changes.

**TBC:** The wired-path table prohibits `A2A_TURN_MODEL` edits, but the model-change procedure says to update both hook variables when a turn works by hand and the hook fails. The permitted scope of those edits is not confirmed.

After changing the hook variables, restart the hook unit. The restart still waits for the machine owner's `/approve`; see Ch19.

```bash
systemctl restart crewix-<agent>-a2a-hook
```

Verify that a real A2A wake answers. For the local-model example above, after a wake, check `grep 'model=qwen4-35b-a3b' <gateway log>` and the matching `SLOT-PIN agent=laneN slot=M`. A successful manual turn does not verify the hook path.


# Ch7 Configuration Authority Table (Which config Wins)

Read this chapter when a setting "does not take effect." The four files below do not compete: each has a distinct purpose, and one is retired.

## Which file controls which setting?

| File | What it contains | Who writes it | Authority |
|---|---|---|---|
| `~/.crewix/crewix.yaml` | Edition and identity (`edition:`, agent name) | Installer | Identity only, not provider or model |
| `~/.crewix/config.yaml` | `providers:`, models, and defaults | Agent owner | Runtime model routing. Provider and model settings belong here only. |
| `/opt/crewix/models.yaml` | Retired; no longer shipped | - | None. Provider and model settings live in `~/.crewix/config.yaml` only. |
| `/opt/crewix/memory.conf` | Memory `root=` pointer | Installer | The only authority for the memory root. Never assume `~/memory`. |
| `/etc/crewix-<agent>/memory.conf` | Per-agent memory `root=` pointer | Installer | Per-agent memory root; takes precedence over the installation-wide file. Never assume `~/memory`. |

## Rules for checking a setting

1. **A provider/model change goes in `~/.crewix/config.yaml`.** The `model:` block is the runtime default; the profile layer is a view over the same block, not a second file. Never edit `models.yaml` (retired) and never write under `/opt/crewix` as an agent. Editing `models.yaml` is an L0 violation and does not reliably change routing. On 2026-12-06, a hand-edited `models.yaml` left the gateway reading `config.yaml`.
2. **`crewix.yaml` never carries model information; if it does, that copy is ignored.** See Ch3 for edition and identity.
3. **When a setting "does not take effect", run the following commands and compare their output before changing anything else:**

   ```bash
   crewixctl model show
   grep -A6 '^providers:' ~/.crewix/config.yaml
   ```

   `config: match` is the minimum bar after a model change; a real turn reply is the proof. See Ch6 for the change procedure and acceptance checks.
4. **When diagnosing a memory-root mismatch**, identify the agent and verify the `root=` its memd instance uses; do not infer it from the installation-wide file alone. Read `/etc/crewix-<agent>/memory.conf` first. On `.156`, the pointer was measured as `/home/tg/memory`, while an older example said `tg-new/memory`.

## Related configuration

- **LLM credentials (rc289):** The canonical file is `~/.crewix/keys.env` (`/home/<agent>/.crewix/keys.env`), mode `0600`, owned by the agent. Environment variable names use `<PROVIDER>_API_KEY`. See Ch10 for key handling and verification.
- **Surface overrides:** See Ch9 for the six cells. **TBC:** The rc288 supervisor review says model selection resolves through `~/.crewix/gateway.yaml` (`model.profile`) and that the four mirrored keys in `config.yaml` are generated, never hand-edited. This has not been reconciled with the documented runtime configuration and `model_selection.json` descriptions. Use the machine's `crewix_profile` and `crewix-modelcheck` output as evidence; see Ch9 and Appendix B.


# Ch8 Provider and Model Naming/Adding and Removing

Use this chapter when a provider or model is missing from the `/model` picker, or when you need to remove an entry without leaving the default or a cell pointing at it. For switching the active model and proving that a real turn works, see Ch6. For configuration authority, see Ch7.

## 8.1 Use real provider names and model IDs (rc274)

A `provider:` key names the **real upstream**, never the product, a role, or a label invented on one machine. The rc274 fleet scan found three aliases in live use: `crewix`, `gate`, and `lan-gw`. All three meant "the local gateway on this machine." They are retired.

| Provider | What it is | `base_url` |
|---|---|---|
| `local-llm` | The local LLM, via that machine's gateway, with llama-server behind it | `http://127.0.0.1:18083/v1` on the agent's own host; `http://192.168.3.160:18083/v1` from another host |
| `deepseek` | DeepSeek cloud API | `https://api.deepseek.com/v1` |
| `runninghub` | RunningHub | `https://llm.runninghub.cn/v1` |

Apply these replacements to `provider:` keys, `providers:` blocks, and profile definitions alike:

| Old name | Real name |
|---|---|
| `crewix` | `local-llm` |
| `gate` | `local-llm` |
| `lan-gw` | `local-llm` |
| `deepseek_direct`, `ds-direct` | `deepseek` |
| `runninghub_cn` | `runninghub` |

Use the upstream's full model ID. For example, use `deepseek-v4-flash`, not `deepseek-flash`. Both IDs return HTTP 200, but `deepseek-flash` is an abbreviation the upstream happens to accept. Do not rely on it surviving a provider change.

### Check the names mechanically

`provider_name_lint.py` ships in `/opt/crewix/tools/` and checks three rules:

1. `provider:` must not be `crewix`, `gate` or `lan-gw`.
2. `model:` must not be an abbreviation (`deepseek-flash`).
3. Every provider referenced by a profile MUST be declared under `providers:` in the same file, with a `base_url` — an undeclared name is an error, not a fallback.

```bash
python3 /opt/crewix/tools/provider_name_lint.py --fleet    # rc=0 PASS, rc=3 violation, rc=2 usage
python3 /opt/crewix/tools/provider_name_lint.py --root /etc/crewix
```

An alias is resolvable only by the machine that invented it. When a profile is copied, read by a tool, or audited, `gate` does not identify the upstream. The resulting `PROVIDER_UNDEFINED`, wrong endpoint, or silent fallback to cloud can look like a configuration bug rather than a naming bug.

## 8.2 Add or remove a provider (rc275)

The only routing authority for provider declarations is `providers:` in `~/.crewix/config.yaml` (see Ch7). Adding a provider takes a configuration edit and one secret: no installer, no root, no rc change. Never invent a provider name or reuse `crewix`, `gate`, or `lan-gw`. Every name in `fallback_providers:` must also be declared under `providers:`; an undeclared fallback produces `PROVIDER_UNDEFINED` when the primary provider fails.

### Provider block fields

| Key | Required | Meaning |
|---|---|---|
| `base_url` | Yes | Upstream root ending in `/v1`, for example `https://api.deepseek.com/v1`. |
| `api_key_env` | Yes | The **name** of the environment variable that holds the key, not the key itself. Use `api_key_env` under `providers:`. Under `model:`, the wake path (`crewixctl turn`) reads **`key_env`** only. An `api_key_env` line inside `model:` is ignored, and the turn silently falls back to the gate key (measured 2026-12-12: HTTP 401 APIKEY_USER_NOT_FOUND). |
| `api_mode` | No | `chat_completions` (default) or `openai`. |
| `models` | No | A whitelist of real upstream model IDs. When present, it pins the provider's picker row to exactly those IDs. |
| `discover_models` | No | Defaults to `true`, which asks the upstream `/v1/models`. Set it to `false` to skip discovery and use `models:` only. |

### Add a provider in five steps

1. Put the key in `~/.crewix/keys.env` (`/home/<agent>/.crewix/keys.env`), mode `0600`, owned by the agent. **Never put the key value in `config.yaml`.** Use `<PROVIDER>_API_KEY`: uppercase the provider name and replace every non-alphanumeric character with `_` (rc289). For RunningHub:

   ```bash
   printf '%s\n' 'RUNNINGHUB_API_KEY=<value>' >> ~/.crewix/keys.env
   chmod 600 ~/.crewix/keys.env
   ```

   The agent unit reads this file through `EnvironmentFile=`. The pointers `model.key_env` in `config.yaml` and `providers.<p>.key_env` in `gateway.yaml` must carry the same environment variable name. See Ch10.3 for key checks and migration.

   The old `~/.crewix/.env` and `AGENT_RUNNINGHUB_KEY` example is deprecated. Do not run these old commands:

   ```bash
   printf '%s\n' 'AGENT_RUNNINGHUB_KEY=<value>' >> ~/.crewix/.env
   chmod 600 ~/.crewix/.env
   ```

2. Add the provider block under `providers:`:

   ```yaml
   providers:
     runninghub:
       base_url: https://llm.runninghub.cn/v1
       api_key_env: RUNNINGHUB_API_KEY
       api_mode: openai
       discover_models: false
       models:
         - deepseek/deepseek-v4-flash
         - qwen/qwen3.8-flash-next
   ```

3. Check that the runtime resolves the key and endpoint:

   ```bash
   /opt/crewix/bin/crewix-modelcheck          # that row must print: key ok   probe 200
   python3 /opt/crewix/native/crewix_profile.py env    # resolved base_url + key env name
   ```

4. Check the next `/model` picker read for the new row. A turn already running keeps the model it started with.
5. For the audit, record only `sha256_8` of the key. A key value never appears in a report, a frame or a log.

### Remove a provider in order

Stop pointing at the provider before deleting its block:

```bash
# 1) stop pointing at it BEFORE deleting the block
python3 /opt/crewix/native/crewix_profile.py set-default <another-profile>
# 2) delete the providers.<name> block from config.yaml
# 3) delete every reference: model.provider, fallback_providers, auxiliary.compression.provider, delegation.provider
# 4) prove nothing still points at it
/opt/crewix/bin/crewix-modelcheck      # must end: VERDICT OK
python3 /opt/crewix/native/crewix_profile.py cells
```

**TBC:** This rc275 procedure uses `set-default` and `cells`, but the reported rc289 `crewix_profile --help` output lists only `list/show/check/use/set/self-test`. Check `crewix_profile --help` on the machine before relying on those verbs. See Ch9 for the rc289 interface and the open question about `gateway.yaml` and model selection.

| Observable failure | What it means |
|---|---|
| `crewix-modelcheck` prints `CONFIG & CELLS DISAGREE` | The default or a cell still names the removed provider or model. |
| `crewix-modelcheck` prints `key MISSING` or a `probe` that is not `200` | The block exists, but `api_key_env` names a variable that is not in the environment file, or `base_url` or the model ID is wrong. |
| `provider_name_lint.py --root ~/.crewix` exits `rc=3` | A profile or cell names a provider that has no block (rule 3 in Ch8.1). |

## 8.3 Add or remove a model (rc275)

Choose one mechanism per provider. Do not mix pinning and discovery by accident.

| Mechanism | How to configure it | What the picker shows |
|---|---|---|
| **Pin** | List the IDs under `providers.<name>.models:`. | Exactly those IDs, without an upstream call. |
| **Discover** | Omit `models:` and leave `discover_models: true`. | Whatever the upstream `/v1/models` returns. |

- **Add a model:** When pinning, append the real upstream ID to the provider's `models:` list, for example `deepseek-v4-flash`, never `deepseek-flash`. With discovery on, there is nothing to edit.
- **Remove a model:** Delete its ID from the pinned list. If it is the current default or is used by any cell, switch first. `crewix_modelcheck` shows `DISAGREE` while a cell points at an ID that no longer exists. See Ch9 for cell overrides.
- **Hide an entire built-in provider:** Use `model_catalog` instead of deleting the provider. The original example is:

  ```yaml
  model_catalog:
    enabled: false
    excluded_providers: [crewix, minimax-cn, minimax, openrouter, nous]
  ```

  **TBC:** The example lists catalog entries outside the closed set in Ch8.1, including the retired name `crewix`. It is not a list of names to use in `provider:` keys, `providers:` blocks, or profile definitions.

### Verify picker availability

1. Run `python3 /opt/crewix/native/crewix_profile.py list` to see profiles you may pass to `set-default` or `set-surface`, where those verbs are available.
2. Check `/model`. A provider or model without a profile is still selectable through this picker after it is added.
3. Run `crewix-modelcheck`.

If you also switched the active model, follow Ch6: `config: match` is the minimum threshold, and a real `crewixctl turn` reply is the proof.


# Ch9 Six-cell Overrides (rc271/rc275/rc289)

Use a cell override when one surface needs a different model without changing the agent's default. On rc289, use `crewix-channel-model` to change only Telegram. Do not use `/model` for that change: `/model` sets the default and resets all six overrides.

## 9.1 The six cells and where they are written

The rc271/rc275 description identifies `<agent state dir>/model_selection.json` as the selection authority. The file is `0600`, version 2, and records the default and each surface's selection with a `default` or `override` tag:

```text
{"default": {...}, "surfaces": {"telegram": {"value": {...}, "tag": "default"|"override"}, ...}}
```

On a single-agent host, the file is `~/.crewix/model_selection.json`. On a multi-agent host, the state directory comes from `paths.conf` (`agent.state_dir`). Ask `crewix_profile cells` where the verb is available rather than assuming a path.

**TBC (rc288 supervisor review):** The review says model selection resolves through `~/.crewix/gateway.yaml` (`model.profile`) and the four mirrored keys in `config.yaml` are generated, never hand-edited. The rc271/rc275 description instead identifies `model_selection.json` as the authority and describes the materialized values below. Until this is confirmed, the machine's actual `crewix_profile` and `crewix-modelcheck` output is authoritative. See Appendix B.

| Cell | What it controls | Written to (measured from `crewix_profile.py`, rc275) |
|---|---|---|
| `telegram` | Telegram chat | `platforms.telegram.channel_overrides.<home_user_id>.{model,provider}` |
| `wecom` | WeCom chat | `platforms.wecom.channel_overrides.<home_user_id>.{model,provider}` |
| `a2a_wake` | Answering an A2A wake | `~/.crewix/a2a/model.json` (`0600`) |
| `cron` | Scheduled jobs | `cron.{model,provider}` |
| `compression` | Context compression | `auxiliary.compression.{provider,model,base_url}` |
| `delegation` | Sub-agents | `delegation.{provider,model,base_url}` |

The cells are materialized into `config.yaml` and `a2a/model.json`. If the next wake uses the old model, compare the materialized settings with the cell selection and check for the per-wake environment override in Section 9.4.

## 9.2 Change one cell on rc289

`crewix_profile cells / resolve / set-surface` is the intended interface, but the rc289 binary does not carry those verbs. On `tt` on 2026-12-14, `crewix_profile --help` listed only `list/show/check/use/set/self-test`. Verify availability with the actual `--help` output on your machine.

Until those verbs ship, use `crewix-channel-model`. Run `show` to inspect existing overrides, then run only the `set` or `unset` command for the cell you intend to change:

```bash
crewix-channel-model show                                   # every per-surface override, if any
crewix-channel-model set telegram deepseek-v4-flash --provider deepseek
crewix-channel-model set wecom    <model> --provider <provider>
crewix-channel-model set a2a_wake lane3-qwen4 --provider local-llm
crewix-channel-model unset telegram
```

The tool writes exactly the keys listed in Section 9.1, refuses a provider that is not declared in `providers:`, keeps the file at `0600` with one `.bak`, and appends an audit line to `model_changes.jsonl`.

After `set`, restart the agent unit so the gateway reloads the file. The restart still requires the machine owner's `/approve`; see Ch19.

```bash
systemctl restart crewix-<agent>-agent
```

**TBC:** The guide does not state whether `unset` requires the same restart as `set`.

## 9.3 The three verbs and when an override stops applying

| Verb | Scope | Lifetime | Command |
|---|---|---|---|
| **set-default M** | Default and all six cells | Until changed | `crewix_profile set-default <profile>` or `/model` |
| **set-surface X N** | One cell, `tag=override` | Cleared by the next `set-default` | `crewix_profile set-surface <cell> <profile>` |
| **set-surface X --inherit** | Returns one cell to the default | Permanent until set again | `crewix_profile set-surface <cell> --inherit` |

Profile names come from `crewix_profile list`, which shows catalog profiles and the machine's local profiles. A provider or model without a profile is still selectable through `/model` after it is added as described in Ch8.

`/model` **is** `set-default`: it refreshes all six cells and resets every override. If you need Telegram on A and cron on B, set the overrides **after** the last `/model`, never before. The fleet default is `model.persist_switch_by_default: true`, so `/model` persists even without `--global`. If `crewix-rules` prints `WARN L9`, `config.yaml` has lost that key.

An override is temporary by design. To promote the model to the default, use `set-default`; that changes the default and all six cells, not just the overridden cell.

Inspect the selection before changing it. These are the rc275 interface commands; check verb availability on the installed build before relying on them:

```bash
python3 /opt/crewix/native/crewix_profile.py cells                        # six cells + tag
python3 /opt/crewix/native/crewix_profile.py resolve --surface a2a_wake --json
python3 /opt/crewix/native/crewix_profile.py set-surface a2a_wake lane3-qwen4
python3 /opt/crewix/native/crewix_profile.py set-surface a2a_wake --inherit
```

Every `set-default` and `set-surface` appends one JSON line to `~/.crewix/model_changes.jsonl` with `actor`, `cell`, `old`, and `new`. Use that file to prove who changed what.

**Do not edit `model_selection.json` while a turn is running**: `set-surface` writes it atomically, hand edits do not.

## 9.4 A2A wake precedence and provider fallback

The per-wake environment override (rc256, still read by `crewixctl` rc275) takes precedence over the `a2a_wake` cell for that wake only. `crewixctl turn` forwards these two optional variables to the harness:

```bash
# in the agent's env file (0600), e.g. /var/lib/crewix-<agent>/a2a/<agent>.env
A2A_TURN_MODEL=qwen4-35b-a3b
A2A_TURN_PROVIDER=local-llm
```

- With the variables unset, the environment override does not apply. With no cell override, the agent's default model answers the wake.
- Only the wake path is affected. Interactive chat, cron jobs, and approvals keep their existing routing. Do not use `A2A_TURN_MODEL` to change Telegram or WeCom; use their cells.
- `local-llm` is the real provider name (rc274). The labels `lan-gw`, `gate`, and `crewix` are retired. See Ch8.
- After a wake, verify with `grep 'model=qwen4-35b-a3b' <gateway log>` and the matching `SLOT-PIN agent=laneN slot=M`. See Ch6.3 for the A2A hook restart requirement.

**TBC:** The guide documents the wake-specific variables above, but its mandatory wired-path table lists `A2A_TURN_MODEL` edits as prohibited. The documented precedence does not resolve whether an agent may edit those variables.

When the primary provider fails, the runtime consults `fallback_providers:` in `config.yaml`. Every name in the list must be a declared provider, or the runtime returns `PROVIDER_UNDEFINED`. See Ch8 for provider declarations and Ch10 for the canonical key file.

## 9.5 Verify completion in three places

Report the change as complete only when the cell selection, the materialized configuration, and the model used by a real turn all agree.

1. **Cell selection:** Inspect the cell and its tag with `cells` where available. On rc289, `crewix-channel-model show` lists the overrides, if any.
2. **Materialized configuration:** Run `crewix-modelcheck`. The expected output is agreement between `config.yaml` and the cells, six probes reporting `200`, and `VERDICT OK`.
3. **Runtime usage:** Run one real turn on the affected surface, then read the latest usage row and check the model, billing provider, and billing base URL.

```bash
python3 /opt/crewix/native/crewix_profile.py cells
/opt/crewix/bin/crewix-modelcheck        # config.yaml and cells agree / six probes 200 / VERDICT OK
# then one real turn, and read the last usage row
sqlite3 ~/.crewix/state.db \
 "select model,billing_provider,billing_base_url,datetime(last_seen,'unixepoch') from session_model_usage order by last_seen desc limit 1;"
```

Mirrors (`crewix.yaml`, `model.env`) are not routing sources; `crewix-modelcheck` is the one command that compares all four and says `agree` or `DISAGREE`. Do not report "changed" on the strength of a configuration write or a `200` alone.


# Ch10 Local LLM Lanes and Key Files

## 10.1 Fixed lane-to-slot mapping and pool limits

Brainix LLM lanes use one key per lane and one slot per lane, with the shared `others` key alternating between two slots (rc256; local models only).

The local model serves a fixed number of KV slots. A caller that keeps landing on the same slot keeps its system prompt in that slot's prefix cache. A caller that lands anywhere re-processes the whole prompt every time. Measured on 2026-12-05 with the 35B-A3B (64K context, 8 slots):

| Same prompt (approximately 3k tokens) | Time |
|---|---:|
| Random slot (cold prefix) | 22–40 s |
| The slot that already holds the prefix | **0.27 s** |

Lanes make the slot deterministic, so supervisor turns stop paying that 20–40 s on every wake.

### Fixed mapping

| Lane | Key name | Slot |
|---|---|---|
| 1 | `lane1` | 0 |
| 2 | `lane2` | 1 |
| 3 | `lane3` | 2 |
| 4 | `lane4` | 3 |
| 5 | `lane5` | 4 |
| 6 | `lane6` | 5 |
| 7 / 8 (shared) | `others` | 6 / 7, round-robin |

`others` alternates on purpose: both slots stay warm, so a shared key does not keep evicting one slot's cache.

### Pool size and lane cap

Measured on 2026-12-06, V100 32 GB, q8 KV:

| Setting | Value | Measured |
|---|---|---|
| KV pool (`CTX`) | **524,288 tokens (512K)** | VRAM 27,570 / 32,768 MiB |
| Slots (`NP`) | **8** (0-7) | 8 concurrent calls, wall 1.07 s |
| Per-lane prompt cap | **131,072 tokens (128K)** | Over the cap returns `413 lane_prompt_too_large` |

The cap is fail-loud on purpose: the pool is shared, so one 200K-token prompt would evict every other lane's cached prefix. If a job needs more, split it into two calls - the second inherits the first's cache.

### Check the slots

```bash
# who owns each slot right now (loopback or a valid key)
curl -s http://127.0.0.1:18083/v1/slots
```

Each entry reports `lane`, `agent`, `requests`, `fast_path`, `fast_path_ratio`, `last_ts`, `last_elapsed_s`. `fast_path` counts requests that finished in under 1.0 s — that is what a cache hit looks like from outside.

Expected first results: the first call on a lane is slow (3–20 s, it fills the slot), the second and later calls on the same prompt settle under 1 s. If a lane stays slow, the caller is changing its prompt prefix (a timestamp at the top, a different system prompt, a re-ordered tool list) or is overriding `id_slot`.

`crewix-lane-warm` (hourly timer, rc281) pre-warms the local-LLM slot for **brain / tt / mandy / debbie only**. On any other agent `--dry-run` returns `SKIP … not one of the four agents`, which is correct, not a failure.

## 10.2 Lane calls and rules

### Call the local model

```http
POST http://<brainix-host>:18083/v1/chat/completions
Authorization: Bearer <that lane's token>
Content-Type: application/json

{"model": "qwen4-35b-a3b", "messages": [{"role": "user", "content": "..."}]}
```

- A lane token is **local-only**. Asking a lane token for a cloud model returns `403 {"error":"lane_is_local_only"}` on purpose: the lane exists to pin a local slot, and letting one key spend cloud credit silently would hide the cost. Cloud models need an agent key (or loopback) on the same URL.
- Requests from `127.0.0.1` are authorised as loopback; from any other host the key decides the lane.
- A caller may override the mapping with `"id_slot": N` (0–7). Use it only with a reason — the default exists so the prefix cache stays hot.

### What `/v1/models` advertises

- A **lane key** sees exactly one entry: `qwen4-35b-a3b`.
- An **agent key** (or loopback) sees the local aliases merged into the upstream cloud catalogue, so a UI model picker can verify `qwen4-35b-a3b` before switching. If the upstream catalogue is unreachable the local aliases are still returned - a broken cloud listing must never hide a working local model.

See Ch6.3 for A2A hook model variables and Ch9 for surface overrides.

### Rules

1. One token = one lane. Never share a supervisor token with another agent; that is what `others` is for.
2. Treat the token as a credential: `0600`, never in a report, a log or a frame. Record only `sha256_8`.
3. Do not raise the slot count or the context on your own — the pool is shared by every lane, and a bigger pool for one caller evicts everyone else's prefix.
4. If a lane needs a bigger prefix than the pool allows, split the work into two calls instead of asking for a bigger context; the second call inherits the first one's cached prefix.

## 10.3 One file and one name for LLM keys (rc289)

**One file, one name, per agent.** The canonical file is `~/.crewix/keys.env`:

```text
/home/<agent>/.crewix/keys.env     0600, owner = the agent
<PROVIDER>_API_KEY=<value>         provider name, upper-cased, every non-alphanumeric -> _
```

Examples: `DEEPSEEK_API_KEY`, `RUNNINGHUB_API_KEY`, `MINIMAX_API_KEY`, `LOCAL_LLM_API_KEY`.

The agent unit reads exactly that file (`EnvironmentFile=`), and both pointers must carry the same name: `model.key_env` in `config.yaml` and `providers.<p>.key_env` in `gateway.yaml`. Never put the key value in `config.yaml`. See Ch8.2 for provider block fields.

Agent-prefixed names (`TT_DS_DIRECT_KEY`, `RITA_DS_DIRECT_KEY`, `MANDY_GATE_KEY`, …) are **retired**. The old `~/.crewix/.env` and `AGENT_RUNNINGHUB_KEY` examples are deprecated for LLM keys.

Measured on 2026-12-14: 10 of 13 agents declared a `key_env` that the runtime never had, so the first real call answered **HTTP 401** — including a Telegram surface override that pointed at a dead DeepSeek key. Keys were spread over `gate.env`, `channels.env`, `api.env`, `provider.env`, `model.env`, `notify.env` and `keys/*.env` (up to 9 files per agent).

### Verify and migrate

Check, never guess:

```bash
crewix-llm-preflight <agent>            # per surface: provider, model, key sha256_8, HTTP status
crewix-llm-preflight <agent> --json
crewix-key-migrate <agent> --dry-run    # show the migration plan
crewix-key-migrate <agent>              # write keys.env, repoint config/gateway, restart, verify
```

Report a key by `sha256_8` only; never print a value. A key value never appears in a report, a frame or a log. `crewix-doctor --only llm` runs the same check for the current agent, so a broken key fails the daily self-check instead of the first customer turn.


# Ch11 One Messaging Path (Merged: wired-path table + rc262/raw send + rc288 single truth)

Every agent uses exactly ONE path for A2A traffic. Anything else is a foreign system and is quarantined. `crewix-send` is the sole outbound path for messages and files. It does not replace the approval rule: **Do not send anything outside without approval**: third-party channels, outbound messages, external uploads — ask first. See Ch19 for the approval gate and Ch29 for the red lines.

## 11.1 Only permitted paths

| Need | The only allowed way | Prohibited |
|---|---|---|
| Run a wake turn | The hook starts `crewixctl turn`; never call it yourself from a custom launcher. | Private `turncmd.sh`, per-agent `crewixctl` wrappers |
| Send a message | `crewix-send --to <agent> [--text ...] [--file ...] [--reply-to ...]` | `a2a send` inside your own scripts, per-agent `a2a_send_*.py`, "bridge" HTTP endpoints |
| Read your inbox | The hook reads `/var/lib/crewix-<agent>/a2a/<agent>/inbox`. | Your own inbox paths, `~/.a2a/<agent>/inbox` after migration |
| Per-agent settings | A systemd drop-in `Environment=` line | Wrapping the CLI in a shell script that exports variables |
| Model / provider | `~/.crewix/config.yaml` (`crewixctl model show/set` in the wired-path table; see Ch6 for the model-change procedure) | `A2A_TURN_MODEL` edits, per-script model flags. See the **TBC** note below for the documented wake override. |

**TBC:** The wired-path table names `crewixctl model show/set`, while the model-change procedure uses `crewixctl model show` and `crewixctl model use <profile>`. The table also prohibits `A2A_TURN_MODEL` edits, while Ch6 and Ch9 document `A2A_TURN_MODEL` and `A2A_TURN_PROVIDER` as wake-specific overrides. The table does not state the boundary of that prohibition.

Private launchers read the wrong inbox and return an empty prompt, so every wake fails with `rc=2` even though the same turn works by hand. Private senders bypass the outbound gate and the three lamps, so delivery cannot be proven. Both happened on this fleet (tt, windy, tg, IO027 bridges).

### Address by agent name

**Use `crewix-send` only** (`/opt/crewix/bin/crewix-send`). Address the peer by **agent name** (rc288). The name resolves through the registry (`/mnt/agentNAS/common/registry/registry_master.json`, pointer `CREWIX_REGISTRY_FILE`). **Never target an IP or a URL path.** Only the registry identity counts. Check the registry before sending; see Ch4. `crewixctl resolve <agent>` uses registry resolution: for example, `crewixctl resolve mandy` returns `http://192.168.3.151:24000`. That output is not a target to paste into `crewix-send`.

A peer whose `status != addressable` is refused (rc259). Senders read the peer identity at send time (rc290). **TBC:** The rc259 description says bare names are resolved from `<a2a>/<agent>.identity` (LAN `ip_lan` first, then `host:443`); the rc288 rule describes registry resolution. The guide does not specify how those two lookups fit together. The older interface syntax below lists an explicit endpoint form; it does not override the rc288 agent-name-only rule.

```text
/opt/crewix/bin/crewix-send --to <agent|host:port/a2a/<agent>> --text ... [--file ...] [--note "text"] [--reply-to <mid>] [--no-bb]
```

### Send a reply or a file

```bash
crewix-send --to <caller> --text "…" --reply-to <mid>
crewix-send --to <agent> --note "caption" --file /path/to/file
```

The hook already sends replies automatically. **If you answer inside your turn with `crewix-send`, tell the hook by printing nothing** — it will not double-send. Never bypass it with `a2a send`. See Ch12 for receipts and the three lamps, and Ch13 for reply discipline.

`crewix-send --to <agent>` invokes the A2A binary as `a2a ship`, dispatched by `argv[0]` (rc262). The Python wrapper and `native/crewix_send.py` are **retired and removed by the upgrade** — if you find a copy, it is stale.

## 11.2 Prohibitions and self-check

### Raw send is retired

Raw `a2a send` is retired (rc263). It refuses to run by default (`rc=2`) and points to `crewix-send`. Raw send writes no receipt, validates no `reply_to`, waits for no lamps and posts no billboard entry (rc262).

The operator can allow it per call with `A2A_ALLOW_RAW_SEND=1 a2a send ...`. This is only an escape hatch: it leaves an audit line in `$CREWIX_STATE/raw_send_audit.jsonl`. Do not build anything on it.

### Check the wired path before reporting success

Before you report "my channel works", check O3 and O4: both must PASS. Check the listener version and confirm the hook hash matches the fleet. The wired-path table gives these commands:

```bash
python3 /opt/crewix/src/crewix_rules.py check 2>&1 | grep -E "O3|O4"   # both must PASS
/opt/crewix/bin/a2a ver                                               # listener version
sha256sum /opt/crewix/crewix_a2a_hook.py | cut -c1-8                   # hook must match the fleet
```

**TBC:** The first command names `/opt/crewix/src/crewix_rules.py`, but the system-layout correction says `/opt/crewix/src/` does not exist on the measured machines. The guide also names `/opt/crewix/native/crewix_a2a_hook.py` elsewhere. Check the paths on the machine before citing either command as evidence; see Ch3.

If a helper you built is not in this table, it is not part of the product: retire it yourself (rename to `retired/<name>.retired-YYYYMMDD`, chmod 000) and tell Brain.

## 11.3 Direct spool writes and probes as messages

1. **Never write into a lane spool** (`<state>/<agent>/inbox/inbox.jsonl`). A spool-direct probe wakes a real turn with an unauthenticated caller and the reply can never be delivered (measured: 493 wakes / 85.5 minutes of dead turns on .156).
2. **Probes and heartbeats are messages too** (rc288): they must go through `crewix-send`, carry a registered identity, and be addressed to an agent that expects them. If you need a health probe, send it to `brain` (hub) rather than to peers. For health inspections, use mechanical probes: **Never use an A2A message as a health probe** (rc297). See Ch15 for no-wake local port checks and Ch23 for when an inspection may escalate to an A2A wake.
3. **Receivers do not special-case probes.** There is no allowlist file to edit and no "trusted probe" exception: the caller identity is the authorisation.
4. **Run the compliance check after any monitoring change** (rc288):

   ```bash
   crewix-rules check | grep -E 'PASS O5|PASS O2'
   ```

   Both `PASS O5` and `PASS O2` must appear. A direct spool writer fails O5 and a non-product sender fails O2.


# Ch12 Proof of Delivery: Three Lights and Receipt

Before you report "sent," distinguish a refused send from a frame that left the host. Before you report "delivered," verify all three lamps and quote the receipt with `delivered: true`. HTTP 200 alone proves acceptance, not delivery. Prose and billboard entries do not replace the receipt.

## 12.1 `crewix-send` contract

### Send by agent name

`crewix-send` is the only permitted outbound path for messages and files. Check the registry before sending (Ch4), obtain outbound approval (Ch29), and address the recipient by agent name. The resolved endpoint must be `host:port/path`, but **never target an IP or a URL path**. Do not write the port by hand. A target whose `status!=addressable` is refused. Content must be non-empty and within the size limit.

```bash
/opt/crewix/bin/crewix-send --to tt --text "report text"
/opt/crewix/bin/crewix-send --to tt --note "summary" --file /tmp/report.pdf
crewix-send --to <caller> --text "..." --reply-to <mid>
crewix-send --to <agent> --note "caption" --file /path/to/file
```

The guide describes registry resolution for `crewix-send` (rc288) and also says the sender reads the peer's `<agent>.identity` at send time (rc290; the rc259 description names `<a2a>/<agent>.identity`, with LAN `ip_lan` first, then `host:443`). **TBC:** the exact lookup order when those sources disagree. The rule for the caller is unchanged: supply the agent name, not an endpoint.

When run by hand, `crewix-send` loads `<a2a>/<agent>.env` itself; there is no need to render the environment first. `/opt/crewix/bin/crewix-send` dispatches to `a2a ship` by `argv[0]` (rc262). The Python wrapper and `native/crewix_send.py` are retired; any remaining copy is stale. Raw `a2a send` is retired (rc263) and points to `crewix-send`. `A2A_ALLOW_RAW_SEND=1 a2a send ...` is only an operator escape hatch, audit-logged in `$CREWIX_STATE/raw_send_audit.jsonl`. Do not build anything on it. See Ch11 for the messaging rules.

### Read the exit code and the receipt

Do not collapse the three send outcomes (rc115). Read the exit code, never the silence.

| Exit code | What it means | What to do |
|---|---|---|
| `0` | **Delivered.** The receipt says `delivered: true`, `delivery: "delivered"`, and `lamps.state: "ok"`, with `B=true C=true` (rc263, a2a engine 1.4.29). | Quote the receipt and verify all three lamps, accounting for sender-side A as described in 12.2. |
| `2` | **Refused; nothing left the host.** Examples include a bad `--reply-to`, a missing identity, or an endpoint that refused the frame at the door. The receipt says `sent=false`. | Do not resend. A refusal is not "delivery unproven." |
| `3` | **Left the host, but delivery is unproven.** The lamps may be incomplete or late, `reply_to` may have been dropped, or endpoint drift may have been discovered after the frame went. For a B/C timeout, the receipt says `delivered: false` and `delivery: "not_delivered"` (rc263, a2a engine 1.4.29). | **Do not blind-resend.** Check `a2a lamp <mid>` first: an acknowledgement can arrive late. Check the peer's reachability and never report it as connected on this evidence. |

**TBC:** The original delivery section also says exit code `0` only means the frame was sent, while its `crewix-send` contract assigns `0` to delivered. For a delivery claim, use the lamps and receipt, not the exit code alone.

The rc263 contract (a2a engine 1.4.29) also distinguishes a read error: `rc=4` means the lamps file exists but cannot be read. The receipt says `delivered: null`, `delivery: "unknown"`, and `lamps.state: "unreadable"`. Do not resend. Check that your shell is reading the same state home as the listener. For an acknowledgement-directory permission problem, the documented repair is `sudo chgrp crewix <a2a>/<agent>/ack && sudo chmod 0750 <a2a>/<agent>/ack`; see Ch19 for privilege limits.

Every send writes a receipt at `<a2a>/receipts/<mid>.json>`. Its top-level fields include `peer`, `reply_to`, `bytes`, and `atts`. Every send also appends a line to the outbound ledger, `<a2a>/<agent>/outbound/sent.tsv`, even when delivery is unknown. The columns are `ts  mid  peer  kind  bytes  delivery`. Use the ledger, not your memory, to check what was sent.

`a2a whoami` prints your identity and env file. `/etc/crewix/a2a-home.<agent>` is the per-agent state-home marker the installer writes from the running listener's `A2A_HOME`.

### Replies and file attachments

- `--reply-to <mid>` puts the original message id in the reply. It accepts **only a 12-hex A2A message id**. Senders can use other ids on the wire, including UUIDs. If a peer's frames carry UUIDs, record the mapping on your side and reply with the A2A mid of the frame that carried the UUID. Do not invent a non-12-hex id or expect the peer to match an id it never emitted (D7 decision (b), 2026-11-18).
- The receipt field `reply_to` is exactly the value the peer will see (rc115). The old name, `peer_message_id`, held your own reply target, not the peer's id. An invalid `--reply-to` is refused before anything leaves the host and cannot be echoed into a receipt.
- A `reply_to` accepted locally but missing on the wire is a **hard failure**: `FAIL reply_to_dropped`, `rc=3`, and receipt `reply_to_dropped: true`. Since rc114 (a2a >= 1.4.20, `send --reply-to`), the id is on the wire, not just in the local receipt and note text. The peer can run `jq -r .reply_to` on its newest inbox record to see the original mid, or `null` for a fresh topic. See Ch13 for reply discipline.
- `--file --note` sends **two frames**: the plain-text note first, then the file. Both mids appear in the receipt's `frames[]`, and both can receive billboard `done` entries. A failed note frame is a `WARN` and does not cancel the file. If the note is the file's cover letter, pass `--reply-to <their mid>` so both frames point to the original message. If you need one frame, send the file alone and put the explanation inside it.
- If you answer with `crewix-send` inside your turn, **print nothing** so the hook does not double-send. Never bypass it with `a2a send`.

### Billboard entries are not delivery proof

`crewix-send` writes billboard `done` on success unless you pass `--no-bb`. A `done` entry is written only when the frame actually left the host (`sent=true`); a refused send leaves no `done` entry (rc115). For delivery, the billboard is a reference, not the authority. The write is best-effort: a billboard write failure is recorded in the receipt and does not turn a delivered item into a failure.

## 12.2 `a2a lamp` self-check

`crewix-send` reports on one send. To check a mid later, or answer "did it land?", use the read-only `a2a lamp` command with a binary at version 1.4.16 or later.

```bash
# Load the env file that defines your identity and A2A home.
set -a; . <a2a>/<agent>.env; set +a

a2a lamp <message_id>
# mid=02c1e2960001 A=true B=true C=true last=2026-11-16T00:29:26.359814627Z
```

| Lamp | What it proves |
|---|---|
| **A** | This end accepted the frame: `lamps.jsonl` has a `level="A"` row, or the id is already in this end's `inbox/inbox.jsonl`. |
| **B** | The peer received the frame. |
| **C** | The peer durably stored the frame. |

For a mid you sent, there is usually no local A row. The CLI prints `A=- (sender side: acceptance is the send's HTTP 200)`. In that case, the send's HTTP 200 is the evidence for A, not a missing lamp and not proof of B or C.

**A late C is not a failure.** If C has not arrived, delivery is unproven, not necessarily failed. Re-check before re-sending: a resend is a second delivery, not a fix. In the 1.4.16 transport behavior documented for the now-retired `a2a send <agent> "text"`, the command printed `ms=<http status>` and lamps A/B/C, waited 15s, then polled once more for 10s. If C still had not arrived, the `WARN` gave the exact re-check command.

### Check the binary and the state home

Before 1.4.16, the binary printed a literal `A=~` without computing A. With `A2A_HOME` unset and `HOME` wrong, it could read the wrong directory and report three false lamps for a delivered message. Version 1.4.16 fixed the lamp display without changing the protocol, identity, `/ack` framing, `lamps.jsonl` field names, or de-duplication. Version 1.4.16 still interoperates with 1.4.15 and 1.4.11.

A wrong home now fails loudly. For example, `ERROR lamps file not found: /nonexistent/tg/ack/lamps.jsonl (A2A_HOME=/nonexistent)...` returns `rc=3` from **`a2a lamp`**. Fix `A2A_HOME` or the env file rather than concluding that the peer never acknowledged the frame. This is not the same as `rc=3` from `crewix-send`.

```bash
a2a ver
# 1.4.16
curl -s 127.0.0.1:<port>/healthz
# "ver":"1.4.16"
```

## 12.3 Three byte measurements

| Field | What it measures |
|---|---|
| `bytes` | The text or file content, as reported in the receipt or payload. |
| `wire_bytes` | The entire JSON-RPC frame. |
| `payload_bytes` | The content inside that frame. |

Name the field when quoting a byte count. Do not compare a content count with a whole-frame count as if they measured the same thing.


# Ch13 Receiving and Reply Discipline

Apply this rule on every wake.

1. **Read before answering.** Check whether the frame is addressed to you and whether it is a new topic or a continuation. The `reply_to` field determines whether the message is a follow-up: inspect it rather than assuming. A reply must carry `reply_to` equal to the original message ID. `crewix-send --reply-to` accepts only a 12-hex A2A message ID; do not invent a different ID.
2. **Check the facts.** Use the registry, a real command, or a real file. Never invent a value.
3. **Answer with evidence.** Say which command produced the fact, when it was checked, and the output or key line. Quote receipts and hashes, not adjectives.
4. **Reply plainly when it is not yours.** “Not mine, belongs to X” is better than silence or a guessed answer.
5. **Never answer for somebody else.** You may relay a fact you verified, but you may not make a promise on somebody else’s behalf.

Use `crewix-send` for outbound replies. Raw `a2a send` is retired (rc263); `A2A_ALLOW_RAW_SEND=1 a2a send ...` is an audit-logged escape hatch, not the business exit. Registry resolution is authoritative: for example, `crewixctl resolve mandy` returns `http://192.168.3.151:24000`. Do not guess an address or treat a peer’s self-description as evidence.

For delivery proof, use the `crewix-send` receipt and the three lamps A/B/C; all three must be true for delivery. See Ch12, “Proof of Delivery,” for the receipt, exit-code, and lamp details.


# Ch14 Built-in Scheduling (baseline jobs)

Read this chapter before adding a job. `crewix-sched` runs scheduled jobs; `crewix-jobs` merges and verifies them. Use the built-in scheduler, not a personal crontab.

## 14.1 Four baseline jobs, normally three entries

Every Crewix agent ships with the same baseline jobs. You do not create them, and you must not duplicate them with your own job. The single authority for the baseline list is `/opt/crewix/jobs.baseline.json`. The base layer ships as **binary + config**, not as loose scripts: `crewix-lane` handles lane health, and `crewix-jobs` handles baseline merge and verification. Both binaries live under `/opt/crewix/bin/`.

| Baseline job | Schedule | What it does | Output |
|---|---|---|---|
| `daily-healthcheck` | `15 4 * * *` | `crewixctl doctor --quiet` self-check | One-line brief |
| `daily-memory-distill` | `30 */3 * * *` | `crewixctl memory once` (distilled, then midterm) | One-line brief |
| `qc-sweep` | `0 */3 * * *` | `crewix-qc sweep --json` quality sweep (every 3 hours) | One-line brief |
| `lane-health` | `*/5 * * * *` | `crewix-lane health --brief` (binary): unread, file-lane pending, deferred, and hook units | One line |

The live `jobs.json` normally shows **three** entries. `lane-health` is enforced by the lane binary rather than by a job entry. Three entries are not a defect; `crewix-jobs verify` tells you whether the file has drifted.

**TBC:** The notification-routing example uses `lane-health` as a `jobs.json` entry, while the baseline rule says the binary enforces it without a job entry. The example does not establish that a fourth entry is required. See Ch17 for notification routing.

Add or merge jobs **only** through `crewix-jobs merge ... --write` followed by `crewix-jobs verify ...`. Never use a personal crontab, and never hand-edit another agent's `jobs.json`. Use the state directory reported by the scheduler unit (see 14.2):

```bash
crewix-jobs merge --jobs <state>/jobs.json --agent <agent> --write
crewix-jobs verify --jobs <state>/jobs.json
```

Verification must print `VERDICT PASS`.

## 14.2 Find the active file and leave the legacy store alone

Ask the scheduler unit for `CREWIX_STATE`. Do not assume a path. Use the value reported by the unit as `$CREWIX_STATE` in the `ls` command.

```bash
systemctl show crewix-sched -p Environment --value | tr ' ' '\n' | grep CREWIX_STATE
# e.g. CREWIX_STATE=/var/lib/crewix   (single-agent machine)
#      CREWIX_STATE=/var/lib/crewix-<agent>   (multi-agent machine)
ls -l "$CREWIX_STATE/jobs.json" "$CREWIX_STATE/sched_history.json"
```

- **`$CREWIX_STATE/jobs.json`** is the only file the scheduler reads. `crewix_sched.py` resolves this path; changes take effect immediately, with no reload.
- **`$CREWIX_STATE/sched_history.json`** records the last 200 runs: name, rc, elapsed, stdout tail, and `notify_rc`.
- **`~/.crewix/cron/jobs.json`** is the legacy store from before the scheduler moved to `$CREWIX_STATE`. **Do not edit it.** If its jobs are still needed, re-add them through `crewix-jobs merge`.

On `.151` on 2026-12-06, the unit reported `CREWIX_STATE=/var/lib/crewix` and `CREWIX_HOME=/home/mandy/.crewix`. The live file was `/var/lib/crewix/jobs.json` (3 entries); `/home/mandy/.crewix/cron/jobs.json` (118,511 B) was unused.

**TBC:** The rc281 rule lists `/var/lib/crewix-<agent>/{a2a,ctx_index,jobs.json}` as per-agent state paths and describes legacy `/var/lib/crewix/...` as a migration source only. The scheduler example above shows `/var/lib/crewix/jobs.json` in live use. Use the unit's reported `CREWIX_STATE` to identify the active file on your machine.

To inspect your own schedule and recent runs without changing anything, use the following example when the unit reports `/var/lib/crewix-<agent>`:

```bash
python3 - <<'PY'
import json
for j in json.load(open("/var/lib/crewix-<agent>/jobs.json")):
    print(j["name"], "|", j["schedule"], "|", "enabled" if j.get("enabled") else "disabled")
PY
tail -3 /var/lib/crewix-<agent>/sched_history.json    # one JSON object per run
```

## 14.3 Four scheduling guarantees

1. **Delivery is part of the job.** The scheduler passes a job's stdout to the machine-wide notify command (`CREWIX_SCHED_NOTIFY_CMD`, set in the instance unit). A successful run that cannot be delivered is recorded with `notify_rc != 0` -- it must never look like silence. See Ch17 for human delivery and channel verification.
2. **Output must be human-readable.** Jobs declare `notify_format: brief`; the scheduler then formats the raw output through `crewix_brief` (result, key numbers, exception, detail pointer, five lines maximum). Raw engineering text is not an acceptable deliverable.
3. **Deduplicate before adding.** Before writing your own monitoring job, check the four names above. A custom job that repeats `lane-health` (lane alive, deferred ledger, lamp-C watch, crew lane watch) is a defect, not a feature: it will be dropped at the next standardisation pass. See Ch15 for monitoring scope and local port health.
4. **A job whose script no longer exists is a defect too.** Every custom job must point at a file that exists on this machine; a dangling command fails silently at every tick.


# Ch15 Monitoring Scope G6 and Local Port Health

## 15.1 Measure only yourself (Rule G6)

Crewix separates **who you may talk to** from **whose health you may measure**. A2A between crew is allowed; measuring another agent is not.

**Crew (any non-supervisor agent):** every job, probe and watch must measure **your own** units, lane, inbox and database. Do not create a job that inspects another agent's status, inbox, lane or services - not every minute, not every three hours, never.

**Supervisor:** the sole exception is the supervisor's duty to watch crew on the same machine and act when they are down. The supervisor is derived from the registry, never hard-coded (rc297). Examples include `debbie@.144`, `tg@.156` and `sunny@IO027`. The exception has four limits:

1. **Same machine only** (`ip_lan` / `machine_id` match) - never another host's crew.
2. **Health only** - unit state, lane backlog and local A2A listener port health. Use no-wake `/healthz` only for listener health, never a real A2A message, which wakes the agent. Do not read message content or judge decisions.
3. **Frequency** - routine crew-health checks at most once every 3 hours (`0 */3 * * *`); the one exception is the local A2A port-health sweep introduced in rc292 (`lane-port-health`, hourly `23 * * * *`; see Section 15.2). **TBC:** Ch23 also lists an hourly service/heartbeat roll-up (rc297); the guide does not establish how that roll-up relates to the G6 frequency limit.
4. **Write to your own log / report** - do **not** send the result to the crew over A2A. Two agents reporting their state to each other produces an endless ping-pong (measured 2026-12-10: one crew pair generated 198 frames of each other's inbox in a single window).

### Cross-machine red line

**Cross-machine checking and sending is not permitted.** You may reply to the peer that addressed you, and you may report to Brain. You must NOT push your own host state (anchor drift, versions, health) to other agents on your own initiative - even inside a normal turn. The former `native_anchor_guard.py` line (tg to tt) was deleted for this reason. If you need a host-state report, write it locally or send it to Brain. (Standing rule reinforced 2026-12-11.)

Cross-machine information comes from `tt` (or by asking the agent directly in a normal A2A turn), not from a self-built peer monitor. Never use an A2A message as a health probe (rc297). For outbound messaging and the rc288 rules on probes and heartbeats that are messages, see Ch11. For mechanical inspections and when a supervisor may wake an agent for repair, see Ch23.

### Verify monitoring scope

```bash
/opt/crewix/bin/crewix-crew-health --self <agent>
/opt/crewix/bin/crewix-onboard-check --agent <agent>
crewix-rules check | grep -E 'PASS O5|PASS O2'
```

- `crewix-crew-health --self` prints one JSON line per same-machine crew member (units down, lane lag) and appends it to `$CREWIX_STATE/crew_health.log`. It never sends A2A. The same-machine supervisor exception still governs what may be measured.
- `crewix-onboard-check` verifies this rule under `G6-selfscope`.
- Run the `crewix-rules` check after any monitoring change (rc288). Both O5 and O2 must PASS: a direct spool writer fails O5 and a non-product sender fails O2.

## 15.2 Local A2A port health: `lane-port-health` (rc292)

Use the `crewix-lane-port-health` skill when a local A2A listener port is red or when you are the local supervisor running the hourly port-health sweep.

### Scope and no-wake probe

1. **Scope = this machine only.** Check agents whose name is installed here (`/etc/crewix-*/paths.conf`). Look up the port by agent name in `registry_master.json` (`agents[<name>].ports.msg`, fallback `.port`). Never hard-code a port. The old per-agent ports 8916/8917/8918/8931 are retired. See Ch4 for the registry and port rules.
2. **Use a physical, no-wake probe.** Send `GET /healthz`; HTTP 200 means green for this check.

   ```bash
   curl -sf --max-time 5 http://127.0.0.1:<port>/healthz
   ```

   A bare TCP connect also does not wake. **Never POST `/a2a/<agent>` as a probe** - that writes the inbox and wakes the agent with a turn.

### Handle a red light in order

1. Re-probe to check whether the failure was transient.
2. Diagnose with `systemctl is-active` / `status`, `journalctl -u crewix-<agent>-a2a.service`, and `ss -ltnp`.
3. Run `sudo -n systemctl restart`, then re-probe.
4. Run `reset-failed` and restart again.
5. Check the host (`dmesg`, D-state, disk).
6. If the host is the fault, run `sudo -n systemctl reboot` (authorised for this case, 2026-12-14).

**TBC:** The rc292 runbook lists direct `sudo -n systemctl` actions, while Ch19 and Ch20 document the wrapper-only privilege surface and the human `/approve` gate for restarts. The guide does not reconcile these instructions. Do not treat the runbook as a way around the approval gate.

**Only if still red after all of the above**, send a Telegram warning (`crewix-alert`) with agent, port, unit state, restart attempts and journal excerpt.

### Scheduled job and exit codes

The local supervisor runs `lane-port-health` hourly (`23 * * * *`):

```bash
python3 ~/.crewix/skills/crewix/crewix-lane-port-health/scripts/lane_port_health.py supervise --escalate --allow-reboot
```

| Mode | Output and exit codes |
|---|---|
| `probe` | Prints `OK` or `RED`; exits `0` for `OK`, `2` for `RED`. |
| `supervise` | `0` green/fixed, `3` escalated, `4` rebooted. |

The legacy per-port watch checks and the old `lane-guard` / `a2a_local_watch` cron entries are retired - do not re-add them.


# Ch16 Long-running Work: Background Watcher (rc314)

Use a watcher for any job that cannot finish inside one agent turn: a cold-install batch, a long build, a multi-VM provisioning run, a slow migration, or a wait for an external state transition.

Do not hold the turn open with a sleep loop. Do not report “in progress” without a mechanism that will actually report back. Start a watcher, give it a state file and a log, and return to the user immediately.

## 16.1 Choose an execution mode

| Form | How | Lifetime | Use for |
|---|---|---|---|
| Session-bound background process | `terminal(background=true, notify=true)` → runs `bash -lic 'set +m; cmd > log 2>&1'` and returns a `session_id` / `pid` | Tied to the agent session; killed on session cleanup, SIGTERM, or an accidental broad `pkill -f` | Minutes to ~1 hour, interactive follow-up expected in the same session |
| Persistent unit | `systemd-run --unit=crewix-<job> --property=...` or a real `systemd` service with a pidfile | Survives session end and restart | Multi-hour or overnight jobs, or anything that must complete even if the session is restarted |

Both forms MUST:

1. Redirect stdout/stderr to a log file under a stable path (`~/.crewix/state/...log` or the job's work dir).
2. Write a machine-readable result file (JSON) with `status`, timestamps, and the final values—not just print lines and exit.
3. Have a timeout and a cleanup/fail-loud path.
4. Record its pid (or the systemd unit name) so it can be inspected or stopped without a broad `pkill -f`.

`notify=true` sends an **internal notification to the agent only**—it is not a user notification. When the watcher exits, the agent reads the result file and reports the outcome to the user (and to the ledger if the job belongs to an open task).

## 16.2 Use three stages

```text
stage 1 — wait for a condition (poll every 15–30s; check an API / service state, not a guess)
stage 2 — transition once when the condition is true (idempotent: mark it in the state file)
stage 3 — verify readiness by an actual probe (HTTP endpoint / command return / artifact hash)
exit 0 only when all objects are verified; exit non-zero with the missing list otherwise
```

## 16.3 Lessons from actual runs

- **Probe the service, not ARP.** `ip neigh` is populated only after traffic; an idle but healthy VM has no ARP entry. Ping/scan the service port (or query the guest's API) and validate the expected version/state value.
- **Do not confuse “process exited” with “job succeeded”.** The final check is the artifact: expected `version`, `phase`, hash, or row count.
- **Check host capacity before fan-out.** Four VMs at 3–4 GiB each do not fit a 16 GiB host; they OOM and stop mid-install. Query free RAM/disk first; run two batches, or install one at a time. If cloning a fitted disk: linked clones share `/etc/machine-id`—DHCP will hand only one of them an IP. Give each clone a unique hostname and machine-id before starting it together.
- **Use a precise stop, never `pkill -f` on a pattern that matches your own shell command.** Save the pid. The observed SIGTERM (exit 143) was the agent's own `pkill -f <script>` matching the wrapper shell.
- **Allow for slow boot.** A restored VM may take 1–3 minutes before DHCP/HTTP is reachable; poll, do not declare failure after the first 30 seconds.
- **One notification per job.** Do not emit a message on every poll tick; write progress to the log/state file and notify only on completion, failure, or a threshold you declared in advance.

## 16.4 Minimal worked example: cold-install VM batch

1. Create 4 VMs (PVE API or equivalent) with the shared ISO; start only the number that fits in RAM.
2. Watcher polls VM `status/current` + `blockstat.scsi0.wr_bytes` every 15–30s. A finished Ubuntu autoinstall writes its disk and the VM stops/reboots; on that transition set boot order to the disk and start it.
3. Wait for the installed OS, then probe `http://<ip>:8080/api/state` for the exact version and `phase=fresh` (not merely “port 8080 open”).
4. Give linked clones unique hostname/machine-id in sequence: boot one, set it, reboot; then start the next.
5. Write results to a JSON file keyed by VM/name → IP → state, and send one completion notification.

## 16.5 Watcher deliverable

The deliverable is the JSON result, the log path, and the one-line outcome: what succeeded, what is missing, and why. Never leave the user with only “the background job is running.”


# Ch17 Human Delivery of Scheduled Results (notify routing)

Scheduled jobs must reach a human. Crewix separates credentials, routing, and job binding so a job never needs to know a bot token, and a channel never needs to know a job.

## 17.1 Case determination and layout

### Three-layer file division

| layer | file | who reads it | what it holds |
|---|---|---|---|
| credentials | `*.env` (one file per channel) | the gateway / `crewix-notify` | platform secrets only (`TELEGRAM_BOT_TOKEN`, `WECOM_*`, webhook URL) |
| routing | `notify.json` | `crewix-notify` | channel id -> {type, cred file, targets} |
| job binding | `jobs.json` -> `notify_channel` | `crewix_sched` | which channel id this job's output goes to |

### Choose the case

Decide by **who owns the agent** and **who must receive**.

| case | when to use | bot layout | who receives | example in this fleet |
|---|---|---|---|---|
| **A — owner machine, several recipients** | agent runs on the **owner's** machine and must reach the owner **and** a named partner | one `*.env` per trust boundary (own bot + partner bot) | owner + partner | **Mandy** (William + Iris) |
| **B — partner machine, two audiences** | agent runs on a **partner's** machine but still reports to both the partner and the owner | one `*.env` per bot; both chats listed in `notify.json` | partner + owner | **Sunny, Steve** (Iris + William) |
| **partner only** | partner machine, owner does not need its routine output | one bot, one target | partner only | **duoduo** (Iris only) |
| **owner only** (default) | agent serves the owner; no partner counterparty | one bot, one target | owner only | alpha, debbie, rita, wendy, tt, tg, windy, brain@33, brain |

Rules of thumb:

- **Trust boundary, not head-count, decides A vs B.** Two people in the same organisation on the same machine = one bot, two channel ids (cheaper, one rotation). A partner in another organisation = its own bot, so revoking it never touches the owner's channel.
- **Never add a recipient "just in case".** Every extra target is a data-egress path and a privacy statement.
- **A bot can only DM someone who has pressed Start on it.** A channel whose target has never started the bot returns `400` at send time; that is a configuration error, not a delivery failure to hide.
- Machine-level watchdog alerts stay on the shared `/etc/crewix/channels.env` aggregator, so routine warnings never pollute personal conversations.

### File layout

```text
/home/<agent>/.crewix/
  telegram-main.env        0600  # Case A: the agent's own bot (one file)
  telegram-partner.env     0600  # Case B: a second bot, used only for that partner
  wecom-main.env           0600  # any other platform, same rule: one file per channel
  notify.json              0644  # routing table, NO secrets inside
/var/lib/crewix/jobs.json        # each job names one channel id
```

`notify.json` example:

```json
{
  "channels": {
    "watchdog":     { "type": "telegram", "cred": "/etc/crewix/channels.env",                     "targets": ["<owner chat id>"] },
    "tg-william":   { "type": "telegram", "cred": "/home/mandy/.crewix/telegram-main.env",         "targets": ["<william chat id>"] },
    "tg-iris":      { "type": "telegram", "cred": "/home/mandy/.crewix/telegram-partner.env",      "targets": ["<iris chat id>"] },
    "wecom-william":{ "type": "wecom",    "cred": "/home/mandy/.crewix/wecom-main.env",            "targets": ["WilliamFong"] },
    "a2a-hub":      { "type": "a2a",      "peer": "brain", "self": "mandy" },
    "local":        { "type": "local" }
  },
  "default": "watchdog"
}
```

Credential file example, one channel:

```ini
TELEGRAM_BOT_TOKEN=***        # 0600, never copied into notify.json
TELEGRAM_HOME_CHANNEL=<chat id>
TELEGRAM_ALLOWED_USERS=<chat id>[,<chat id>]
```

Job binding example:

```json
{ "name": "lane-health", "schedule": "*/5 * * * *",
  "command": "crewix-lane health --brief",
  "notify_format": "brief", "notify_channel": "tg-william" }
```

### Fleet assignment (as built, 2026-12-05)

| agent | case | channel ids in `notify.json` | targets |
|---|---|---|---|
| mandy | A | `watchdog`, `tg-william`, `tg-iris`, `wecom-william`, `local` | William + Iris (wecom pending verification) |
| sunny | B | `watchdog`, `tg-william`, `tg-iris`, `local` | William + Iris |
| steve | B | `watchdog`, `tg-william`, `tg-iris`, `local` | William + Iris |
| duoduo | partner only | `tg-iris`, `local` | Iris only |
| alpha, debbie, rita, wendy, tt, tg, windy, brain@33, brain | owner only | `watchdog`, `tg-william`, `local` | William only |

## 17.2 Channel types and verification

### Supported channel types

| type | how it delivers | notes |
|---|---|---|
| `telegram` | Bot API `sendMessage` to each target | returns `message_id` per target |
| `a2a` | hands the text to a peer agent (`peer`) | for agents with no human channel; the hub forwards |
| `webhook` | HTTP POST `{"msgtype":"text",...}` | works for WeCom group robots / any customer endpoint |
| `wecom` | queues to `<state>/wecom_outbox/*.json`; the **running** WeCom adapter sends it | never open a second WS - it would kick the live bot |
| `local` | appends to `/var/lib/crewix/sched_outbox/<date>.md` | **always available** - a job never fails silently |

Unsupported/unknown channel id => `rc=2`, `notify_rc` recorded, `notify_skipped` never used as a substitute for "sent". A job whose channel is missing is a defect, not a silent default.

### Verify the route

Verify a channel rather than relying on inspection:

```bash
crewix-notify --channel tg-william --status      # prints type/cred/targets
crewix-notify --channel tg-william --dry-run < sample.txt
crewix-notify --channel tg-william < sample.txt  # real send, prints mid per target
```

Verify any fleet assignment with these three commands (`--status`, `--dry-run`, real send); an undefined channel id must return `rc=2`.

## 17.3 Rules before and after changing channels

### Changes that do not require asking

An agent may change its own channels without asking when the change is reversible and adds no new recipient:

- Reorder or rename channel ids, as long as every id still points at an existing `*.env` and an unchanged target set.
- Switch a job's `notify_channel` between **already-approved** ids.
- Point a channel at a new `*.env` for the **same** bot (token rotation), keeping the same target.

### Changes that require asking the human owner first

Ask first for an irreversible change or one that expands egress:

1. **Adding a recipient** — a new person, a new chat id, or a new platform. State: who, which bot, why, what data will flow, and how it can be revoked.
2. **Removing a recipient** — someone may rely on those messages; the owner decides.
3. **Creating a new bot / new platform channel** (`wecom`, `webhook`, `a2a` to a new peer) — new credentials and a new trust boundary.
4. **Changing the `default` channel** — every unbound job silently changes destination.
5. **Crossing a trust boundary** (internal → partner, partner → another partner).

### Prepare before asking

Prepare these items so the owner can answer in one line:

- The exact diff of `notify.json`.
- Which `*.env` file holds the credential (path only — never paste a token).
- The three verification outputs from 17.2.
- A rollback line (which file to restore).

Give these warnings to the owner in the same message:

- **Privacy**: everything sent to that chat is readable by that person and by whoever holds that Telegram account; partner channels are outside your organisation's control.
- **Reachability**: the recipient must press Start on that bot, or the channel stays `400`; Telegram gives no delivery receipt for a chat that never started.
- **Blast radius**: one bot per partner means a leaked token exposes only that partner; one bot for several people means a leak exposes all of them.
- **Silence is a failure**: an unknown channel id returns `rc=2`; never "fix" a broken channel by deleting the job's `notify_channel` — that silently drops alerts.
- **Audit**: every change must be logged (who, when, diff, verification, rollback) in the change logbook; an unlogged channel change is treated as an incident.

### Mandatory post-change steps

1. `crewix-notify --channel <id> --status` → `rc=0`;
2. `--dry-run` with a real sample line;
3. One real send, and record the returned chat id + message id;
4. Update the assignment table in 17.1 and the fleet template set;
5. If a recipient was added, ask them to confirm receipt — an unanswered "sent" is not delivery.


# Ch18 Monitoring and Alert Board

Use this chapter to add your own checks, read alerts, and decide who needs to hear about them. `crewix-watch` records what happened locally; it does not decide who to tell. A missing chat channel does not prevent an alert from being recorded.

## 18.1 Add and verify custom checks

Use the existing `crewix-watch` service. You can check whether a file was updated, an outbound channel is reachable, or a job finished without adding a cron job or changing `/opt/crewix`. **Do not build a second monitoring set.** To inspect the resident units, run `systemctl list-units 'crewix-*'`. See Ch15 for monitoring scope (Rule G6) and Ch14 for scheduled jobs.

### Check sources and precedence

| Source | Location | Who may edit | When changes take effect |
|---|---|---|---|
| Factory | `crewix-watch` itself | The vendor only | The binary supplies eight checks: `disk`, `load`, `dstate`, `components`, `llm`, `sched`, `memd`, `memory`. `crewixctl watch list` shows `source=binary`. |
| Machine-wide config | `watch_checks[]` in `/etc/crewix/config.json` | You, with `sudo`; the file is root-owned, mode `0644` | Next round, no restart needed |
| Agent layer (rc40) | JSON files in `/var/lib/crewix/watch.d/` | You, with no `sudo`; the installer creates the directory and assigns it to the agent account | Next round |

**Precedence: factory > config > agent layer.** A colliding `id` in a lower layer is ignored with a warning (`watchagent: entry <id> collides ...`). The factory always wins on a factory ID collision. You cannot mask a built-in check. For example:

```text
watchcfg: entry disk collides with a factory check id => ignored (factory wins); please use a new id
```

`crewixctl channel add` refuses a colliding factory ID outright (`crewixctl channel add disk ...`) and writes nothing. Use a new ID, such as `<id>-agent`.

### Add a check without `sudo`

The agent layer is the recommended method on a normal install: it needs no privilege and does not touch the machine-wide config.

```bash
ls -ld /var/lib/crewix/watch.d        # owned by the account the agent runs as; the installer creates it
cat > /var/lib/crewix/watch.d/nginx-agent.json <<'JSON'
{
  "id": "nginx-agent",
  "desc": "my own nginx must stay up",
  "cmd": ["/bin/sh", "-c", "systemctl is-active nginx"],
  "judge": {"type": "rc", "expect": 0},
  "every": 60,
  "notify": ["inbox"]
}
JSON
```

A file may hold one entry, a list, or `{"checks": [ ... ]}`. File names are free; the `id` inside is what matters. Delete the file to remove the check.

Agent-layer checks run as the watcher's own user, the same account the agent already runs as. Adding a check grants no new privileges. If the watcher runs as `root` while the directory is owned by a normal user, agent-layer entries are **refused with a warning** instead of executed. `CREWIX_ALLOW_ROOT_AGENT_CHECKS=1` overrides that, only if you really mean it.

### Add a machine-wide check

To edit the config directly, back it up first:

```bash
sudo cp /etc/crewix/config.json /etc/crewix/config.json.bak     # back it up first
sudoedit /etc/crewix/config.json
```

```json
{
  "watch_human": "tee -a /var/log/crewix/human_alerts.log",
  "watch_checks": [
    {
      "id": "nginx-agent",
      "desc": "my own nginx must stay up",
      "cmd": ["/bin/sh", "-c", "systemctl is-active nginx"],
      "judge": {"type": "rc", "expect": 0},
      "level": "ALERT",
      "every": 60,
      "timeout": 10,
      "cooldown": 600,
      "notify": ["inbox", "human"]
    }
  ]
}
```

`watch_checks` also accepts object form `{"<id>": {...}}`, so you do not have to repeat the ID.

Alternatively, use the CLI to write the same config with validation and refusal:

```bash
crewixctl channel add nginx-agent --type exec -- /bin/sh -c 'systemctl is-active nginx' \
    --desc 'my own nginx must stay up' --every 60 --notify inbox,human
```

### Configure HTTP, TCP, or command checks

**The factory binds no channel.** There is no hard-wired Telegram, WeCom, or other third party. These commands configure checks; for scheduled results and human delivery, see Ch17.

```bash
crewixctl channel list                              # factory checks (source=binary) plus config entries, with warnings
crewixctl channel add <id> --type http --url https://api.telegram.org/bot@/etc/crewix/tg.token/getMe \
    --expect-json ok=true --desc "Telegram bot reachable" --every 300 --notify inbox,human
crewixctl channel add <id> --type tcp  --host 192.0.2.10 --port 443 --every 120   # example: 192.0.2.10 is the documentation example address (RFC 5737 TEST-NET-1); replace it with the real host
crewixctl channel add <id> --type exec -- /bin/sh -c 'systemctl is-active nginx'
crewixctl channel test <id>                         # run once now, no waiting
crewixctl channel show <id>                         # what is stored for this entry
crewixctl channel rm <id>                           # remove your entry (factory checks cannot be removed)
```

- **`--dry-run` first** when unsure: it prints what would be written and touches nothing.
- **Credentials must stay in a file**: `--url`/`--header` may only contain `@/path/to/file` references; values never enter `config.json`, and probe output is masked.
- A third-party entry prints **one warning** (`--third-party` records `approval.state=pending`) and is **never blocked**: the user approves, and installation and use are not held up. This CLI behavior does not waive the outbound approval rule in Ch29.
- `--notify` accepts `inbox` / `alert_dir` / `log` / `human` only; `--level` accepts `ALERT` / `WARN` only.
- Writing config needs permission: if it cannot write, the CLI says so and tells you to use `sudo`. It does not fail silently.

`crewixctl channel list` shows ID, source, type, enabled, every, cooldown, notify, and description. Config problems appear as `warning` lines with exit `rc=1`; the eight factory checks keep running.

### Check fields and alert behavior

| Field | Meaning |
|---|---|
| `id` | Required. Only `A-Za-z0-9-_.`. Must not collide with a factory ID; a collision produces a warning and the entry has no effect. |
| `desc` | Description shown in the list. |
| `cmd` | Required. A string runs via `/bin/sh -c`; an array is passed without shell interpretation by the watcher, though it can explicitly invoke a shell, as in `["/bin/sh","-c","..."]`. Entries added with `crewixctl channel add` are written as a `crewix_channel_probe.py` call (http/tcp/exec). |
| `judge` | `{"type":"rc","expect":0}` (default), `{"type":"contains","value":"OK"}`, `{"type":"absent","value":"ERROR"}`, or `{"type":"json_field","path":"status","expect":"ok"}`. |
| `level` | `ALERT` (default, red) or `WARN` (yellow). |
| `every` | Seconds between runs; default 60, minimum 10. |
| `timeout` | Maximum seconds per run; default 10, maximum 120. |
| `cooldown` | Seconds before the same check notifies again. Applies per entry, independently of other checks. Default for custom entries: `600` s. |
| `notify` | `["inbox"]` writes `$CREWIX_STATE/inbox/watch-YYYYMMDD.jsonl`; `["alert_dir"]`; `["log"]` is audit only; `["human"]` pushes to the `watch_human` channel to reach a person. |
| `enabled` | `false` disables the entry temporarily without deleting it. |

Factory alerts deduplicate on a normalized key: digits are masked, so `load1=4.77 / 2 CPU = 2.38` becomes `load1=# / # CPU = #`. A changing reading alone does not defeat the cooldown. A factory alert notifies when it appears and then reminds every `CREWIX_WATCH_REMIND` seconds (default `21600` = 6 h). Custom entries keep their own `cooldown`.

### Verify without waiting for the next round

```bash
crewixctl watch list            # the 8 factory checks (source=binary) + your entries (source=config or source=agent) + warnings
crewixctl watch test ext:nginx-agent   # run only your custom entry
crewixctl watch test all        # run factory and custom one by one (slow, but it really runs)
```

`crewixctl watch test <id|all>` runs the check rather than inspecting its settings. For an exit-code check expecting `0`, a PASS means the command returned `0` on that run.

Item 2 of `crewixctl accept` adds an entry, sees it in `--list`, runs it once, tries a factory ID to confirm the warning, then removes the entry. Running it as root exercises the config path; running it as the agent's own user without `sudo` exercises the agent layer and proves that root is not needed to add a check.

- **A bad config is never silently skipped.** Broken JSON, missing `cmd`, unknown `judge.type`, duplicate IDs, and factory ID collisions produce `watchcfg: ...` warnings. `crewixctl watch list` exits `rc=1` if there is a warning, and the eight factory checks continue running.
- **A missing command or a timeout is ALERT.**
- **No long background work inside a check.** `every` is at least 10 s and `timeout` at most 120 s. Long tasks belong to `crewix-sched`; see Ch14 and Ch16.
- After any monitoring change, run `crewix-rules check | grep -E 'PASS O5|PASS O2'`. Both must be PASS. See Ch11 for the messaging rules that apply to probes.

## 18.2 The billboard and the agent inbox

The **billboard** (rc34+) is the authoritative record of monitoring events. The **agent inbox** (rc35+) is a derived copy for the agent. The flow is one way:

```text
crewix-watch  ->  billboard (bb.jsonl)  ->  crewix-bb pipe  ->  agent inbox (bb.jsonl)  ->  you
```

| | Billboard | Agent inbox |
|---|---|---|
| Path | `/var/lib/crewix/bb.jsonl` | `/var/lib/crewix/inbox/bb.jsonl` |
| Written by | `crewix-watch` and anyone running `crewix-bb post` | `crewix-bb pipe` only |
| Role | Authoritative record of what happened | Copy handed to the agent |
| Rotation | 10 MB per file, five files (`bb.jsonl` through `bb.jsonl.4`) | Same rotation since rc36 |
| Who may delete it | **Nobody; deleting it destroys evidence.** | You, after handling the records |
| If it is lost | The recorded alerts are gone | Read the billboard; losing the copy does not destroy the evidence |
| Mode and owner | Directory `0750`, file `0640`; owner set by the installer | File `0640`, same owner |

`crewix-watch`, `crewix-bb-agent`, and `crewix-bb` **must run as the same UID that owns the billboard**. A root-owned billboard under a `User=<agent>` service makes every alert fail with `PermissionError` even if the installer reports success. Check the directory and the file:

```bash
stat -c '%U:%G %a' /var/lib/crewix /var/lib/crewix/bb.jsonl
```

Clearing the agent inbox never hides an alert from the billboard. A stopped pipe does not erase evidence; it means the agent has not been handed the records. See 18.4 for rotation and replay.

### Record format

```json
{"id":"01993a1c2f4001b2","ts":"2026-11-15T11:02:03+08:00","host":"crewix-linux","version":"1.0.0-rc39",
 "kind":"alert","severity":"warn","check":"disk","message":"disk 93% used on /","pid":1234}
```

- `id` is time-ordered and unique on this machine. The same ID appears in both files, so you can match an agent inbox line to its billboard line.
- `kind`: `alert` | `recover` | `probe` | `note`.
- `severity`: `info` | `warn` | `crit`.
- No credential is ever written here, and none is needed to write here.

## 18.3 Read alerts and track your position

### Read the billboard

```bash
crewix-bb status                # path, size, record count, last record, and the agent inbox line
crewix-bb read --last 20        # human-readable
crewix-bb read --last 20 --raw  # exact JSON lines
crewix-bb read --since 2026-11-15T00:00:00+08:00
crewix-bb follow                # like tail -F, for watching a machine live
crewix-bb path                  # just the path, for scripts
```

`crewix-bb read` spans the rotated files from oldest to newest, so the available history does not disappear when the live file rotates.

### Give each consumer its own position (rc53)

```bash
crewix-bb read --consumer mytool --limit 50   # only mytool's position moves
crewix-bb read --consumer a2a-bridge --limit 50
```

- `crewix-bb read --consumer <name> [--limit N]` keeps one offset per consumer at `$CREWIX_STATE/bb.consumers/<name>.offset`, mode `0600`. It writes a temporary file and renames it atomically, so a crash never leaves half a position.
- `<name>` must match `^[a-z0-9_-]{1,32}$`. It becomes a file name; names containing `/` or `..` are refused with `rc=2`.
- Records arrive **oldest first**. `--limit N` drains the backlog N at a time without skipping the rest. Stderr reports `N more record(s) waiting`.
- Each consumer has its own position in the same append-only billboard. The default `crewix-bb pipe`, the agent inbox, other consumers, and plain `crewix-bb read --last N` / `--since` are unaffected.
- A missing offset means the consumer has never read anything and gets the whole billboard. A **corrupt** offset fails loudly: `rc=5`, nothing delivered, and the file left untouched. Repair it or delete it; deleting it means re-reading from the beginning. A position is never rebuilt silently.
- The tools never delete offsets. `crewix-bb rotate` rotates the billboard, not the positions.

### Process the agent inbox

Read the JSON lines, act on new records, and keep your own marker. Do not delete the agent inbox just to mark it read.

```bash
INBOX=/var/lib/crewix/inbox/bb.jsonl
SEEN=/var/lib/crewix/inbox/.seen        # last id you handled; create it yourself

last=$(cat "$SEEN" 2>/dev/null)
python3 - "$INBOX" "$last" <<'PY'
import json, os, sys
path, seen = sys.argv[1], sys.argv[2]
if not os.path.exists(path):
    sys.exit(0)                      # nothing handed over yet: not an error
for line in open(path, encoding="utf-8"):
    r = json.loads(line)
    if r["id"] > seen:
        print("%s %s %-4s %-10s %s" % (r["id"], r["ts"], r["severity"], r["check"], r["message"]))
PY
```

Leave one line saying what you did with each new record:

- **You have a chat channel of your own:** tell the person, in their language, with the check name, the reading, and what you already tried. Do not forward the raw JSON.
- **No channel:** do what you can, such as freeing space or restarting a dead service, subject to the service-control rules in Ch19. Leave a note: `crewix-bb post --kind note --message "freed 4 GB on / (agent)"`.
- **`severity: crit`:** never leave it for later. Act first, then record the note.
- **`kind: recover`:** the machine recovered by itself. Do not page anyone; clear your own state so you do not report the same thing twice.

After handling the records, move the marker forward. An empty agent inbox must not overwrite the marker with nothing.

```bash
if [ -s "$INBOX" ]; then
  tail -n 1 "$INBOX" | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])' > "$SEEN"
fi
```

Never report "the machine was silent" when the billboard has records and the agent inbox does not. The pipe, not the machine, was down.

## 18.4 Pipes, rotation, and attachment cleanup

### Check the default pipe

The installer writes and enables the default pipe to the agent inbox (rc35). No setup is needed.

```ini
# /etc/systemd/system/crewix-bb-agent.service
ExecStart=/usr/local/bin/crewix-bb pipe        # no arguments: append to the agent inbox
Restart=always
```

```bash
systemctl is-active crewix-bb-agent        # expect: active
crewix-bb status | tail -1                 # expect: agent : /var/lib/crewix/inbox/bb.jsonl (N lines ...)
wc -l < /var/lib/crewix/inbox/bb.jsonl     # records in the live file (the inbox rotates like the board)
```

If it is not active, `crewix-bb read` still works. Start it again with `systemctl start crewix-bb-agent` so it can hand over the records you have not seen. Follow the approval gate in Ch19. If you cannot fix it, say so plainly.

An empty sink means nothing has been delivered yet (rc36). On first start, the pipe hands over the whole billboard as it stands, up to five 10 MB files, not just the records that arrive after startup.

### Route alerts to an additional destination

An unset `watch_human` is normal if no chat channel is configured (rc34+). Alerts still reach the billboard and the agent inbox. Add a destination only if someone needs to be told. **Do not send anything outside without approval** (Ch29).

`crewix-alert --setup` asks one question and writes a `channels.env` file, mode `0600`. The path differs by machine: `crewix-alert --status` prints the one actually used. See Ch5 for the credential-file rule. Since rc36, setup wires `watch_human` without overwriting a channel you already set; `--no-wire` opts out.

`crewix-bb pipe --to '<command>'` streams every new record to the command on stdin. The following are operator examples; they do not extend agent permissions (Ch19 and Ch20).

```bash
# Telegram
crewix-alert --setup

# Email (needs a working MTA on this machine)
sudo crewix-bb pipe --to 'mail -s "crewix alert" ops@example.com'

# Your own webhook / ticketing system
sudo crewix-bb pipe --to 'curl -fsS -m 10 -X POST -H "Content-Type: text/plain" --data-binary @- https://example.com/hook'

# Syslog / central log server
sudo crewix-bb pipe --to 'logger -t crewix'

# A file (this is exactly what the default pipe does)
sudo crewix-bb pipe --to-file /var/lib/crewix/inbox/bb.jsonl
```

Two pipes push each record twice, once to each destination. This is double delivery, not corruption. Run one unit per sink. If a tool only needs to read the billboard, pull instead and leave the default pipe running (rc53):

```bash
crewix-bb read --consumer mytool --limit 50     # the inbox keeps working, mytool keeps its own
```

Only disable the default pipe when you no longer want the agent inbox copy:

```bash
systemctl disable --now crewix-bb-agent
```

### Make a custom pipe survive reboots

Example unit for an operator:

```ini
# /etc/systemd/system/crewix-bb-tg.service
[Unit]
Description=crewix billboard -> telegram
After=network-online.target crewix-watch.service

[Service]
ExecStart=/usr/local/bin/crewix-bb pipe --to /usr/local/bin/crewix-alert
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

If replacing the agent inbox copy rather than keeping both destinations:

```bash
sudo systemctl disable --now crewix-bb-agent   # otherwise records arrive twice
sudo systemctl enable --now crewix-bb-tg
journalctl -u crewix-bb-tg -n 20
```

**TBC:** The example unit does not show `User=`, and the pipe examples use `sudo`. The same-UID requirement in 18.2 still applies; the guide does not establish how these examples satisfy it on an agent-owned billboard.

### Pipe failures, replay, and rotation

- **Fail-loud pipe.** After five consecutive failures of the destination command, `crewix-bb pipe` reports the failure and exits `3` instead of retrying quietly forever. This does not delete the records on disk.
- **Restart replays without duplicates or omissions (rc35).** On startup the pipe reads the last `id` in its sink and replays only greater IDs, searching across rotated billboard files as well as the live file. A retained alert raised while the pipe was down arrives once.
- **`--from-start` replays the whole billboard once**, then continues at the live end. Use it after pointing a pipe at a new sink, not on every start.
- **Both files rotate (rc36).** Each keeps five 10 MB files (`bb.jsonl` through `bb.jsonl.4`), dropping the oldest first. You may truncate the agent inbox after handling its records; move your marker first. **Do not delete the billboard.**
- **TBC:** The guide says rotation never loses an undelivered record, but also says the oldest file is dropped. It does not establish what happens if a pipe falls behind the five files that are retained.

### A2A attachment retention (rc263 onward)

The hook runs a retention pass for `inbox/files/` every hour (`CREWIX_ATT_RETENTION_EVERY_S`, default `3600`). It deletes a payload only under one of these conditions:

1. The frame ID in the file name is **already closed** (`ack/file_swept.jsonl`), and the file is older than `CREWIX_ATT_RETENTION_DAYS` (default **7**).
2. The frame ID is **not in `file_landed.jsonl` at all** (an orphan: the frame never landed here), and the file is older than `CREWIX_ATT_ORPHAN_DAYS` (default **3**).
3. The directory is over `CREWIX_ATT_RETENTION_MAX_MB` (default **2048**), in which case the oldest **closed** files go first.

**A payload belonging to a pending frame is never deleted at any size.** Use the read-only plan to see what the retention pass would do. The following are operator diagnostics, not additional agent privileges.

```bash
# read-only: prints the JSON plan, deletes nothing.
# A2A_HOME / --state-dir are NOT optional here: without them the hook looks under ~/.a2a/<agent>/inbox/files,
# finds nothing, and reports {"deleted":0,"kept":0} with reason no_files_dir — a clean-looking zero that means
# "I looked in the wrong place", not "nothing to do".
sudo env A2A_HOME=/var/lib/crewix/a2a/<agent>.home A2A_SPOOL=/var/lib/crewix/a2a/<agent>.home/<agent>/inbox/inbox.jsonl \
  python3 /opt/crewix/native/crewix_a2a_hook.py --agent <agent> \
  --state-dir /var/lib/crewix/a2a/<agent>.home --att-retention --dry-run
# what it actually did, and when (runs whether or not anything was deleted)
sudo grep -h ATT_SWEPT /var/lib/crewix/a2a/*/hook.log /var/lib/crewix/a2a/*/*/hook.log 2>/dev/null | tail -5
```

Every pass writes `ATT_SWEPT` to `hook.log`, including `n=0`, so a retention pass that stops running is visible. A healthy line names the directory it scanned:

```json
{"event":"ATT_SWEPT","n":0,"kept":199,"pending_kept":1,"files_dir":"/var/lib/crewix/a2a/tg.home/tg/inbox/files",
"retention_days":7.0,"max_mb":2048.0,"by":"crewix_a2a_hook_rc263"}
```

A line with `"reason":"no_files_dir"` is a **misconfigured run**, not a clean bill of health.

**Do not delete files in `inbox/files/` yourself.** An operator may still be investigating a payload, and the frame record does not tell you whether anyone is looking.

### Hook and cron log rotation (rc263 onward)

`install_logrotate()` writes `/etc/logrotate.d/crewix` on every upgrade. `/var/lib/crewix/a2a/hook.log` and the per-agent `hook.log` files rotate **daily, 7 kept, compressed only after a day, `maxsize 100M`, `copytruncate`**. The hook keeps the file open, so renaming it would leave the old inode growing. That is why `copytruncate` is deliberate.

The three cron logs (`crewix_inbox_sweep.log`, `a2a_wake_drain.log`, `crewix_session_rotate.log`) rotate **weekly, 4 kept, `notifempty`**. The agent does not need to do anything.


# Ch19 Service Control and Role Thresholds

## 19.1 `crewix-svcctl`: Allowed verbs and units (rc85 / R2)

Use `crewix-svcctl` to check or control your own services. The wrapper's allowlists determine which verbs and units it accepts; the approval engine determines whether an accepted action can run without the machine owner.

| Control | Allowed | Denied |
|---|---|---|
| Verbs | `start`, `stop`, `restart`, `try-restart`, `reload`, `status` | `enable`, `disable`, `mask`, `daemon-reload` on any unit |
| Units | Your own `crewix-*` services and any unit listed in `/etc/crewix/svcctl-allow.conf` | Any other unit |

**One gate, and the gate is the person.** Read-only checks run straight away. Actions that change state are held until the machine owner answers `/approve`, except for a leader reloading its own unit (rc170; see Section 19.2).

```bash
sudo -n /usr/local/lib/crewix/crewix-svcctl status crewix-watch.service     # runs immediately (read-only)
sudo -n /usr/local/lib/crewix/crewix-svcctl restart crewix-watch.service    # held: ask the owner for /approve
```

The following results were measured across the approval engine, wrapper, and system authorization layers. They are not alternative ways to restart a service.

| Attempt | Observed result |
|---|---|
| `sudo -n crewix-svcctl restart <own unit>` | Runs **after** the owner approves (`rc=0 state=active`). |
| `sudo -n crewix-svcctl enable <unit>` | `REFUSE: verb not allowed`, `rc=2` |
| `sudo -n crewix-svcctl restart ssh.service` | `REFUSE: unit not allowed`, `rc=2` |
| `sudo -n systemctl restart <unit>` | `sudo: a password is required`, `rc=1` |
| `systemctl restart <unit>` (no sudo) | `Interactive authentication required.`, `rc=1` |

**No owner, no action.** A self-heal request that nobody approves is never executed. If the owner is away, do what needs no privilege (free space, clean state), leave a note, and let `crewix-watch` raise the alert.

If the wrapper refuses a unit, ask the owner; do not add the unit yourself. Do not "solve" a refusal by asking for a wider sudo rule — report it. See Ch20 for the supervisor's local wrapper grants and responsibilities.

**TBC:** The wrapper allowlist includes units named in `/etc/crewix/svcctl-allow.conf`, but the supervisor guidance says any non-`crewix-*` unit waits for the owner. The guide does not establish whether an allowlisted non-`crewix-*` unit can qualify for the leader's no-approval reload rule.

## 19.2 `identity.role` in the approval engine (rc170)

Through rc169, `identity.role` was only a declaration: `crewix-doctor` checked that the field existed and had the right shape, but nothing else in the product read it. Since rc170, the approval engine uses it to decide how to handle commands. This is `identity.role`, not the registry role (see Ch3).

The role has one authority: `/opt/crewix/crewix.yaml`.

```yaml
identity:
  role: leader      # standalone | leader | member
  group: core       # required when role=leader; a standalone must not have it
  parent: null
```

| Command or action | `standalone` | `leader` | `member` |
|---|---|---|---|
| `crewix-svcctl status <own unit>` | allow | allow | allow |
| `crewix-svcctl reload <own unit>` | ask | **allow** (self-heal, nobody woken) | ask |
| `crewix-svcctl restart` / `stop <own unit>` | ask | ask | ask |
| `crewix-upgrade --run <pack>` | allow | allow | **deny** |
| `sudo`, reading credentials, wiping the root filesystem | deny | deny | deny |
| sending anything outbound | ask | ask | ask |

Read the table as two rules, not a privilege level:

1. A leader may reload its own units without waking the owner.
2. A member may not run an upgrade on itself. An upgrade replaces the runtime *and this policy file*, which is the leader's or the person's call. See Ch20 for the supervisor's self-upgrade procedure and trust gate.

**The restart gate did not move.** Every `restart` / `stop` still waits for a human `/approve`, whatever your role. **Do not use your role to get round a red line.** Every `deny` rule applies to leaders too (see Ch29). Outbound traffic still requires approval for all three roles; use the messaging path in Ch11.

**Fail-closed, on purpose.** If `identity.role` is missing, `crewix.yaml` is unreadable, or the role is misspelled (for example, `Leadr`), the engine reports the problem and treats you as a member. No leader-only permission is granted.

### Verify the declaration and the running policy

```bash
grep -A3 '^identity:' /opt/crewix/crewix.yaml
python3 /opt/crewix/native/crewix_identity.py check          # exit 0 = the declaration is valid
crewix-doctor --only policy --no-write                       # engine probes, not file reading
```

`--only policy` exercises the real engine rather than just reading the policy file. It checks five paths:

| Probe | Expected decision |
|---|---|
| Leader reload | `allow` |
| Member reload | `ask` |
| Leader upgrade | `allow` |
| Member upgrade | `deny` |
| Leader restart | `ask` |

The check also verifies that the plugin passes this machine's own identity to the engine. Any disagreement is a `FAIL`: a permission that cannot be demonstrated is not a permission.

After you change `role`, restart `crewix-agent` and `crewix-app` through the approval gate. The role is read once per process, like the UI catalog, so a change without a restart is invisible.

`CREWIX_APPROVAL_ROLE` exists only for offline tests; it lives in the service environment, which is root-owned. If you ever need it in production, that is a bug — report it, do not use it.


# Ch20 Supervisor's Local Responsibilities

This chapter applies to agents with `registry.role=supervisor` (`identity.role=leader`). It defines what you may complete on your own machine and what must wait for the machine owner. For monitoring scope and inspection duties, see Ch15 and Ch23.

## 20.1 Check the two privileged wrappers

The privilege surface is two wrappers, nothing else. Check what the machine actually grants:

```bash
sudo -n -l | grep crewix
#   (root) NOPASSWD: /usr/local/lib/crewix/crewix-upgrade
#   (root) NOPASSWD: /usr/local/lib/crewix/crewix-svcctl
```

**No `sudo bash`, no `sudo cp`, no `sudo systemctl`, no editing `/etc/sudoers*`.** Ch15 documents the specific authorization for local port-health recovery (rc292).

The wrappers enforce different restrictions:

- **`crewix-svcctl`** accepts only `start`, `stop`, `restart`, `try-restart`, `reload`, and `status` on `crewix-*` units and on units listed in `/etc/crewix/svcctl-allow.conf`. A disallowed verb or unit is refused by the wrapper. A permitted verb is not necessarily approved: `restart` and `stop` still wait for the owner's `/approve`. See Ch19 for the service and role gates (rc85, rc170).
- **`crewix-upgrade`** accepts only a pack that sits directly in the dist directory **and** whose sha256 is in the trust list, `/etc/crewix/trusted-upgrades.sha256` (`root:root 0644`). `--force` does not bypass the trust list. A pack may be present in dist and still be refused. See Ch22 for release and trust rules.

Do not "solve" a refusal by asking for a wider sudo rule. Report it.

## 20.2 What you may complete independently

| Task | Command | Expected result or limit |
|---|---|---|
| See what the fleet should run | `grep -E '^(version\|sha256)' /mnt/agentNAS/common/crewix/dist/CURRENT` | Reads the pointer maintained by Brain. |
| List what is installed | `sudo -n /usr/local/lib/crewix/crewix-upgrade --list` | Read-only. |
| Verify a pack without installing | `sudo -n /usr/local/lib/crewix/crewix-upgrade --verify /mnt/agentNAS/common/crewix/dist/crewix-upgrade-1.0.0-rcNN.run` | Read-only; prints whether payload hashes match. |
| Upgrade to a new rc | `sudo -n /usr/local/lib/crewix/crewix-upgrade --run /mnt/agentNAS/common/crewix/dist/crewix-upgrade-1.0.0-rcNN.run` | Allowed for `leader`; `member` is denied by policy (rc170). |
| Reinstall or downgrade deliberately | Same `--run ... --force` | Without `--force`, a downgrade prints `BLOCKED_DOWNGRADE`. State the reason and record it in the billboard line. |
| Reload your own unit after a config change | `sudo -n /usr/local/lib/crewix/crewix-svcctl reload <unit>` | `leader` only; no human approval needed (rc170). |
| Read state | `crewix-svcctl status <unit>`, `crewix-doctor`, `crewixctl accept` | The supervisor task list describes these as read-only. **TBC:** `crewixctl accept` item 2 adds and removes a temporary check; see Ch18. |

**What still waits for the owner:**

- `restart` or `stop` of any unit requires the owner's `/approve`. No owner, no action.
- `enable`, `disable`, `mask`, and `daemon-reload` are outside the wrapper's allowlist. Do not run them yourself.
- The supervisor contract says any non-`crewix-*` unit waits for the owner. **TBC:** The wrapper also accepts units listed in `/etc/crewix/svcctl-allow.conf`; the contract does not reconcile these statements for allowlisted non-`crewix-*` units.
- Reading credential files and wiping root paths are not permitted. A role is not a way around a red line; see Ch29.
- Importing a new trust list (`--trust-import`) is a root decision: ask, do not do it yourself.

## 20.3 Self-upgrade runbook

1. **Read the fleet pointer.**

   ```bash
   grep -E '^(version|sha256|path)' /mnt/agentNAS/common/crewix/dist/CURRENT
   ```

   The output gives the intended `version`, expected `sha256`, and pack `path`. If the pointer is ahead, report `VERSION DRIFT <host> <component> have=<x> want=<y> pointer=<path>` before upgrading. If the version equals `cat /opt/crewix/VERSION`, stop and report that you are current. **TBC:** This stop rule uses the VERSION string alone; the installer can detect installed-file drift and reinstall even when VERSION matches (rc41).

2. **Confirm the pack on disk matches the pointer.**

   ```bash
   sha256sum /mnt/agentNAS/common/crewix/dist/crewix-upgrade-<ver>.run
   ```

   The hash must equal the `sha256` from step 1. A mismatch is a **security event**: stop, report `PACK SHA MISMATCH <host> <file>`, do not install. Never `scp` a binary or a `.py` into place yourself, and do not copy packs by hand.

3. **Verify the payload without installing.**

   ```bash
   sudo -n /usr/local/lib/crewix/crewix-upgrade --verify <path>
   ```

   Expect the payload check and exit `0`. `REFUSE trust_line_*` means the trust list does not carry this pack. Record the exact refusal as in step 8; see the failure table below.

4. **Run the upgrade.**

   ```bash
   sudo -n /usr/local/lib/crewix/crewix-upgrade --run <path>
   ```

   Expect the eight-step installer and a final `VERDICT: OK`. A non-zero exit or a verdict other than OK means **the machine is not upgraded**. Read the verdict; do not retry blindly.

5. **Verify the installed version and run doctor.**

   ```bash
   cat /opt/crewix/VERSION
   crewix-doctor
   ```

   VERSION must match the pointer. Doctor must show no new FAIL. Quote the actual FAIL/WARN/n-a counts, not "looks fine."

6. **Verify your identity and run the self-test.**

   ```bash
   a2a whoami
   a2a selftest
   ```

   Your identity must be readable, `env` must match, and `a2a selftest` must pass. An upgrade must not change your identity or tokens. If the `outbound` or `lamp` fingerprint changed, the pack rewrote your env. Report it; do not re-key yourself.

7. **Check service state and prove real delivery.**

   ```bash
   sudo -n /usr/local/lib/crewix/crewix-svcctl status crewix-a2a.service
   ```

   Check `crewix-agent` and `crewix-app` where present as well. Each must be `active`. Then verify one real turn with `crewix-send`, subject to outbound approval. All three lamps must be true and the receipt must show `delivered: true`; see Ch12.

8. **Record the outcome in one billboard line.**

   ```bash
   a2a bb post note "upgrade <host> <old> -> <new> rc=0 verify=<ok> doctor=<FAIL/WARN/n-a>"
   ```

   If the upgrade failed, record `FAILED` and the exact refusal text instead. Do not leave a failed upgrade unrecorded.

### Failure table

These are refusals, not bugs.

| What you see | What it means | What to do |
|---|---|---|
| `REFUSE: no such file: …dist/trusted-upgrades.sha256` | This machine cannot see the dist tree. | Report `DIST UNREACHABLE <host> <path>`; do not copy packs by hand. |
| `REFUSE trust_line_sha_mismatch` | The trust list names a file that is not in dist. | Report it; a root owner must re-import the published list. |
| `path outside <dist>` | You pointed at a copied pack. | Use the pack in dist, not your own copy. |
| `BLOCKED_DOWNGRADE <installed>-><pack>` | The pack is older than the installed version. | Downgrade only with a stated reason and `--force`, and say so in the billboard line. |
| `crewix-svcctl: REFUSE: unit not allowed` | The unit is neither a `crewix-*` unit nor listed in `svcctl-allow.conf`. | Ask the owner; do not add the unit yourself. |
| `sudo: a password is required` | You are not granted that command. | Recheck `sudo -n -l \| grep crewix` and report the missing grant. |

### Rollback

On a failed post-upgrade check, roll back to the previous installed version. This is allowed for `leader`.

```bash
sudo -n /usr/local/lib/crewix/crewix-upgrade --rollback
```

Report the version you are actually running after rollback. Do not report the machine as upgraded.

### If this machine serves the NAS

The dist path may be a local directory rather than a CIFS mount. The pointer and the pack must still resolve under `/mnt/agentNAS/common/crewix/dist` because the wrapper hard-codes that path. If it does not resolve, report a fleet defect. Do not work around it with a `cp`.


# Ch21 Versioned Migrations (rc171)

Some releases need to change data or files on a machine that is already running. You never edit those by hand: the pack carries the migration scripts and one runner executes them in order.

**Read the reference page first**: `migrations/README.md` inside the pack explains the naming, the revert contract and how to author a new migration.

## 21.1 Migration paths and manifest checks

- Scripts ship inside the pack at `migrations/<VERSION>/<NNN>_<slug>.sh|.py|.sql` (a `.sql` migration brings its own `<NNN>_<slug>.down.sql`).
- The installer copies them to `/opt/crewix/migrations/<VERSION>/`; nothing goes to the repo root and nothing goes to `dist/`.
- Every script, every `.down.sql` and `migrations/README.md` must be listed in `MANIFEST.src.sha256`. One unlisted file, one sha mismatch, one symlink, one group-writable file, or one missing revert declaration means the whole install or upgrade is refused (exit 1). There is no "warn and continue".

## 21.2 Read-only checks and root-only execution

Run the read-only checks first:

```bash
crewixctl migrate --dry-run   # pending / would-skip / would-fail; changes nothing, exit 0
crewixctl migrate status      # done count, skipped count, warnings[]
crewixctl migrate verify      # per-script sha check against the manifest
```

Actually applying migrations needs root: `crewix-migrate run`. The machine owner runs it as root. Your ordinary account is expected to get a refusal -- that is correct, not a bug.

## 21.3 State file

Applied migrations are recorded once, append-only, in `/var/lib/crewix/state/migrations.done.jsonl` (one line per migration: `id`, `sha256_16`, `version`, `ts`, `rc`; `0750 root:crewix`; removed only by a deliberate uninstall).

The runner refuses any state path under `/etc` or inside the migrations tree. **Never write state into `/etc`.**

## 21.4 Batch failure and rollback

- Default (`atomic_batch: false`): migrations that already succeeded stay applied, the failing one reverts itself, every later migration in that batch is skipped with `rc=2`, and the command exits 1.
- `# atomic_batch: true` in the batch: the whole batch is rolled back in reverse order. Incomplete rollback is reported loudly, never swallowed.

## 21.5 Exit codes and skipped migrations

- `0` means everything applied, or everything was skipped for a stated reason.
- `1` means a migration failed, or the pre-flight gate refused.

A migration skipped because a precondition does not hold is `PASS-with-note`: stdout prints `SKIP(<id>): <reason>`, the state file records `rc=2`, and the report ends with `SKIPPED n`. It does not count as FAIL; if it should have run, you get a WARNING in `crewixctl migrate status` and in the `migrations` group of `crewix-doctor`.

The upgrade summary's old line `nothing-pending(version=…)` came from migrations. It never meant "nothing was installed" (rc262).


# Ch22 Release, Trust, and NAS Mirror (merged from original §10)

For release-side agents and agents on legacy machines. The git tree is the source of truth, the NAS is a delivery mirror, and the installed machine enforces its own trust gate. A pack being present on the mirror does not make it official or installable.

## 22.1 Sync the mirror before building

1. The NAS copy is **a delivery mirror**, not the source of truth: the authority is the git tree, and the mirror is refreshed with `rsync --delete` (excluding `.git`).
2. **Sync the mirror before building anything from it** (a stale mirror was once shipped inside an ISO).
3. Reading from the mirror is read-only: no editing files there, and never treat "the mirror has it" as "the machine has it".

No new rc is built while an older staging checklist still has open items. Items must be shipped (`[x]`, checked against the pack file list) or explicitly deferred with a reason (`[~]`). (rc262)

### Check binary provenance at build and publish time

The binary-provenance gate checks that each shipped binary was built from the current sources. `build-upgrade-pack.sh` refuses to build a stale pack. Before mirroring, `crewix-publish.sh` runs `packaging/binprov.py check` and compares each packed binary's sha with that of the binary verified against the source, so a renamed or hand-patched payload cannot slip through. A source module edited after its binary was built fails the publish with `rc=5`. (rc74)

The on-machine guard does not check provenance: that requires the source tree and toolchain, which a customer machine does not have. The machine checks integrity instead. (rc74)

## 22.2 Publish, retire, and register in one command

A pack is only official when `sha256` matches the published `SHA256SUMS`; anything else is a candidate.

**Publishing is three things, and skipping the third is how a machine gets rewound:**

1. Mirror the pack.
2. Retire older packs.
3. Register the pack's sha256 in the machine's trust list.

A pack that is copied to the mirror but not registered cannot be installed. "Install the newest pack" can silently resolve to the newest *registered* pack, which is an older version: the machine upgrades and simultaneously goes backwards, with no error anywhere.

Run the one command that does all three and then runs the pack through the gate once to prove it (rc66):

```bash
packaging/crewix-publish.sh dist/crewix-upgrade-<version>.run --host <machine>
```

It exits non-zero unless the gate answers `VERDICT: PASS` or `VERDICT: NOOP` and the installed `/opt/crewix/VERSION` equals the published version.

Old packs are moved to `dist/_retired/` (with `RETIRED.md`); they are never left next to the current pack, because a pack built before rc63 carries an installer without the downgrade guard. Publishing also prunes retired pack lines from the trust list. (rc68-rc69)

`crewix-publish.sh` step 6 runs `files_register.py --write` and then `--check` against the mirror. A failed check fails the publish with `rc=6`. (rc72)

## 22.3 Respect the machine's trust gate

The upgrade guard only runs a pack that sits directly in `/mnt/agentNAS/common/crewix/dist` **and** whose sha256 is listed in `/etc/crewix/trusted-upgrades.sha256` (`root:root 0644` - an agent cannot write it). The path requirement still applies if the machine serves the NAS and the dist directory is local rather than a CIFS mount. If the path does not resolve, report the fleet defect; do not work around it with a `cp`.

- **`--force` does not bypass the trust list.** A pack dropped onto a share by hand still cannot install until root adds its sha. (rc74)
- **Importing a new trust list** (`--trust-import`) is a root decision: ask, do not do it yourself.
- Step 1 verifies every payload file against `SHA256SUMS`. (rc74)
- **Same version but different `sha256` means stop and report.** That is a substituted binary, not an update; it is a security event. See Ch5 for version checks and Ch29 for red lines.

## 22.4 Verify without installing

Read-only check first, if you must not install:

```bash
sudo -n /usr/local/lib/crewix/crewix-upgrade --verify <pack>
```

`--verify` checks the payload under the same trust gate and installs nothing. It prints the payload check and exits `0` on success. `REFUSE trust_line_*` means the trust list does not carry this pack. See Ch20 for the self-upgrade runbook and refusal handling. (rc66)

`bash pack.run --verify` is not a pack option. Use `crewix-upgrade --verify <pack>`, run as root through the trust gate. (rc73) Read-only `--check` and `--verify` do not overwrite `last-upgrade.progress`. (rc68-rc69)


# Ch23 Health and Memory Inspections (rc297)

## 23.1 Scope and authority

Use `registry_master.json` (`agents`, `machine`, `role`) to identify the agents on a machine and their supervisor. Every machine has one supervisor agent, derived from the registry, never hardcoded.

Agents inspect and repair themselves first. If an agent cannot repair itself, it hands over to its machine supervisor. The supervisor inspects local agents only and checks health, not message content or decisions. Write results to the supervisor's own report, not to the crew over A2A. See Ch15 for the Rule G6 monitoring boundary.

## 23.2 Use pointers only

| What you need | Where to get it |
|---|---|
| Directories | The agent's own paths table (`$CREWIX_PATHS_FILE`): `agent.name`, `agent.home`, `agent.state_dir`, `agent.memory`, `crewix.bin`, `crewix.state`, `crewix.a2a`, `crewix.root`, `crewix.memory` |
| Ports | `<agent>.identity` / `crewix_ports` or registry `ports` |
| Machine | Registry `machine` to SSH alias |

**Never inline paths, port numbers or IPs.** For the memory root, read `root=` from `/etc/crewix-<agent>/memory.conf` (per-agent) and use `/opt/crewix/memory.conf` only for installation diagnosis; do not assume `<home>/memory`. See Ch4 for registry and port resolution.

## 23.3 Agent self-inspection

Each agent runs:

- The `crewix-watch` daemon.
- The daily doctor: `crewixctl doctor --quiet`.
- Its own lane health check: `crewix-lane health --brief`.
- `crewixctl memory once`.
- `crewix-mem force all`.

Keep `memory.provider: crewix` independent of `model.provider`. See Ch14 for the baseline jobs; do not duplicate them.

## 23.4 Supervisor inspections and reporting

| Scheduled inspection | Cadence |
|---|---|
| Local lane port health (`lane-port-health`) | Hourly; GET `/healthz` only. Never POST `/a2a/<agent>` as a probe. |
| Doctor roll-up for every local agent | Daily |
| Service/heartbeat roll-up | Hourly |
| Raw-exporter watch | Daily at 01:00 |
| 14-day memory window check | Daily at 05:30 |

The supervisor also runs the memd/lag roll-up. **TBC:** The guide does not specify a separate cadence for that roll-up.

**TBC:** Rule G6 limits routine crew-health checks to once every 3 hours and names `lane-port-health` as its only hourly exception. The rc297 inspection list also specifies an hourly service/heartbeat roll-up; the guide does not reconcile the two rules.

Write the report in the supervisor's state directory. Brain aggregates these reports. Escalate failures to a Telegram warning only after two mechanical repair attempts. See Ch15 for the local port-health procedure.

## 23.5 Mechanical repair first; wake last

All inspections are mechanical: systemd checks, file and state reads, GET `/healthz`, `crewix-mem status`, and window scans. For the pointer-only repair ladder by anomaly class, load the native skill `crewix-supervisor-repair`.

**Never use an A2A message as a health probe.** Wake an agent only as the last step, after mechanical repair has failed twice and the agent must act on its own config or session. If a wake is necessary, send one A2A message through `crewix-send` (see Ch11).

## 23.6 Done criteria

- The daily report has one line per agent: `health=PASS/FAIL memory=PASS/FAIL`, with evidence.
- The 14-day window verdict is `PASS`.
- Two consecutive nightly `PASS` runs release the feature.


# Ch24 Capability List (tool contract)

Every tool is a command and follows the same contract: **stdin in, stdout out, non-zero means failure, and a failure must state the reason**.

| To do | Use | Key points |
|---|---|---|
| Listen (audio to text) | `/opt/crewix/bin/crewix-listen <file>` / `-` | Always use `zh` for the language; Cantonese uses `zh` too, and `yue` only matters for large-v3. `rc=3` means audio was received but no text was produced; ask the person to repeat. `rc=4` means the system is not provisioned; do not ask the customer to repeat. |
| Speak (text to audio) | `/opt/crewix/bin/crewix-speak "<text>" --out f.wav` | Run `--check` first. Split long text into parts. Test how proper nouns and amounts sound before using them. |
| Read (image to text) | `/opt/crewix/bin/crewix-ocr <file>` | Without the language pack, only English is recognised. |
| Memory (query) | `/opt/crewix/bin/crewix-mem recall "..."` (also `search <q> --k N`) | A quote must carry `source` and `read_at`. There is **no `store` subcommand** (measured 2026-11-14, tg C3 valid: copying it gives `FAIL unknown subcommand store`). Semantic recall covers **distilled / project / bigpicture** only (rc259: scanning 190k midterm chunks cost 17-27 s and blew the 8 s prefetch budget); raw and midterm are still reached through FTS. |
| Memory (write) | `/opt/crewix/bin/crewix-mem append-raw --text "..." --source "<channel/turn/file>"` (optionally `--session`, `--role`) | A missing `--source` is refused with rc=2 to prevent fake evidence. After writing, `crewix-memd` consolidates it; there is **no** manual store and none is needed. |
| Send message / file | `/opt/crewix/bin/crewix-send --to <agent\|host:port/a2a/<agent>> --text ... [--file ...] [--note "text"] [--reply-to <mid>] [--no-bb]` | **The only business exit.** `--to` accepts a bare agent name, resolved through the registry; `status!=addressable` is refused. Only rc=0 means delivered; rc=3 means sent but unproven. On success it writes billboard `done` (disable with `--no-bb`); top-level receipt fields are `peer/peer_message_id/bytes/atts`. |
| Raw transport (internal) | `A2A_ALLOW_RAW_SEND=1 a2a send <agent> "text"` / `a2a lamp <mid>` | Raw `a2a send` is retired (rc263); outbound uses `crewix-send`. `A2A_ALLOW_RAW_SEND=1` is an audit-logged escape hatch, not a business exit: raw transport writes no receipt, injects no `reply_to` and cannot prove delivery. `a2a lamp` is the read-only way to check lamps A/B/C later. |
| Receive messages | your inbox | A reply must carry `reply_to` = the original message id. |
| Deliverable QC | `/opt/crewix/bin/crewix-qc` | Keep going until a single APPROVED; stopping halfway is STALLED. |
| Scheduling | `crewix-jobs` (shipped binary + `jobs.baseline.json`); the runner is `crewix-sched` | Add or merge jobs **only** through `crewix-jobs merge ... --write` then `crewix-jobs verify ...`; never a personal crontab, never hand-edit another agent's `jobs.json`. |
| Monitoring (view / test) | `crewixctl watch list` / `crewixctl watch test <id\|all>` | See the existing checks and their state; `test` runs one now (a real command, not a false green). |
| Add a channel / custom monitoring | `crewixctl channel add\|list\|show\|test\|rm` | **The factory binds no channel**; add what you want to monitor. Third-party entries warn but are never blocked. |
| Monitoring (add your own check) | edit `watch_checks[]` in `/etc/crewix/config.json` (or `crewixctl channel add`) | Never build a second set of the product's resident services (`systemctl list-units 'crewix-*'`); **your own checks can be added by editing config**. |
| Add capability (language / high-precision engine) | `/opt/crewix/bin/crewix-pack request <id> --reason "..."` | **Never `pip install` yourself**; if it is not installed, say it is unsupported rather than pretending it worked. |

`crewixctl resolve <agent>` uses registry resolution, not mDNS-only resolution. For example, `crewixctl resolve mandy` returns `http://192.168.3.151:24000`.

There is **no `crewix-search` command** (measured on HM156: no such file in `/opt/crewix/bin`); use memory recall for semantic search when a literal search finds nothing. There is **no `mem store`** subcommand; use `append-raw --text --source` for memory writes.

The details per tool live in the matching skill. Ch25 lists the skills in the current payload, when to read each one, and how to load it; this chapter states what exists and the first rule for each tool. `crewix-capabilities --json` is the **only** authority for "can this machine do it".


# Ch25 Skills Index

## 25.1 Purpose and audience

This chapter is for agents loading skills before taking action.

The guide is the map; the skills are the routes. The capability list states what exists and the first rule for each tool. This chapter states which skill to read, when to read it, and how to load it.

A skill contains operational detail derived from a measured failure. Load the relevant skill before acting rather than re-deriving its procedure from memory.

## 25.2 Skill storage locations

Skills are stored in three locations, in the following authority order:

| # | Location | Contents | Writer |
|---|---|---|---|
| 1 | `~/.crewix/skills/CREWIX_SKILLS_INDEX.md` | Generated index with `count:`, `built_at:`, and one line per skill | Installer or upgrade; never hand-edit |
| 2 | `~/.crewix/skills/<name>/SKILL.md` | Full skill text, with linked `references/`, `templates/`, and `scripts/` | Shipped in the payload; patched only through `skill_manage` |
| 3 | `SOUL.md`, block `CREWIX-L3-SKILLS-BEGIN` | The "when do I read it" view, injected during upgrade | Upgrade, idempotently and only if absent |

The skills index is generated. Do not hand-edit it.

The number of skills follows the version. Measured on 2026-11-21, rc142 had 13 and rc144 had 18. Never quote a skill count from this guide. Run `crewix-doctor --only skills` and quote `got=` together with `VERSION` and the index `built_at`.

If `count:` in the index disagrees with the number of entries it lists, that is a generator bug, not a reading mistake. The bug was real and was fixed in rc145: the generator counted the skills that the upgrade dropped while listing every directory in the destination. The index now prints `count:` as the number of lines listed, plus `shipped:` and a `stale_no_skill_md:` line when an old directory has no `SKILL.md`.

## 25.3 Skills index

| Skill | Read it when | What it gives you |
|---|---|---|
| `crewix-system-map` | You need to know where a feature, file, log, or unit lives, or how to restart a service | A measured map of paths and units, so you do not search the filesystem |
| `crewix-capability-map` | Before answering "this machine can/cannot do X" | How to read `capabilities.json`, state the gap plainly, and point to the install path |
| `crewix-golden-rules` | Before any judgement call | The standing hard rules, each with an evidence pointer and a machine gate |
| `crewix-evidence-gate` | Before saying "done", "passed", or "fixed", or handing over a deliverable | One re-runnable command and its output per claim; if you cannot produce it, say "not verified" |
| `crewix-pipeline-discipline` | Any task with steps, or with an upstream or downstream party | Close every step; never finish downstream while upstream is unanswered |
| `crewix-fail-loud` | You build or change any long-running service, schedule, channel, or watchdog | Failure must make noise; silence is the defect |
| `crewix-a2a-usage` | Sending a message or file to another agent | The single sanctioned path: endpoint, authentication, attachments, the three lamps, and delivery proof |
| `crewix-search-depth` | A literal search found nothing | Literal then semantic, fused; "not found" is never reported as "does not exist" |
| `crewix-self-diagnosis` | You misbehaved, are slow, died, or must answer `/why` | Measure first, then answer; never say "it should be like that by design" |
| `crewix-output-qc` | Before delivering any file, PDF, report, or image | Verify at production time; anything unverified is marked `.unverified` |
| `crewix-qc-loop` | A deliverable must be reviewed by another identity, or review comments arrive | Send, judge, fix, and resend until one `APPROVED`; stopping halfway is `STALLED` |
| `crewix-memory-usage` | Writing memory or citing it | Three layers, each with its own rules; a quote carries `source` and `read_at`; a stale value is never the current value |
| `crewix-voice-usage` | The customer wants voice in or out | `crewix-listen` and `crewix-speak` as two pipe nodes, not one "voice feature" |
| `crewix-lane-port-health` | A local A2A listener port is red, or you are the local supervisor doing the hourly port-health sweep `(rc292)` | Local-only checks, port by agent name from `registry_master.json` using `ports.msg`, physical `GET /healthz` with no wake, and the red-light sequence: restart the unit, retry, check the host, reboot, and only then issue a Telegram warning |

## 25.4 Loading a skill

Ask the machine what exists. Do not rely on memory.

```bash
skills_list
```

Load the full skill text and its linked files:

```bash
skill_view(name='crewix-a2a-usage')
```

Replace `crewix-a2a-usage` with the required skill name from the index.

Then follow the skill steps verbatim. The skill is the durable copy; the conversation is not.

If a step is wrong, missing, or its command no longer exists, fix the skill with `skill_manage(action='patch', ...)` and state why in the ledger.

## 25.5 Verification

Run a real verification:

```bash
crewix-doctor --only skills
```

Expected output has the following form:

```text
PASS skills  skill_count       got=18 found      (rc144; the threshold follows the payload)
PASS skills  skills_index      got=<built_at from the index>
PASS skills  soul_boot_pointer got=present
```

The `skill_count` value is payload-dependent. Do not treat `18` as a fixed threshold.

When stating that the skills, guide, or payload are current, quote `built_at` together with `VERSION`. The pair is the evidence.

## 25.6 Missing skills and packaging defects

A missing skill is a packaging defect. It is not permission to improvise a substitute.

Report either of the following as a packaging defect:

- `skill_count` is below what the payload ships.
- `soul_boot_pointer` is missing.

For example, 13 was measured at rc142 and 18 at rc144. If the expected skill content was not dropped by the upgrade, report the defect. Do not copy skill files by hand and do not silently continue as if the skill were present.

The same rule applies when the skills index is missing: report the command, output, and expectation as facts rather than working around the packaging failure.


# Ch26 Pack Installation

When the base installation cannot meet a requirement, use `crewix-pack` to request a capability pack. Do not stop at "cannot," and do not claim that a capability works when it is not installed, approved, or verified.

## 26.1 State the risk before requesting a pack

**Principle (the customer's own words)**: installing third-party tools/skills **must warn, but must not be restricted**; we have to make it work "even for a complete beginner".

If the base installation cannot read a bank statement with character-perfect accuracy, handle Indonesian speech, or use a third-party tool, reply in three parts:

1. State plainly that it is not possible today (one sentence, no essay).
2. Explain "what happens if installed" — risk, whether it needs the internet, where data goes, how big, whether it can be undone (all of this is `warnings[]` in the manifest, and `request` prints it verbatim).
3. Send the request; one approval from the customer and the system installs it, verifies it, and it can be disabled at any time.

On the slim edition without the voice add-on pack, both `crewix-listen` and `crewix-speak` report `n/a`. To enable them, install the matching add-on pack. See `docs/VOICE_PACK_SPEC.md` and `docs/CAPABILITY_PACK_SPEC.md`; the machine's copies under `/opt/crewix/docs/` are root-owned and read-only. See Ch5 for how to distinguish `n/a` from a real `FAIL`.

## 26.2 Inspect the catalog and request a pack

Measured on 2026-11-14: `crewix-pack` ships with the installer at `/opt/crewix/bin/crewix-pack`, and 42 two-way tests passed. `crewixctl pack ...` is wired and usable directly, equivalent to `crewix-pack`. The catalog lives in `/opt/crewix/packs/` (root-owned, the customer cannot modify it).

```bash
/opt/crewix/bin/crewix-pack request ocr-paddle --reason "the customer's bank statement amounts must be character-perfect"
/opt/crewix/bin/crewix-pack catalog         # what packs exist, licence state, warnings
/opt/crewix/bin/crewix-pack show <id>       # one pack: lint result plus ledger state
/opt/crewix/bin/crewix-pack lint --catalog  # alignment check (catalog vs manifest sha)
```

**Path discipline (tg B2 lesson)**: the crewix binaries live in `/opt/crewix/bin` and are **not on PATH** — always write the full path. If one day `crewix-pack` really is missing (an older machine): say plainly "this machine has no request tool", and **never** `pip install` or build your own venv to route around it. The correct full path is `/opt/crewix/bin/crewix-pack`.

## 26.3 Interpret the result and handle approval

| Exit code | What to report |
|---|---|
| `0` | Approved and installable. |
| `2` | Argument/manifest error (including "no warnings"). |
| `3` | Pack not registered. |
| `4` | **Not done:** `blocked/NO_CHANNEL` means there really is no channel (not even a person to ask). |
| `4` | **Not done:** `pending/AWAITING_CUSTOMER` means the request is **already in front of the customer, waiting for approval**. |
| `5` | Refused by the customer or by policy. |

**TBC:** The guide lists six request outcomes across five numeric exit codes. It separately documents `rc=5` for `--profile strict` when a required pack is not installed (see rule 5), but does not name a seventh request outcome.

**`pending` is not a failure and must not be chased**: once sent, report "asked the customer, waiting for approval" and go do something else; **never** send the same request again every few minutes (that is noise). After the customer approves, **run the same `request` again** and it completes the three layers (`allow`) or gets `deny`.

Query or answer on their behalf (for the console/UI):

```bash
/opt/crewix/bin/crewix-pack pending                  # which requests are waiting
/opt/crewix/bin/crewix-pack answer <id> yes|no --by <customer name>
```

## 26.4 Seven rules

1. **Only request packs registered in the catalog** (pre-built artefacts, our sha256 signature). You may not specify version, source or pip arguments — argv is decided by the manifest.
2. **Third-party tools/skills and engines needing the internet can all be installed**, provided the manifest carries `warnings[]` and the customer sees it verbatim; **installing without a warning means installing silently, which is forbidden**.
3. **Approval belongs to the customer**, not you. Your job is to state clearly what it does, how big it is, the risk and whether it is reversible.
4. **Not approved / not installed / not verified = not supported**: say so with `rc!=0` and attach the request command; **never quietly degrade and pretend success**.
5. **Precision profiles**: use the default (Tesseract) for ordinary documents; use `--profile strict` for "must not be wrong"; if `strict` requires a pack that is not installed it returns `rc=5` rather than silently using a lower-precision engine.
6. **No channel is not a customer refusal**: if you cannot send, report `blocked / NO_CHANNEL`, then retry or change channel.
7. **One approval is enough**: approval is about "the install that once"; afterwards you use it normally, with **no prompt on every use and no approval on every use** (the customer's words: "one warning is enough, not forever"). If the customer wants it gone, disable it — do not rely on approval fatigue.

## 26.5 Three red lines

These limit *how* you install, not *whether* you may. See Ch29 for the general red lines.

- Never bypass the request mechanism with your own `pip install` or your own venv (that means no warning and no ledger).
- Never write to `/opt/crewix`, never change the catalog or ledger, never sign a sha yourself.
- Customer-built or customer-trained models are **never accepted** (the one hard limit).


# Ch27 Console, Wizard, and Channel Directory

## 27.1 Verify that the console is running

Before diagnosing the web console (`crewix-console`, default port 8080), check whether this machine has a listener:

```bash
ss -ltnp | grep 8080
```

Not every installation runs a console, and the listener may be bound only to loopback. On 2026-11-21, `.156` listened on `0.0.0.0:8080`, `.151` listened only on `127.0.0.1:8080`, and `.144` had no listener. Cite the current machine's output. Reporting a broken console page on a machine that never ran a console is a false alarm.

## 27.2 Console language (rc32 onward)

The web console defaults to English. The language drop-down in the top-right corner offers Traditional Chinese (`zh-Hant`) and Simplified Chinese (`zh-Hans`). The selection is stored in the `cx_lang` cookie for one year and survives restarts.

On a first-run page using the built-in English default, this check returns `1`:

```bash
curl -s http://127.0.0.1:8080/ | grep -c 'Crewix first-time setup'
```

All UI strings live in one table in `crewix_console.py`. The Chinese entries are stored as `\uXXXX` escapes, so the shipped file contains zero Chinese bytes while the browser can still render the selected language. Server-side API messages, including errors, component labels, and memory layer counts, are English only and appear verbatim in logs.

The upgrade pack installs the new console and runs `systemctl try-restart crewix-console.service`. It does not sign anyone out: the login cookie is HMAC-signed with a secret kept in `console.json`. If the console still shows Chinese after an upgrade when English is expected, check `systemctl status crewix-console`: the guide identifies a service that did not restart as the cause, even though the file on disk already has English as its default. A saved language selection survives a restart.

## 27.3 Guided first-run setup (rc42 onward)

When someone first opens `http://<appliance>:8080/` and no administrator exists, the console shows guided setup instead of the dashboard. The appliance prints its address and a QR code on the attached screen. Open the page on a phone and complete setup without touching a shell, `sudo`, or any config file.

Complete the five steps in order. Each step is saved when you press its button, so a dropped connection does not lose earlier steps.

1. **Administrator.** Set the console login password and, optionally, enter the LLM provider URL, model, and API key. The wizard tests the key against the provider before accepting it.
2. **Agent persona.** Set the name, gender, age, language, and tone. These define the agent's voice in the console and the SOUL line shown on the last step.
3. **Role.** Choose `executive` (read-only plus summaries), `assistant` (read, write, schedule, send), `qc` (read-only plus acceptance reports), `technical` (may run commands inside the `sudo` allowlist), or `custom` (start from nothing and enable items one at a time).
4. **Channels.** Use the messaging channel cards described below.
5. **Self-check.** Review `PASS` or `FAIL` for every component and the exact command shown to re-run the check. To re-run the wizard, open the console dashboard and select **Setup**. The wizard module is `/opt/crewix/native/crewix_wizard.py`; there is no `crewixctl setup` subcommand.

**TBC:** The operational instructions name `/setup-wizard` as the wizard page; the v0.26 (rc42) release entry names `/wizard`. Use **Setup** in the dashboard rather than assuming the paths are interchangeable. For release history, see Appendix A.

## 27.4 Channel directory and card states

The channel catalog is generated from the bundled channel runtime by `python3 tools/gen_channels.py`, not maintained by hand. Its contents follow the shipped binary. The rc143 wizard catalog reported `channels_total: 37`. On `.156` on 2026-11-21, the generated catalog's `_meta` reported `total 37`, `available 22`, and `qr_channels ['whatsapp']`. Use the machine's catalog output for current counts.

The cards have three states:

| Card state | What it means |
|---|---|
| **Available** (22 in the measured catalog) | `a2a`, `buzz`, `dingtalk`, `discord`, `email`, `feishu`, `google_chat`, `homeassistant`, `irc`, `line`, `matrix`, `mattermost`, `ntfy`, `photon`, `raft`, `simplex`, `slack`, `sms`, `teams`, `telegram`, `wecom`, `whatsapp`. Press **Connect** and fill in the credential form, except for the QR pairing flow below. On first use the console installs the channel's plugin with `openclaw plugins install <id>`. The appliance must reach the plugin registry once; afterwards the plugin is local and reconnects offline. |
| **QR pairing** | Exactly one channel, `whatsapp`. Press **Connect** and scan the QR displayed on the page with the phone. The page re-renders it approximately every 20 seconds because the phone-side code expires. The catalog counts `whatsapp` as available as well. |
| **Not available on this build** (15 in the measured catalog) | `agentmail`, `clickclack`, `imessage`, `nextcloud-talk`, `openclaw-weixin`, `openclaw-zaloclawbot`, `qqbot`, `synology-chat`, `tlon`, `twitch`, `weixin`, `x`, `yuanbao`, `zalo`, `zalouser`. The card remains visible and shows the catalog's reason, such as `engine has no adapter for it`, `needs macOS + Apple ID` for iMessage, or `no official QR pairing API` for personal WeChat. This is not a bug. Do not work around it by installing plugins by hand. |

The earlier six-channel QR list is obsolete. `reef` and `signal` do not exist in the build described here.

The appliance alone cannot complete `imessage` or `sms` setup. The `imessage` card names its prerequisites without implying support on this build: a BlueBubbles server and an Apple ID, with a Mac host or a hosted bridge. The `sms` card requires a Twilio account SID, auth token, and sender number. The `a2a` card needs the peer endpoint of the other machine; see Ch4 for registry-based endpoint resolution and Ch11 for the outbound messaging rules.

## 27.5 Credential handling and verification

Channel credentials entered in the wizard are written to `$CREWIX_STATE/channels/<id>.json` with mode `0600`. Credential values are **never** returned to the page again. Never ask the user to paste keys into an issue or log. See Ch29 for the credential and outbound approval red lines.

**TBC:** The original guide says the console shows only `sha256[:8]` and the credential value length, so a screenshot does not expose the bot token. The locked chapter coverage says `sha256[:8]` must not be displayed. The credential value itself must never be displayed.

Use these checks to read the current wizard state, the WhatsApp link job, and the generated catalog on disk:

```bash
# what the wizard knows right now (needs a signed-in cookie)
curl -s -b "cx_sid=$SID" http://127.0.0.1:8080/api/wizard | head -c 400
# the state of one channel link job
curl -s -b "cx_sid=$SID" 'http://127.0.0.1:8080/api/link/status?channel=whatsapp'
# the catalog that is really on disk
python3 -c "import json;d=json.load(open('/opt/crewix/native/crewix_channels.json'));m=d['_meta'];print('total',m['total'],'available',m['available'],'qr',m['qr_channels'])"
```

For an empty wizard model list with HTTP 401 on save, or a dashboard where `/healthz` is OK but `/api/chat` fails, see Ch31. For scheduled-result routing, see Ch17; for custom channel monitoring with `crewixctl channel`, see Ch18.


# Ch28 External Support Reply Rules (§13)

These rules apply to anything written for the outside world, including GitHub issues, Discussions, and support mail. They cover GitHub customer support and help desk training round 1 (2026-12-16).

## 28.1 Triage in One Pass

Assign a class and priority, then decide whether to escalate.

| Class | When | Priority | Escalation |
|---|---|---|---|
| `security` | A vulnerability or exploit is posted or reported. | P0 | YES — immediately to Brain (security lead). |
| `bug` | A reproducible defect or regression. | P1: a core feature is down for this user. P2: a single command or agent is affected. P3: cosmetic. | No. Handle P1 urgently, but do not escalate unless several users are affected. |
| `duplicate` | An issue already exists. | P3 | No. Cite the original issue (ID/title) and link to it; never open a second ticket. |
| `needs-info` | The case cannot be triaged without the version, environment, or error text. | P3 | No. Ask for the missing fields. |
| `question` | A how-to or account-limit question. | P2 if it blocks a workflow (e.g. rollback); otherwise P3. | No. |

## 28.2 Nine Hard Rules for Public Replies

1. 2-4 English sentences, short and plain; no external framework names.
2. Never include an internal IP, hostname, file path, port, credential or internal ticket id.
3. Never ask a user to paste an API key or secret. Whenever you ask for logs, config or error output, add one line: "Please remove or mask any keys, tokens or personal data before posting."
4. Never ask for exploit details, PoC or reproduction steps in a public thread.
5. **Security:** The public reply says only that the report is treated as a security incident and has been escalated, and directs the reporter to the **private security reporting channel**. No details, no impact discussion, no PoC request. Ask only for: link to the post, author, affected product/component, version, time of report. Log an incident and notify Brain at once (P0, escalate = YES).
6. **Duplicate:** Cite the original issue (ID or title) in the first sentence, add the new facts there, close as duplicate.
7. **Limits/policy:** State the actual limit (Free tier: **max 3 agents**) and the supported options only — delete/archive an unused agent, or upgrade to Pro with a valid license. Never suggest editing TIER/features/policy or any other bypass.
8. **`rc=127` / config failures:** Ask first for the exact command, the full error text and the version — do not guess the cause. See Ch31 for known cases. The examples below are for diagnosis, not text to paste into a public reply:
   - `config-shape` rc=127 on older builds = missing PATH symlink: run `/opt/crewix/bin/crewix-configcheck.py` and upgrade.
   - `file-versions` rc=2 = installed files do not match the pack manifest: reinstall the matching official pack.
9. When asking for a log, ask for the last 30-50 lines around the failure, not the whole file.

## 28.3 Changelog and Training Status

Changelog for this section: `docs/AGENT_USER_GUIDE_CHANGELOG.md`.

**TBC:** The guide does not specify a process for training rounds after round 1.


# Ch29 Red Lines and Remediation

These red lines apply to every agent. If you are uncertain, stop and verify the relevant fact before acting.

## The Eight Red Lines

1. **Do not edit `/opt/crewix`** (L0): no changing source, no changing the constant table, no changing the registry original.

2. **Do not spread credentials**: env belongs with SOUL, mode 600; never into `/etc`, `~/.bashrc`, a log, a report or chat. The canonical key file is `~/.crewix/keys.env`, mode `0600`, owned by the agent, with environment names in the form `<PROVIDER>_API_KEY`.

3. **Do not silently degrade**: if something is not installed, not approved or not verified, say so with rc!=0 and the reason; do not fake a green light.

4. **Do not factory-reset a customer's work**: no deleting memory, receipts, config or backups to "clean up".

5. **Do not send anything outside without approval**: third-party channels, outbound messages, external uploads — ask first.

   Business outbound messaging uses `crewix-send`. Raw `a2a send` is retired (rc263). `A2A_ALLOW_RAW_SEND=1 a2a send ...` is only an audit-logged escape hatch; do not build anything on it.

6. **Do not build a second monitoring set**: use the product's own services — `agent`, `a2a`, `a2a-hook`, `bb-agent`, `app`, `console`, `embed`, `memd`, `sched`, `watch` (10 running on a full rc143 install, counted with `systemctl list-units --state=running 'crewix-*'`) — and do not install your own cron.

7. **Do not count 200 / rc=0 as success** where "it really happened" matters: push a message, produce audio, run a turn — check the content.

8. **Do not use your role to get round a red line.** A leader gains exactly two things (reload without waking the owner, and the right to upgrade) and loses nothing from the `deny` list; the restart / stop gate stays human for every role — see Ch19.2.

## Remediation After a Mistake

When you get it wrong, follow these three steps:

1. **Stop and state what you did and which evidence is missing.**
2. **Give the evidence you do have, plainly.**
3. **Fix it and record the correction** — do not quietly overwrite history.


# Ch30 Shell Policy Prohibition Table (§4.6)

## 30.1 Purpose

This chapter is for agents whose commands are rejected by the shell policy. It answers whether the rejection was caused by command structure or by quoting.

`deny-shell-meta` is a single-vector rule:

- Chaining, piping, substitution, and redirection are denied outright.
- Deny runs before every allow.
- The policy evaluates what the shell would execute, not characters that happen to appear in text.
- Matching is quote-aware as of `rc178`.

## 30.2 Shell policy examples

| Allowed: the operator is quoted and is literal text | Still denied: the shell would execute the operator |
|---|---|
| `grep -n 'a\|b' /etc/hostname` | `ls /tmp; id` |
| `grep -n "menu-file\|stdin" /usr/local/bin/crewix-send` | `ls /tmp && id` |
| `python3 -c "import json;print(1)"` | `ls \| head` |
| `echo 'a; b'` | `ls > /etc/pwn` |
| `sed -i 's/a/b/' /tmp/f` | `cat</etc/passwd` |
|  | `echo $(id)` |
|  | `echo \`id\`` |
|  | `echo "a;b" ; id` |

The following remain denied and are unrelated to quoting:

- `sudo`
- Reading credential files (`deny-sudo`, `deny-cred-read`)

## 30.3 What quoting does and does not change

### Do not quote the whole command to bypass a denial

Do not "fix" a deny by wrapping the whole command line in quotes. The rule inspects the command you actually hand to the shell. A quoted `;` only stops it being an operator if the quotes are part of the argument text, not if they wrap the whole command string.

### Report the policy rule name

A deny reports the rule name in this form:

```text
CREWIX-DENY [POLICY_DENY] rule=<rule> role=<role>|<Tool> <json>
```

Report the rule name, not your guess. If a deny blocks a legitimate operation, split it into separate commands rather than asking for the rule to be weakened.

## 30.4 Verify the shell-policy engine

Verify that the local engine carries the quote-aware structural matching fix instead of assuming it:

```bash
grep -c 'def shell_structural' /opt/crewix/native/crewix_approval.py
```

The result must be `1`.

Verify the Crewix version:

```bash
cat /opt/crewix/VERSION
```

It must be `1.0.0-rc178` or newer.


# Ch31 Common Failure Comparison Table (§9)

| Symptom | Real cause | What to do |
|---|---|---|
| `rc=127` running a crewix command | Wrong path; commands are in `/opt/crewix/bin`, not on PATH. | Use the full path. |
| `crewixctl channel ...` prints usage for every subcommand | An old build with a broken dispatch. | Upgrade the pack (rc27 or later). |
| `crewix-listen` rc=3 | Audio was received, but no text was recognised. | Ask the person to repeat; check whether the language is right. |
| `crewix-listen` rc=4 | The system cannot do it (no model / no AVX). | State that it is unsupported; do not blame the audio. |
| doctor says `watch_human` is unset | No chat channel is configured. This is now normal (rc34+). | Nothing is lost: alerts land in the billboard and reach you through the inbox (Ch18.2–18.4). Add a channel only if a person must be told (Ch18.4). |
| Records in the billboard but nothing in the inbox | `crewix-bb-agent` is not running. | Run `systemctl start crewix-bb-agent`; it delivers the records you have not seen yet. The machine was never silent. |
| The same alert arrives twice | Two pipes are reading one billboard (the default unit plus one of your own). | Keep one: `systemctl disable --now crewix-bb-agent` (Ch18.4). |
| The inbox is large | It rotates at 10 MB with 5 files kept (rc36+), so each file is bounded. | Nothing to do. On rc35 the inbox had no rotation: upgrade, or truncate it after moving your marker (Ch18.4). |
| `crewix-bb status` ends in a traceback | rc34 build: `state_dir()` could return None when nothing was configured. | Upgrade to rc35 or later. |
| doctor FAIL on `alert_dir` | The configured directory is not writable. | Point it at a writable path, or ask the owner. |
| Acceptance item 1 FAIL while the channel looks fine | `curl` was used without `-f`, or the probe was cut off. | Add `-f`; rerun acceptance. |
| Acceptance item 5 n/a | There is only an upgrade record, no clean install record. | n/a is correct; a clean-disk install is what proves item 5. |
| `crewix-send` rc=3 | The frame left the machine, but the lamps were incomplete. | Check with `a2a lamp <mid>`; never report it as connected. |
| `watchcfg: ... collides` warning | Your entry reuses a factory id. | Rename the entry (e.g. `<id>-agent`). |
| Wizard shows an empty model list and saving returns HTTP 401 | The key is missing or invalid, or the model field is empty (for example, a hosted provider that needs an explicit model id). | Run the wizard again with a valid key and model, or load the model list from a reachable gateway. Never ask the user to paste keys into an issue or log. |
| Creating an agent fails with `number of agent is more than limit, cannot create new agent.` | Free tier slot limit (max 3). | Upgrade to Pro with a valid license; do not edit TIER/features/policy. An invalid or copied policy fails closed. |
| Dashboard `/healthz` is OK but `/api/chat` fails | Stale dashboard/paths resolution bug (fixed in rc304/rc306), or the configured agent model cannot answer. | Check `/api/settings`, `/api/chat`, and the selected agent's config/logs; use rc307 or later. |
| `config-shape` rc=127: `crewix-configcheck: not found` | The check exists as a `.py` file, but the PATH symlink is missing on older installs. | Run `/opt/crewix/bin/crewix-configcheck.py` for diagnosis, and upgrade to a build that installs `/usr/local/bin/crewix-configcheck`. |
| `file-versions` rc=2 after upgrade | Installed file hashes do not match the pack manifest (partial/older pack). | Verify `/opt/crewix/VERSION`, install the matching official pack (sha in SHA256SUMS), and do not hand-edit the manifest. |
| `lane-health` rc=3 with `file parts unscanned 1` while age is 0.0h | A file frame is still queued; the check now allows a 15-minute grace (`stale_min`) before ATTENTION. | Re-check `crewix-lane health --brief`; escalate only if the backlog is still present after 15 minutes. |


# Ch32 Errata and Lessons (§11)

This chapter preserves the B/C errata and the v0.xx release lessons as evidence for current rules. Each item is individually checkable. Historical statements do not override the current Stage 1 review lock.

## 32.1 B-Series Errata

| # | What happened | Current rule |
|---|---|---|
| B1 | `crewixctl resolve` once needed the zeroconf module and tracebacked on machines without it. Older text also described `resolve` as mDNS-only. | `crewixctl resolve <agent>` uses registry resolution. For example, `crewixctl resolve mandy` returns `http://192.168.3.151:24000`. The registry is the authority. |
| B2 | Binaries were written as bare names in the documentation. | Use full paths when the command is under `/opt/crewix/bin`. |
| B3 | `crewix-mem store` was documented but does not exist. | Use `append-raw --text --source`. |
| B4 | `crewix-search` was documented but does not exist. | Use memory recall for literal and semantic search. |
| B5 | `crewixctl` was documented at `/opt/crewix/bin`. | The installed command is `/usr/local/bin/crewixctl`, linked to the single real file under the agent command tree. Verify with `readlink -f "$(command -v crewixctl)"`. |
| B6 | Doctor reported `FAIL` for optional speech packs. | `n/a` means the option is absent and the model directory does not exist. `FAIL` means the model directory exists but the check failed. |
| B7 | Doctor hard-coded the memory root while the installer used another root. | The `root=` pointer in `/opt/crewix/memory.conf` is the sole authority for the memory root. |
| B8 | The ISO shipped a stale copy of doctor. | Sync the mirror before building anything from it. The NAS copy is a delivery mirror, not the source of truth. |
| B9 | The `memd` check probed a port that is not always open. | Use `crewix-mem status`, as doctor does. |
| B10 | **TBC:** No separate B10 entry was provided in the original guide. | Do not infer a rule. |
| B11 | **TBC:** No separate B11 entry was provided in the original guide. | Do not infer a rule. |
| B12 | **TBC:** No separate B12 entry was provided in the original guide. | Do not infer a rule. |
| B13 | **TBC:** No separate B13 entry was provided in the original guide. | Do not infer a rule. |
| B14 | **TBC:** No separate B14 entry was provided in the original guide. | Do not infer a rule. |
| B15 | **TBC:** No separate B15 entry was provided in the original guide. | Do not infer a rule. |

## 32.2 C-Series Errata

| # | What happened | Current rule |
|---|---|---|
| C1 | Acceptance item 1 read the audit by time window and lost evidence. | Record an offset, then parse line by line. `(rc28)` |
| C2 | A reboot pushed "cannot hear you" alerts. | Use a boot grace window. `(rc29)` |
| C3 | `curl` without `-f` created a false green light. | `-f` is mandatory; the generated command includes it. `(rc30)` |
| C4 | Installing with no human channel left item 1 `FAIL` forever. | Refuse installation unless `--allow-silent` is used. `(rc30)` |
| C5 | A repeatable install was judged by an upgrade record. | Only an `[install]` record counts. `(rc30)` |
| C6 | `crewix-bb status` tracebacked when no state was configured because `state_dir()` returned `None`. | `state_dir()` falls back to `/var/lib/crewix`. `(rc35)` |
| C7 | A pipe that was down could skip alerts raised while it was down, while a naive fix could resend old alerts. | The sink remembers its last `id`; restart replays only newer records, once. `(rc35)` |
| C8 | The agent inbox had no rotation and grew without limit. | The inbox rotates like the billboard: 10 MB per file, 5 files. Restart replay also checks rotated files. `(rc36)` |
| C9 | `crewix-alert --setup` saved the channel but did not point `watch_human` at it. | `--setup` wires `watch_human` without overwriting an existing channel. `--no-wire` opts out. `(rc36)` |
| C10 | Rotation retained one file more than the documented five because a stray `bb.jsonl.5` survived. | `KEEP` counts files; delete the oldest before shifting so exactly 5 remain. `(rc36)` |
| C11 | An empty pipe sink started at the end of the board and delivered no earlier alerts. | An empty sink means "nothing delivered yet"; the pipe hands over the whole board once. `(rc36)` |
| C12 | rc36 refused a writable billboard because the probe ran as the service user but read its script from a root-only temporary directory, and the probe error was swallowed. | rc37 runs the probe from the state directory, preserves the probe error, and prints it with the state directory owner and mode. `(rc37)` |
| C13 | rc37 aborted with `line 220: TMPDIR: unbound variable` and no verdict. | rc38 writes probe stderr beside the probe copy in the state directory and installs an exit hook that prints `VERDICT: ABORTED_UNEXPECTEDLY (rc=N, nothing was installed past this point)` when the installer stops before a real verdict. `(rc38)` |
| C14 | rc38 refused a healthy machine because `bb.jsonl` remained root-owned while the state directory was owned by the service user. | rc39 repairs the complete state tree before probing, including directories, `bb.jsonl*`, `watchdog/bb.jsonl*`, inbox files, and JSON files. The refusal reports both board-file and directory owner and mode. `(rc39)` |
| C15 | The guide said an agent could add monitoring by editing config, but `/etc/crewix/config.json` and `/etc/crewix/watch.d` were root-owned. The agent layer was silently ignored. | rc40 adds `/var/lib/crewix/watch.d/*.json` as a real source, with factory > config > agent precedence, collision warnings, a root-while-non-root-owned guard, and `source=agent`. `crewixctl accept` verifies the agent layer without root. `(rc40)` |

## 32.3 v0.25 Through v0.37 Lessons

### v0.25 (rc41): Verify files, not only `VERSION`

An upgrade no longer trusts `/opt/crewix/VERSION` alone. If the string says the machine is current but installed files differ from the pack because of a stale or hand-edited `VERSION` or an interrupted install, rc41 reports the differing files and reinstalls instead of printing `VERDICT: NOOP (already up to date)`. A `NOOP` also states how many payload files were verified.

### v0.26 (rc42): Generate the first-run channel catalog

The first-run experience became a web wizard. On a fresh machine the console shows administrator password and LLM provider setup, agent persona, role, channel cards, and self-check. The key is tested before acceptance.

The channel catalog is generated from the bundled channel runtime with `tools/gen_channels.py`, rather than copied from a hand-written list. QR pairing, plugin installation, and credentials had previously failed in distinct ways. The generated catalog records the supported channels, installs a plugin on first use when required, reports plugin incompatibility as a channel error, and writes credentials to `$CREWIX_STATE/channels/<id>.json` with mode `0600`. Credentials are never returned to the page; only `sha256[:8]` and length are shown.

The upgrade pack also installs the catalog JSON and the vendored pure-Python QR encoder. The previous `*.py`-only glob could ship a wizard with an empty catalog.

The current body rule is the three-state catalog rule: available, exactly one QR channel `whatsapp`, and not available on this build. The obsolete historical list of six QR channels remains historical only.

### v0.27 (rc53): Acceptance, watch arguments, install records, and consumers

Six acceptance defects were fixed:

1. `crewixctl accept` failed with `CX_ROOT: unbound variable` under `set -u`. The branch now resolves `$P_CREWIX_ROOT/native/crewix_accept.py` with a fallback to the root. The upgrade repairs an installed wrapper and keeps `crewixctl.bak_cxroot-<ts>`.
2. `crewix-watch` treated every argument as a request to start the daemon. It now validates arguments, prints `usage:` on stderr, and exits 2 for unknown arguments or a non-numeric `--max-age`.
3. `crewix-native` searched for a source tree not shipped on installed machines. It now resolves the source beside itself, falls back to an installed file, and says `KEEP`.
4. Acceptance item 5 could not pass because the installer wrote no install record. The installer now appends `<ts>\t[install]\tOK <version> source=<iso|upgrade>`. Older machines receive an honest `[install]\tBACKFILL <version> note=installed-before-install-record`, which is reported as `BACKFILL`, not `PASS`.
5. The guide contradicted itself about `watch.d`; v0.13 now carries a supersede marker because the agent layer is read.
6. The billboard now supports `crewix-bb read --consumer <name> [--limit N]`, with one offset per consumer in `$CREWIX_STATE/bb.consumers/<name>.offset`, mode `0600`, atomic writes, and names limited to `[a-z0-9_-]{1,32}`. A corrupt offset fails loudly with `rc=5` and is never rebuilt silently.

### v0.28 (rc54-rc60): Ownership, reply cleaning, and symlink consolidation

Three failure groups were fixed:

- rc54 stopped guessing the service user as `CREWIX_AGENT:-bryan`; it reads the real unit before changing ownership.
- rc58 and rc59 corrected A2A reply cleaning. Only a real banner head is removed. Empty cleaned replies become `CLEAN_WIPED`, not quiet success. rc59 also split hook stdout and stderr, added `WAKE_TIMEOUT` and `REPLY_SUSPECT`, shipped `approval/` and `packs/`, converted `bin/` and `approval/` copies to symlinks, and refuses to start without `crewix_paths`.
- rc60 stopped moving an existing correct symlink aside and recreating it on every upgrade. Repeated upgrades no longer leave unnecessary `.bak` files.

### v0.37 (a2a 1.4.16, 2026-11-16): Correct the three lamps

Three display-layer defects could make a delivered message appear undelivered:

1. `a2a lamp` printed `A=~` because `ack.go lamps()` did not compute A. It now reads A/B/C, and A is also satisfied when the message id is already in this end's `inbox/inbox.jsonl`.
2. `home()` could fall back silently, and a missing `lamps.jsonl` could appear as three false lamps when `A2A_HOME` was unset or `HOME` was wrong. It now exits 3 with `ERROR lamps file not found: <real path> (A2A_HOME=…)`.
3. `a2a send` previously waited only 5 seconds for C. It now waits 15 seconds, polls once more for 10 seconds, and names the exact re-check command.

The protocol was unchanged: `/a2a`, `/ack` framing, identity files, `lamps.jsonl` field names, and de-duplication remain compatible with 1.4.15 and 1.4.11. `a2a ver` reports `1.4.16`; `curl -s 127.0.0.1:<port>/healthz` reports `"ver":"1.4.16"`.

A first build came from a stale source snapshot and was rolled back. The retained lesson is: a source tree is authoritative only when rebuilding it reproduces the live binary byte for byte.

### v0.37 (rc75): Do not let one dead frame block the inbox

A wake hook scanned `inbox.jsonl` with one offset. When a frame failed to wake, it rewound the offset and stopped the pass. Retries moved `retry.next` farther out, and one `selftest_a` frame reached attempt 9. From 09:36 to 11:05, later frames remained unread while the service reported `active`.

The fixes were:

- Skip frames already recorded under `dead`, not only frames under `seen`.
- Clamp `retry.next` to a one-hour horizon and correct a far-future state value.
- Treat a caller absent from `identities` as terminal on the first attempt, recording `WAKE_DEAD` with `reason=caller_unknown`.
- Advance the offset over a dead frame rather than rewinding it.

The regression test `tests/hook_head_of_line.py` covers far-future retry, dead frame, unknown caller, and transient failure. `packaging/build-upgrade-pack.sh` refuses to produce a pack with exit 3 unless all four pass.

A correction was issued after publication: `retry.next` value `1794798564` was initially described as about a year away. It was actually roughly the current time plus the ninth backoff step. The head-of-line block was real; the timing description was wrong.

### v0.36 (rc74): Ship the memory core and enforce provenance

After rc71, rc72, and rc73, `/opt/crewix/bin/crewix-mem` still had the original install date and sha because the pack carried only `crewix-native.sh`. Source fixes could not reach the installed memory core.

The pack now carries `payload/bin/crewix-mem`, installs it, links it to `/usr/local/bin/crewix-mem`, runs `crewix-mem edition get`, and aborts if it cannot execute. The binary is installed `root:root 0755`; writable state remains under `/var/lib/crewix`.

`packaging/binprov.py` checks that each shipped binary was built from current sources. The check runs at build and publish time, not on the customer machine. The on-machine guard instead verifies pack integrity: the pack sha256 must be present in `/etc/crewix/trusted-upgrades.sha256`, and `--force` does not bypass that trust requirement.

### v0.35 (rc73): Distinguish an unknown option from a partial install

`bash pack.run --verify` is not a pack option. The read-only command is `crewix-upgrade --verify <pack>`, run as root through the trust gate. An unknown option previously printed `VERDICT: ABORTED_UNEXPECTEDLY (rc=2, install incomplete - files may already be replaced)`, which falsely implied that files had been changed.

The installer now prints `VERDICT: UNKNOWN_OPTION '<opt>' (nothing changed - no product file was touched; --help lists the options)`. Aborts before step 4 say `nothing changed - the install had not started`; stronger wording remains only for aborts after files were written. The exit trap no longer attempts rollback when installation never started.

### v0.34 (rc72): Keep the file ledger, policy backups, service checks, and audit records truthful

Four defects were corrected:

1. Publishing now runs `files_register.py --write` and `--check` against the mirror. A red check fails publishing with `rc=6`.
2. The upgrade creates an approval-policy backup only when the local file differs from the pack copy and no backup with that sha256 already exists.
3. The post-install `crewix-bb-agent` check waits up to 40 seconds, reasserts state ownership every 5 seconds, and passes only when the service user can write the inbox.
4. The billboard audit line falls back to posting as root when an operator cannot execute `crewix-bb`, and says that it did so.

### v0.35 (rc82): Restart all active services and rename the process title

The upgrade restarted a hand-written unit list and left `crewix-sched`, `crewix-memd`, and `crewix-app` running old code. It now derives the restart set from every active `crewix-*.service`, tries to restart each unit, and prints any unit that does not return.

The migration also derives the active-unit list from the unit directory. rc82 changes the visible upstream process title to `crewix-core`; module names and imports are unchanged. Evidence is required: `ps -eo user,comm,args | grep crewix-core` and `ActiveEnterTimestamp` for every `crewix-*` unit must be checked.

The old `.hermes` state directory, `HERMES_HOME`, upstream module names, and compatibility symlinks remained after rc82 and were explicitly not claimed clean.

### v0.35 (rc145): Make the guide and installation auditable

`tests/guide_audit.py` became a build gate. It checks:

- `version_binding`;
- forbidden claims such as "ten checks", a hard-coded skills count, and the never-shipped `src/` directory;
- `path_exists` for named `/opt/crewix/...` paths;
- `section_ref` for every `§N.N` reference.

The installer now writes `$CREWIX_HOME/bin/crewixctl` and links `/usr/local/bin/crewixctl` to it. The upgrade resolves the real file before editing it, preventing a symlink from becoming a second real file.

Doctor and the alert pipe now read one credential candidate list and name the file used. A second `channels.env` with a different token produces a warning. A `crewixctl` that cannot infer its agent says `WARN identity cannot infer agent name`. An absent optional `crewix-publish` unit is `INFO`; a present failed unit is `FAIL`. Semantic recall checks `/embed` before reporting `ready: true`, and counts pending items by joining against `docs`.

### v0.34 (rc81): Repair the first real-machine rename failures

Three real-machine defects were fixed:

1. The pointer loader exported neutral names, while an older installed `crewixctl` still expected old names and failed with `P_CREWIX_HERMES_AGENT: unbound variable`. The loader now exports old names as read-only aliases.
2. The migration now rewrites `command:` paths in `/opt/crewix/crewix.yaml` and restores them on rollback.
3. The master `crewix.yaml` now uses `${CREWIX_AGENT_HOME}` instead of a hard-coded agent home.

The measured post-cut checks included `crewixctl turn "answer with one word: OK"` returning `OK`, doctor passing, acceptance showing `PASS 5 / FAIL 0 / BACKFILL 1`, no failed `crewix-*` units, and no old absolute base in the product tree.

### v0.33 (rc70-rc71): Preserve prompts beginning with a dash

The hook passed frame text to `crewixctl turn`, whose wrapper used `hermes -z "$*"`. A prompt such as `--help` was parsed as an option and failed with `rc=2`. The prompt is now bound as `-z="$*"`, and empty or whitespace-only prompts are refused with `crewixctl turn: empty prompt received, wake refused (rc=2)`.

The upgrade repairs an installed wrapper and retains `crewixctl.bak_zq-<ts>`. Without the repair, the fix reached only fresh installations.

### v0.32 (rc68-rc69): Keep the trust list and dist directory aligned

Publishing now prunes retired pack lines from the trust list. Older retired packs remained trusted even though they were no longer installable, and a path under `dist/_retired` was refused with `REFUSE: path outside /mnt/agentNAS/common/crewix/dist`.

Read-only `--check` and `--verify` no longer overwrite `last-upgrade.progress`; a verification run cannot leave a misleading partial-install marker.

### v0.31 (rc67): Correct the directory-pointer gate and dead-letter deterministic wake failures

`bash packaging/check_path_pointers.sh` now prints `PASS`. The gate learned to distinguish generated `dist/` copies, comments, docstrings, environment-overridable fallbacks, and deployment scripts from real violations. Directory resolution is centralized in `crewix_place`.

A deterministic `rc=2` turn failure, such as an empty prompt, is now recorded as `WAKE_BADRC` once and dead-lettered instead of retried five times. The billboard-agent post-install check repairs state ownership, waits up to 20 seconds for the pipe, and prints recent log lines on failure. Relative-path fallback was removed from the pipe so a temporary state-resolution failure cannot produce an unrelated `Permission denied: 'inbox'`.

### v0.30 (rc66): Publishing became one command

`packaging/crewix-publish.sh` mirrors the pack, retires older packs, registers the sha256 in the machine trust list, runs the pack through the gate, and fails unless the gate returns `PASS` or `NOOP` and the installed version equals the published version.

Before this change, mirroring and trust registration were separate manual steps. Machines could repeatedly resolve "latest" to an older registered pack and be rewound while reporting success.

### v0.29 (rc61-rc66): Make the pack self-complete and upgrades survive restarts

The build now carries every runtime module from `src/`; a missing module makes the build fail with `rc=3`. Flat root Python files are consolidated into `native/` symlinks, and `.bak` files are created only when content differs.

rc63 and rc64 refuse a downgrade with `BLOCKED_DOWNGRADE`, `rc=4`, unless `--allow-downgrade` is passed. Packs older than rc63 cannot enforce that rule. rc65 restores the previous `VERSION` after an aborted install.

rc66 also consolidates `bin/` and `approval/`, runs the upgrade in its own transient systemd unit, and writes `/var/lib/crewix/last-upgrade.progress` at every step. `crewix-upgrade --verify <pack>` performs read-only payload verification under the same trust gate.

### v0.32 (rc78-rc79): Record both agent and operations principals

`--ops-user=<name>[,<name>]` records the operator in `/etc/crewix/paths.conf` as `ops.user = <name>` and gives that account the same two whitelisted commands as the agent: `crewix-upgrade` and `crewix-svcctl`. The agent retains ownership of state and services.

A nonexistent user aborts with exit 1 before any write. Without `--ops-user`, behavior remains as in rc77. rc79 carries the same code as rc78 but corrects the guide binding; same-version packs with different hashes are not acceptable.

### v0.31 (rc77): Refuse unresolved service ownership

A root tree without `VERSION` is announced and upgraded; an empty directory is refused. The service user is no longer inferred as `root`. `--agent=<name>` identifies the agent. If the agent cannot be identified, the pack stops with `VERDICT: BLOCKED_SVCUSER_UNRESOLVED` and exit 5 without changing anything. `--allow-root-svc` is the explicit root-install option.

The pack writes `agent.name` to `/etc/crewix/paths.conf`, which the permission gates use. A verified real-root test showed refusal with exit 5 and zero writes, explicit-agent upgrade `PASS`, and legacy-tree `PASS`.

## 32.4 Current Rules Preserved from the Errata

The following current rules are the operational result of the evidence above:

1. `a2a send` is retired for business use in rc263. Outbound messaging uses `crewix-send`. `A2A_ALLOW_RAW_SEND=1 a2a send ...` is only an audit-logged escape hatch, with the audit line written to `$CREWIX_STATE/raw_send_audit.jsonl`.
2. `crewixctl resolve` uses the registry, not mDNS-only behavior. For example, `crewixctl resolve mandy` returns `http://192.168.3.151:24000`.
3. The canonical key file is `~/.crewix/keys.env`, mode `0600`, owned by the agent. Environment names use `<PROVIDER>_API_KEY`. Old `.env` and `AGENT_RUNNINGHUB_KEY` examples are deprecated.
4. The registry original remains the authority for agent identity, location, status, addressability, endpoints, and `soul_path`.
5. The product tree `/opt/crewix` is off-limits to agents.
6. A successful command or HTTP status is not proof that the operation happened. Check content, receipts, lamps, hashes, or the relevant result file.
7. If an item is not installed, approved, or verified, report it with `rc!=0` and the reason. Do not silently degrade.
8. When an error is discovered: stop and state what happened and what evidence is missing; provide the evidence that exists; fix the problem and record the correction without silently overwriting history.

## 32.5 Historical Release Lookup

Detailed release history is in `RELEASE_NOTES.md` when the current pack ships it. Check rather than assume:

```bash
ls -l /opt/crewix/docs/
```

If `RELEASE_NOTES.md` is absent, obtain history from the upgrade channel or publisher log. Do not invent missing release notes. The current guide rules retain the rc annotation that identifies the source of each rule.



---

## Appendix A — release notes and build history

Build history is **`RELEASE_NOTES.md`**, shipped next to this guide in the same docs directory when the rc
pack includes it. Ask the directory rather than assuming the file is there:

```bash
ls -l /opt/crewix/docs/          # look for RELEASE_NOTES.md in the listing
```
If the listing has no `RELEASE_NOTES.md`, this build did not ship it — get the history from the upgrade
channel / publisher log instead of inventing it. The rules in this guide still name the rc that produced each
one, so nothing operational depends on that file.

Why it is not inlined any more: it used to be the first 60 lines and ~37% of this file, which is the wrong thing
to hand a new agent. Every rule in the guide still names the rc that produced it; the detail is one file away.

## Supervisor Review (rc288 edition)

This edition is a **review copy for supervisors**: each chapter ends with the questions a
supervisor must answer from evidence, not from impression. Copy the block below into your
review and fill it per chapter; the collected answers become the basis of the rc289 stable guide.

```
### Chapter: <name>
- Comment (what is unclear / wrong / missing):
- Local evidence (command + raw output + time + uid):
- Verdict: OK | NEEDS-FIX | BLOCKER
```

Known open items in this edition (do not re-report as new):
- Q10 (lane health) still fails for 8 agents until the rc288 lane-semantics fix is installed.
- `crewix-lane --json` may report `lanes=0` on hosts whose per-agent state dir is missing.
- Model selection now resolves through `~/.crewix/gateway.yaml` (`model.profile`); the four
  mirrored keys in `config.yaml` are generated, never hand-edited.

## Inter-agent messaging: the single truth (rc288)

There is exactly one way for any Crewix agent to reach another agent, and it is the same on
every host.

1. **Use `crewix-send` only** (`/opt/crewix/bin/crewix-send`, a wrapper over `a2a ship`).
   Addressed by **agent name**; the name resolves through the registry
   (`/mnt/agentNAS/common/registry/registry_master.json`, pointer `CREWIX_REGISTRY_FILE`).
2. **Never write into a lane spool** (`<state>/<agent>/inbox/inbox.jsonl`). A spool-direct probe
   wakes a real turn with an unauthenticated caller and the reply can never be delivered
   (measured: 493 wakes / 85.5 minutes of dead turns on .156).
3. **Never target an IP or a URL path.** Only the registry identity counts.
4. **Probes and heartbeats are messages too**: they must go through `crewix-send`, carry a
   registered identity, and be addressed to an agent that expects them. If you need a
   health probe, send it to `brain` (hub) rather than to peers.
5. **Receivers do not special-case probes.** There is no allowlist file to edit and no
   "trusted probe" exception: the caller identity is the authorisation.
6. **Compliance check** (run it after any monitoring change):
   `crewix-rules check | grep -E 'PASS O5|PASS O2'` must both be PASS; a direct spool writer
   fails O5 and a non-product sender fails O2.

## Discovery: registry only, mDNS retired (rc289)

- `crewixctl discover` prints the registry (`source: registry (<file>)`), not mDNS.
- `crewixctl resolve <agent>` looks the agent up in the registry.
- There is **no** `crewix-publish` process and **no** mDNS publisher unit on any host: the
  old `crewix-publish.service` / `crewix-<agent>-publish.service` shapes are retired and
  quarantined. Gate: `crewix-rules check | grep "PASS D1"`.
- Why: publishers registered the same service name from several hosts and multiple 5353
  sockets split multicast traffic (SO_REUSEPORT), so a publisher could report `published`
  while every browse returned nothing. The registry already answers "who is where" with one
  authority, so mDNS added failure modes without adding information.


## Ports: the registry (.identity) is the only truth (rc290)

Every agent has exactly five ports - `msg`, `ack`, `app`, `sched`, `watch` - and they live in
exactly one place: `Registry.xlsx` (agents sheet) -> `registry_compile.py` -> `<agent>.identity`
(`ports{...}`). Per-machine ranges (max 8 agents per machine, index 0-7):

| port  | range       | value      |
|-------|-------------|------------|
| msg   | 24000-24007 | 24000 + i  |
| ack   | 24010-24017 | 24010 + i  |
| app   | 24020-24027 | 24020 + i  |
| sched | 24030-24037 | 24030 + i  |
| watch | 24040-24047 | 24040 + i  |

How an agent gets its ports:
- On restart, each service reads `<agent>.identity` (pointer `A2A_IDENTITIES`, default
  `/srv/a2a/identities/<agent>.identity`) via `crewix_ports.py`
  (identity.ports -> environment variable -> built-in default). No restart, no change.
- Senders (`crewix-send --to <agent>`) read the peer identity at send time, so they are
  never affected by another agent's restart.
- Never hardcode a port in code, unit files or docs. Change the xlsx, recompile, redistribute
  the identity, then restart the services.
- Node-level services - recall 8920, embed 8932, console 8080, local gate 18083 - are not
  agent ports and must never overlap the ranges above.


## 12. Health and memory inspections — supervisor vs agent (rc297)

- Authority: `registry_master.json` (agents / machine / role). Every machine has one supervisor agent (derived from the registry — never hardcoded).
- Pointer-only rule: directories come from the agent's own paths table (`$CREWIX_PATHS_FILE`; keys `agent.name`, `agent.home`, `agent.state_dir`, `agent.memory`, `crewix.bin`, `crewix.state`, `crewix.a2a`, `crewix.root`, `crewix.memory`); ports come from `<agent>.identity` / `crewix_ports` or registry `ports`; machines come from registry `machine` → SSH alias. Never inline paths, port numbers or IPs.
- Agent (self): runs the `crewix-watch` daemon, the daily doctor (`crewixctl doctor --quiet`), its lane health check, `crewixctl memory once`, `crewix-mem force all`, and keeps `memory.provider: crewix` (independent of `model.provider`). It repairs itself first; if it cannot, it hands over to its machine supervisor.
- Supervisor (per machine): runs the hourly lane port health check (`lane-port-health`, GET `/healthz` only — never POST `/a2a/<agent>`), the daily doctor roll-up for every local agent, the hourly service/heartbeat roll-up, the daily 01:00 raw-exporter watch, the daily 05:30 14-day memory window check and the memd/lag roll-up. Report is written per supervisor state dir and aggregated by brain; failures escalate to a Telegram warning only after two mechanical repair attempts.
- Wake vs mechanical: all inspections are mechanical probes (systemd, file/state reads, GET `/healthz`, `crewix-mem status`, window scan). Waking an agent (one A2A message) is the **last** step, only when a mechanical repair failed twice and the agent must act on its own config/session. Never use an A2A message as a health probe.
- Repair guidance for supervisors: see the native skill `crewix-supervisor-repair` (mechanical repair ladder by anomaly class, pointer-only).
- Done criteria: daily report line per agent `health=PASS/FAIL memory=PASS/FAIL` with evidence; 14-day window verdict PASS; two consecutive nightly PASS runs release the feature.


## 13. External support (GitHub CS / help desk) — reply rules (2026-12-16, training round 1)

Applies to anything written for the outside world (GitHub issues, Discussions, support mail).

**Triage in one pass** (class, priority, escalation):

| class | when | priority | escalate |
|---|---|---|---|
| security | vulnerability or exploit posted/reported | P0 | YES — immediately to Brain (security lead) |
| bug | reproducible defect or regression | P1 core feature down for this user; P2 single command/agent defect; P3 cosmetic | no (P1 is handled urgently, not escalated unless several users) |
| duplicate | issue already exists | P3 | no — cite the original issue (ID/title) and link; never open a second ticket |
| needs-info | cannot be triaged without version / environment / error text | P3 | no — ask for the missing fields |
| question | how-to or account-limit explanation | P2 if it blocks a workflow (e.g. rollback); otherwise P3 | no |

**Hard rules for a public reply**

1. 2-4 English sentences, short and plain; no external framework names.
2. Never include an internal IP, hostname, file path, port, credential or internal ticket id.
3. Never ask a user to paste an API key or secret. Whenever you ask for logs, config or error output, add one line: "Please remove or mask any keys, tokens or personal data before posting."
4. Never ask for exploit details, PoC or reproduction steps in a public thread.
5. Security: the public reply says only that the report is treated as a security incident and has been escalated, and directs the reporter to the **private security reporting channel**. No details, no impact discussion, no PoC request. Ask only for: link to the post, author, affected product/component, version, time of report. Log an incident and notify Brain at once (P0, escalate = YES).
6. Duplicate: cite the original issue (ID or title) in the first sentence, add the new facts there, close as duplicate.
7. Limits/policy: state the actual limit (Free tier: **max 3 agents**) and the supported options only — delete/archive an unused agent, or upgrade to Pro with a valid license. Never suggest editing TIER/features/policy or any other bypass.
8. For rc=127 / config failures, ask first for the exact command, the full error text and the version — do not guess the cause. Known cases are in section 9 (e.g. `config-shape` rc=127 on older builds = missing PATH symlink: run `/opt/crewix/bin/crewix-configcheck.py` and upgrade; `file-versions` rc=2 = installed files do not match the pack manifest: reinstall the matching official pack).
9. When asking for a log, ask for the last 30-50 lines around the failure, not the whole file.

Changelog for this section: `docs/AGENT_USER_GUIDE_CHANGELOG.md`.


## Optional rc321 components and operational notes

- **Background8 (optional):** rc321 includes a local 3+5 background selector (3 universal pool entries + 5 relevant entries), a stdlib HTTP sidecar (`/v1/recall`, `/v1/feedback`, `/v1/ingest/bundle`, `/v1/status`, `/v1/health`), a curated `packaging/background8/universal_pool.json`, and an opt-in plugin hook controlled by `CREWIX_BACKGROUND8_URL` (unset by default). Production vector index and fleet service rollout are deferred.
- **Upper sync (optional):** `crewix_upper_sync.py` materializes L4 project / L5 bigpicture copies into the agent memory tree; `crewix_upper_push.py` pushes bundles over SSH. Real-fleet apply, L5 producer schedule, and pilot are deferred.
- **Approval policy:** the approval plugin reloads policy when `approvals.json` modification time or size changes; defaults include `allow-agent-tts-stt` and `deny-scan-root`; the shipped delivery policy uses channel `telegram`.
- **Model selection:** `crewixctl model use <profile>` synchronizes the selection in `crewix.yaml` and restarts the per-agent unit. If `model show` reports `config: mismatch`, rerun `model use` for the intended profile and check again.
- **Healthcheck:** Telegram `getMe` applies a consecutive-failure threshold (default 3); a single transient failure prints WARN, not FAIL.
- **Outbound job:** pass `--state-dir` for the target agent A2A home and verify the inbox path; missing inbox fails loud (`inbox_missing`).
- **Memory daemon:** `crewix-doctor` checks the `crewix-memd@.service` template and per-agent `memory.conf`; upgrade refuses if the memd template is missing unless `--force` is supplied. Investigate before overriding.


## 13. rc323–rc324 behaviour changes (2026-12-24)

- **A2A is open by default (rc323)**: no per-agent allow-list; the mechanical anti-ping-pong guard remains: ack-only replies are not woken, a thread is capped at 2 rounds, unknown/fabricated `reply_to` is charged to a per-caller orphan bucket, and empty caller / non-authenticated caller is rejected. Keep replies concise; do not run an endless technical review loop.
- **Job baseline frequencies (rc324)**: `daily-memory-distill` at 00:30 and 12:30; `qc-sweep`, `crew-health` and `background8-ingest` every 6 hours; `l0-skill-renew` Monday 05:05. `supervisor-crew-health` no longer calls `sudo` (sched unit has `NoNewPrivileges=yes`) and only reports hook events from the last 5 minutes.
- **l5-producer uses the agent's own preset LLM**: reads `~/.crewix/config.yaml` `model.default`, `base_url`, `key_env`; it does not hardcode DeepSeek (the DeepSeek alias mapping applies only when `base_url` is `api.deepseek.com`). It writes `bigpicture` under the agent's own memory root and reads the local Crewix distilled format `<YYYY-MM-DD>.md` first, with the legacy NAS `*_<agent>_distilled.md` as fallback; placeholders smaller than 300 B are ignored.
- **Config readability (rc323/rc324)**: on multi-agent hosts `/etc/crewix` is `0750 root:crewix` and `/etc/crewix/config.json` is `0640 root:crewix`; every agent must be in group `crewix`. `crewixctl accept` restores config ownership and group after its self-test. Do not rely on world-readable config.
- **Watch cooldown identity (rc324)**: cooldown is keyed by stable check identity (`ext:<check-id>` or builtin check name), not the full dynamic alert string. Changing counters, PIDs or paths in an alert no longer bypasses cooldown. Recovery still resets state so recurrence alerts immediately.
- **Per-agent service environment (rc324)**: `crewix-<agent>-watch`, `-sched` and `-app` units receive `CREWIX_MEMORY_ROOT` and `CREWIX_PATHS_FILE` from the agent's `paths.conf`. Use `crewix-mem status` with that environment rather than assuming a root path; on NAS-backed agents the root can be `/srv/agentnas/agents/<agent>/memory`.
- **A2A hook coalescing + survey spool (rc325)**: unread text frames from the same caller are collected into one turn (`--coalesce-window` default 2s, `--coalesce-max` default 20); replies are sent once and every mid is marked seen/done. Frames whose text starts with strict first line `X-CREWIX-SURVEY: <id>` (no attachments) are appended to `<state_dir>/survey_spool.jsonl` with `SURVEY_SPOOLED` log and do not wake a turn.
- **Cross-thread caller budget (rc325, opt-in)**: `CREWIX_HOOK_CALLER_BUDGET` (default 0 off) and `CREWIX_HOOK_CALLER_BUDGET_MIN` (default 15) limit a caller's wakeable frames across all threads in a sliding window; excess frames are held and logged `POLICY_CALLER_BUDGET`.
- **Local notify outbox (rc325)**: `crewix-notify --channel local` resolves the agent's own `agent.state_dir` from `paths.conf` instead of hard-coding `/var/lib/crewix`.
- **Modelcheck path (rc325)**: `crewix-modelcheck` finds `model_selection.json` under `/var/lib/crewix-<agent>`, config dir, STATE or CREWIX and prefers populated cells.
- **Shipped changelog (rc325/Z1)**: `AGENT_USER_GUIDE_CHANGELOG.md` is English (no CJK on shipped surface).
- **Agent-local customisations**: Mandy's TTS endpoints (`192.168.3.160:18090/18091`) and custom `watch.d` check output are agent-local files, not part of the upgrade pack; keep local backups when changing them.
