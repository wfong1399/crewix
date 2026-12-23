# Agent User Guide (source of truth)

> **VERSION binding: 1.0.0-rc323** — compare with `cat /opt/crewix/VERSION`. If they differ, this document is out
> of date: ask, do not follow it. Build history now sits in **Appendix A** at the end of this file.

> **Audience:** the agent running on a Crewix delivery machine. This document is the **map**; the skills are the
> **routes**. Authority order, strongest first: this document at a matching VERSION > the registry original >
> real `doctor` output > skills > your memory > what somebody said in a conversation.

The authoritative document on how to use this system. It answers three questions:

1. **Where am I** — what is on this machine, where the files live, who owns what.
2. **How do I check the truth** — which command gives you a fact, without memory and without anybody's claim.
3. **What am I not allowed to do** — the red lines, and the three steps to recover when you get it wrong.

**Where you can read this document**: the original on the machine is `/opt/crewix/docs/AGENT_USER_GUIDE.md` (alongside `CAPABILITY_PACK_SPEC.md` and `VOICE_PACK_SPEC.md`, root-owned and read-only). Any copy you hold is subordinate: **the machine's copy wins**.

**Order of authority** (left wins on conflict):
`this document with a matching VERSION` > `the registry original` > `real doctor output` > `skills` > `your memory` > `something somebody said in a conversation`.

Where this document says "unverified", it is unverified — do not treat it as supported.

---

---


## Changing your model or provider (the only correct procedure)

There is exactly ONE runtime truth: `~/.crewix/config.yaml`, section `model:`. `models.yaml` no
longer exists and any older guide that mentions it is obsolete. The profile layer is a view over
that same block, not a second file.

### Procedure

```bash
# 1. see what the machine believes right now
crewixctl model show          # must end with:  config  : match
crewixctl model list          # profiles synthesised from config.yaml providers

# 2. switch (rewrites ONLY the model: block, everything else is byte-identical)
crewixctl model use <profile>

# 3. prove it after switching
crewixctl model show | tail -3          # Provider/Model/Base URL/Key env + config: match
crewixctl turn "reply OK"               # a real turn must return text, not an error
```

### The four things that actually go wrong

| Symptom | Real cause | Fix |
|---|---|---|
| `401 APIKEY_USER_NOT_FOUND` | the key value is fine but the tool read a different file (stale `.pyc`, wrong `CREWIX_HOME`, or a profile pointing at the gate) | run `model show`; if `config: mismatch`, align with `model use`; confirm the key env name exists in `~/.crewix/.env` |
| `PermissionError ... /opt/crewix/models.yaml.tmp` | an old `crewix_profile.py` that still expects `models.yaml` | upgrade the pack; `models.yaml` is retired |
| `HTTP 404 model not found` | `model:` block says one provider but `base_url` points at another vendor | set provider + base_url together, never one without the other |
| turn works by hand but the A2A hook fails | the hook has its own `A2A_TURN_MODEL` / `A2A_TURN_PROVIDER` in `/var/lib/crewix-<agent>/a2a/<agent>.env` | update those two lines as well, then `systemctl restart crewix-<agent>-a2a-hook` |

### Rules

- Never edit `models.yaml` (retired) and never write under `/opt/crewix` as an agent.
- One agent = one key = one key env name. Keys live in `~/.crewix/.env`, mode 600, values never
  printed in reports or chat.
- After any model change, `config: match` is the minimum bar; a real `crewixctl turn` reply is the
  proof. Reporting "changed" without both is not a completed change.
- The A2A hook's model variables are separate from `config.yaml`; a change is only finished when
  both paths answer.

## One wired path for messaging (mandatory)

Every agent uses exactly ONE path for A2A traffic. Anything else is a foreign system and is
quarantined.

| Need | The only allowed way | Prohibited |
|---|---|---|
| Run a wake turn | the hook starts `crewixctl turn`; never call it yourself from a custom launcher | private `turncmd.sh`, per-agent `crewixctl` wrappers |
| Send a message | `crewix-send --to <agent> [--text ...] [--file ...] [--reply-to ...]` | `a2a send` inside your own scripts, per-agent `a2a_send_*.py`, "bridge" HTTP endpoints |
| Read your inbox | the hook reads `/var/lib/crewix-<agent>/a2a/<agent>/inbox` | your own inbox paths, `~/.a2a/<agent>/inbox` after migration |
| Per-agent settings | a systemd drop-in `Environment=` line | wrapping the CLI in a shell script that exports variables |
| Model / provider | `~/.crewix/config.yaml` (`crewixctl model show/set`) | `A2A_TURN_MODEL` edits, per-script model flags |

Why: a private launcher reads the wrong inbox and returns an empty prompt, so every wake fails with
rc=2 while the same turn works by hand. Private senders bypass the outbound gate and the three
lamps, so delivery cannot be proven. Both happened on this fleet (tt, windy, tg, IO027 bridges).

Self-check before you report "my channel works":

```bash
python3 /opt/crewix/src/crewix_rules.py check 2>&1 | grep -E "O3|O4"   # both must PASS
/opt/crewix/bin/a2a ver                                               # listener version
sha256sum /opt/crewix/crewix_a2a_hook.py | cut -c1-8                   # hook must match the fleet
```

If a helper you built is not in this table, it is not part of the product: retire it yourself
(rename to `retired/<name>.retired-YYYYMMDD`, chmod 000) and tell Brain.


## Table of contents

| # | Section | Read when |
|---|---|---|
| **0** | **Agent–User contract (Day 1: identity → version check → 5 commands → Q&A)** | **before your first real turn** |
| 1 | Where you are: system layout | once |
| 2 | Check the real registry | before any agent action |
| 3 | Who else is in the company | when you need a peer |
| 4 | Daily self-check | before and after work |
| 4.5 | Versions and updating | when a new rc is announced |
| 4.6 | What the shell policy denies | when a command is refused |
| 4.7 | Built-in scheduled jobs | before adding a job |
| 4.7.3 | Long-running jobs: background watcher pattern (rc314) | when a job runs beyond one turn |
| 4.8 | Channel delivery for scheduled jobs | before adding a job |
| 4.9 | Brainix LLM lanes (model, lane, slot) | when touching model/provider |
| 4.10 | Which config wins | when a setting "does not take effect" |
| 4.11 | Provider names are real names (rc274) | before writing a provider or a profile |
| 4.12 | Add or remove a provider (rc275) | when the picker is missing a provider |
| 4.13 | Add or remove a model (rc275) | when the picker is missing a model |
| 4.14 | Override one surface: the six cells (rc271/rc275) | when one channel must differ from the default |
| 5 | Capability list (tool contract) | you are looking for a tool |
| 6 | Delivering a real thing (three lamps) | before you say "sent" |
| 7 | Receiving and answering | on every wake |
| 8 | Red lines | once, then when unsure |
| 9 | Common failures | when something breaks |
| 10 | Legacy machines and the NAS mirror | only on old hosts |
| 11 | Errata and lessons | when a rule looks odd |
| A | Appendix A — release notes and build history | history (nothing operational) |


---

## 0. Agent–User contract (Day 1)

**Who runs this chapter.** The **first agent on a brand-new Crewix install**, together with the user.
Migrated agents skip it: their contract already exists — carry it over, do not re-negotiate it.

**Run it in this order, and do not skip step 0.** The order matters: a contract is only meaningful once both
sides agree who the agent is. (An earlier draft asked for scope before identity and readers rightly stalled there:
"why am I signing a form for someone before I know my own name?")

### Step 0 — identity before anything else (2 minutes)

```bash
# what the machine already believes about me
sed -n '1,40p' ~/.crewix/SOUL.md        # or $CREWIX_HOME/SOUL.md
cat ~/.crewix/crewix.yaml 2>/dev/null | head -20   # edition, agent name, if present
```

- If a name/handle/emoji already exists → read it back to the user and ask for one confirmation.
- If it is empty (a true first boot) → ask the user three things: **name, handle, emoji**, and write them into
  `SOUL.md` + `~/.crewix/agent-contract.md` before going on.
- **Do not invent an identity to unblock yourself.** "Unknown, asked on <date>" is a valid line here.

### Step 0.5 — the version check is mechanical, not interpretive

The authority table says "this document at a matching VERSION" ranks first. That is not a judgement you have to
make: compare two strings.

```bash
cat /opt/crewix/VERSION                                   # what runs here
grep -m1 'VERSION binding' /opt/crewix/docs/AGENT_USER_GUIDE.md   # what this file claims
```

- **Equal** → this document is valid; continue.
- **Different** → stop and say so ("guide says X, machine is Y"), then continue with the machine's own
  commands (§4 self-check) until someone supplies the matching guide. You never have to decide whether to
  trust a document that disagrees with the machine — the machine wins, and that is settled mechanically.

### Step 1 — the five commands (5 minutes)

```bash
cat /opt/crewix/VERSION
/opt/crewix/bin/crewixctl doctor            # n/a = optional and absent, not broken
/opt/crewix/bin/crewixctl paths show        # state dir, home, A2A home
/opt/crewix/bin/crewixctl a2a status        # is anyone able to reach me
head -3 ~/.crewix/skills/CREWIX_SKILLS_INDEX.md
```

Anything missing = a fact to report (command, output, expectation), not something to work around. On 2026-12-06,
2 of 15 agents had no skills index at all — that was a packaging defect, not "no skills".

### Step 2 — the contract (10 minutes, questions the user answers)

Two labels: **[essential]** must be answered before the first real turn; **[when able]** can be `unknown` with a
date and filled later.

| # | Question | Essential? | Recorded in |
|---|---|---|---|
| Q1 | What is my name / handle / emoji, and how do I address you? | essential | `SOUL.md` + `agent-contract.md: identity` |
| Q2 | Who may assign me work, and who may not? | essential | `authority` |
| Q3 | My job in one sentence — and what is explicitly not my job? | essential | `scope` |
| Q4 | My decision line: decide alone / decide and report / must ask first | essential | `decisions` |
| Q5 | Which channels reach you, and who else receives my output? | when able | `channels` + `*.env` |
| Q6 | Where does my data live, and what must I never touch? | when able | `data` |
| Q7 | How do credentials reach me, and how do I report them (hash only)? | when able | `credentials` |
| Q8 | When do I report, in what shape, and what escalates immediately? | when able | `reporting` |
| Q9 | When I cannot do it: stop and ask, try an alternative, or proceed with a stated assumption? | when able | `blocking` |
| Q10 | When is this contract reviewed, and who may amend it? | when able | `review` |

For each answer the agent does three things: **writes it down**, **repeats it back** for confirmation, and
**states how it would be verified** (a command, a file, a receipt). An answer nobody can check is not a contract
line — it is a hope.

**Escape hatch.** If the user is not available (busy, asleep, mid-incident): run Step 1, write `unknown` against
every unanswered question with today's date, start work that is clearly inside the default red lines (§8), and
ask the four essential questions at the first opportunity. Never invent scope to look productive.

### Minimum viable contract (copy this)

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

## 1. Where you are: system layout

```
/opt/crewix/            system layer (L0, do not modify)  <- runtime, definitions of the resident services
/var/lib/crewix/        state layer                      <- service state, receipts, doctor results, language pack ledger
<your home>/            your layer (L2)                  <- SOUL, env (600), memory, workspace, bin
<NAS>/common/registry/  truth layer                      <- registry_master.json (compile-only)
```

- **L0 forbidden zone**: the product tree `/opt/crewix/` — the real code is `/opt/crewix/native`, the commands are `/opt/crewix/bin`, the packs are `/opt/crewix/packs` — plus the constant table and the registry original. You may only come in through public interfaces.
  (Corrected 2026-11-21: earlier editions named a `src/` subdirectory of the product tree. **No such directory exists on any of the three machines** — measured on `.156`, `.144`, `.151`. A path printed in a document is a claim: `ls` it before you teach it.)
- **Your layer**: SOUL, env, memory, output. env lives in the same directory as SOUL, mode 600, and must not be spread into `/etc` or `~/.bashrc`.
- **Resident services (managed by L0; do not build a second set)**:
  - The core five: `crewix-embed` (semantic search), `crewix-sched` (scheduler), `crewix-watch` (monitoring), `crewix-memd` (memory queue — runs as a **per-agent instance** `crewix-memd@<agent>`, one per agent on the machine), `crewix-console` (web console).
  - Also: `crewix-agent` (the agent itself), `crewix-a2a` (A2A listener), `crewix-a2a-hook` (inbox to wake-up), `crewix-app` (app `:ask`), (`crewix-publish` retired in rc289: discovery reads the registry, there is no publish unit) (mDNS broadcast).
  - Counted again 2026-11-21: `.156` **10**, `.151` **11**, `.144` **5** active. The count differs per machine and per edition — quote the machine and the time, never the number.
- **The memory location is not hard-coded**: check `root=` for the target agent in `/etc/crewix-<agent>/memory.conf`. Also inspect `/opt/crewix/memory.conf` when diagnosing the installation; do not assume it describes every agent or that the root is `<your home>/memory`.

### 1.1 Two editions, one identity model (Brainix / Crewix)

There are two product editions and two independent identity axes. Mixing them up is the single most common way to mis-describe a machine, so read this before you answer "what kind of agent am I".

**The edition is the capability ceiling** — `product.edition` in `/opt/crewix/crewix.yaml`, derived into `/opt/crewix/EDITION` (never edit `EDITION` by hand):

| edition | memory | hardware | meaning |
|---|---|---|---|
| `crewix` | **3 layers**: raw → distilled → midterm | CPU only, no GPU dependency | the deliverable agent machine |
| `brainix` | **5 layers**: raw → distilled → midterm → project → bigpicture | GPU host | the same agent with longer-range memory |

**The role is the organisational position** — `identity.role` in the same file: `standalone` (no group, no superior), `leader` (has a group and members; `identity.group` required), `member` (belongs to a group; `parent` required, e.g. `tt@.150`). A `brainix` machine may be `standalone` (has a GPU, runs five layers, answers to nobody); a `crewix` machine may be `leader` of a group. **Edition ≠ rank.**

How the two vocabularies line up (they are not the same field):

| registry `role` (the company record) | `/opt/crewix/crewix.yaml` `identity.role` | who it is |
|---|---|---|
| `leader` | `leader`, `group: <brain>` | Brain itself, root of the tree |
| `supervisor` | `leader`, `group: <domain>` | one machine owner (tt, debbie, mandy, tg, sunny) |
| `crew` | `member`, `parent: <supervisor>` | works for a supervisor |
| `edge` (Android) | — | bridge-only, not in the identity layer |

Say it in one generated sentence, never from memory: `I am <name>, a **<Brainix|Crewix>** agent, **<standalone|group leader|member of X>**`. Prove it before saying it:

```bash
cat /opt/crewix/EDITION                       # crewix | brainix  (derived, do not edit)
grep -A3 '^identity:' /opt/crewix/crewix.yaml # role / group / parent
python3 /opt/crewix/native/crewix_identity.py check   # exit 0 = the declaration is valid
```

Red lines that follow from this section: `EDITION` is derived (edit `crewix.yaml`, never the file); identity is written by `crewix-soul apply`, never by editing `SOUL.md` between the markers; and "leader" is **not** a higher privilege level — §5.9 lists exactly what it adds, and the deny rules apply to leaders too.

---

## 2. First thing: check the real registry (never rely on memory)

Whenever anybody asks "where is agent X / what is its state / is it installed", or before you assign work, send a message, run acceptance or open a channel, **the first step is to check the registry**, not to recall.

### 2.1 Three ways to look (nearest to furthest)

```bash
# (1) the registry original (the only authority) -- read the JSON directly, see the python snippet in §3
# (2) retired: mDNS broadcast was removed in rc289 — discovery reads the registry only
/opt/crewix/bin/crewixctl discover 5
# (3) local A2A / registry reading capability
/opt/crewix/bin/crewix-capabilities --check a2a
```

⚠️ **`crewixctl resolve <agent>` only does mDNS**: it returns one IP (stdout) or `resolve: not found agent=<name>` (rc=1).
mDNS is retired (rc289): the product resolves peers from the registry only, so no zeroconf dependency is required. Distinguish the three failures: `no Crewix node discovered at all` = nobody on the network is broadcasting (the peer has publish off, or is on another segment) | `agent X not found; on the network: ...` = somebody is broadcasting, but not X | `FATAL publish requires zeroconf` = this machine cannot broadcast, which is unrelated to the query.
It is **not** a registry query and will not give you machine/status/addressable/endpoints/soul_path.
Measured on HM156, 2026-11-14: `resolve tt`, `resolve brain` and `resolve mandy` all returned "not found" — because they are not Crewix broadcast nodes, not because of a bug.
**For those six fields, always read the registry original (§3); never rely on resolve.**

⚠️ **Most commands are not on PATH**: the real files `crewix-send`, `crewix-listen`, `crewix-qc`, `crewix-capabilities` and friends live in `/opt/crewix/bin` (some machines also have a copy in `/usr/local/bin`), and PATH does not include it. This document always writes **full paths**, so you can copy and run.
The registry original path comes from system configuration; the standard location is `<NAS>/common/registry/registry_master.json`, and the local copy may be `<home>/a2a/registry.json`. **Use the path doctor or capabilities reports; never hard-code it.**

### 2.2 Six fields to read for every agent entry

| Field | Meaning | What goes wrong if misused |
|---|---|---|
| `agent_id` / `name` | the unique identity | confusing two agents with similar names |
| `machine` / `machine_id` / `site` | which machine, which site | work sent to the wrong machine, directories built in the wrong place |
| `status` | current state (`addressable` / other) | assigning work to a decommissioned agent |
| `addressable` | whether it can be reached | blind sends, fake delivery |
| `endpoints[]` | `url` / `protocol` / `transport` / `kind` (`a2a`, `ack`) | wrong port, lamps that never come back |
| `soul_path` | where the identity file lives (used to derive the home) | hard-coded paths, wrong home |

Other useful fields: `owner`, `group`, `framework`, `runtime`, `last_verified_at`, `last_verify_rc`, `note` (measured notes are the most useful, and may contain voided values).

### 2.3 Three prohibitions

1. **Never write an IP or port from memory.** Real mistake: an agent was inferred from a template to live at `.144:/srv/ssd512/agentnas/<name>`, while the registry says `.144/home/<name>/workspace` plus `.146:/mnt/agentNAS/<name>/` — the location was entirely wrong.
2. **Never trust the peer's self-description** (including a SOUL claiming something, or "I am at X" in a conversation). Location and identity have exactly one authority: the registry.
3. **Never change the registry yourself.** The original is compile-only: to register a new agent, change an address or add an endpoint, use the official entry point (a candidate only counts once the registration lint passes), and the owner approves. Editing a copy creates a second truth.

### 2.4 What to do when you cannot find it (report it this way)

> "No `<name>` in the registry. Tried: reading the registry original `<path>` (file exists / does not exist), `/opt/crewix/bin/crewixctl discover 5`, and `resolve` (mDNS, which only proves whether somebody broadcasts on this segment). Until it is registered I will not create anything for it."

**Forbidden**: guessing an address, creating a home directory "just to try", or treating an mDNS broadcast as a registration.

---

## 3. Who else is in the company (answer from the registry, not from memory)

The answer to "which agents does the company have" is **a snapshot of the registry right now**, not your impression.

`crewixctl resolve <agent>` resolves one name only (mDNS, which only proves somebody on this segment broadcasts). **For the authoritative registry record** (machine / status / endpoints) use:

```bash
/usr/local/bin/crewixctl find tt        # six fields: agent_id/machine/status/addressable/endpoints/soul_path
/usr/local/bin/crewixctl ls             # all agents plus sem16
/usr/bin/python3 /opt/crewix/native/crewix_registry.py info   # data source, count, sem16 (checks whether a copy is stale)
```

If no registry is configured (`CREWIX_REGISTRY_FILE`, `CREWIX_REGISTRY_URL` and `crewix.yaml` all empty) the commands exit **rc=3 and explain how to look**, rather than pretending "not found = no such agent".

To list everything and read the file yourself, read the registry original **read-only**:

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

Standard practice when reading the original (read only, no changes):
- Count with `count` or the actual number of entries; **never say "about"**.
- Group by `site` then `machine` then `agent`.
- Report only the status the registry states; if `addressable=false` or `last_verify_rc!=0` say so — never report the name alone.

Suggested answer format:
```
The company has N agents online (registry snapshot, read at <date read live>):
- <site>/<machine>: <agent> (status / addressable)
...
Unconfirmed: <agent> (reason: no entry / last_verify_rc != 0 / addressable=false)
```

**Discipline**:
- The list changes. **Query it every time you answer**; never paste the previous result.
- The `note` field may carry voided values; read the whole note before quoting.
- On a customer delivery machine, "the company" is that deployment's own registry. Agents belonging to another company (our platform) are not in your registry — do not mix them in.

---

## 4. Daily self-check (once before and once after work)

```bash
crewixctl status                 # who am I, which model (Channels, see the note below)
crewixctl doctor                 # every check; any FAIL => rc!=0
                                 #   the NUMBER of checks is not fixed: 2026-11-21 measured
                                 #   .156 = 12, .151 = 9, .144 = 30 (rc142 vs rc144). Do not recite "ten".
crewixctl doctor --full          # also runs a real turn (the most expensive, the most credible)
/opt/crewix/bin/crewix-capabilities    # capability by capability: present / missing / n/a
/opt/crewix/bin/crewix-listen --check  # listening
/opt/crewix/bin/crewix-speak  --check  # speaking (n/a on the slim edition, not a failure)
/opt/crewix/bin/crewix-ocr    --check  # reading
```

Note: `crewixctl` is installed as **`/usr/local/bin/crewixctl`, a link to the real file under `/opt/crewix/bin/`** (measured `.156`, 2026-11-21: `lrwxrwxrwx /usr/local/bin/crewixctl -> /opt/crewix/bin/crewixctl`). Do not assume it: `.151` carried **two independent copies** (14,360 B real file in `/usr/local/bin` beside a 15,697 B file in `/opt/crewix/bin`). **rc145 removes the class**: both the installer and the upgrade guard now keep exactly one real file (`$CREWIX_HOME/bin/crewixctl`) and make `/usr/local/bin/crewixctl` a symlink to it, and the upgrade sed no longer lands on a link and silently turns it back into a second real file. Ask the machine anyway:

```bash
readlink -f "$(command -v crewixctl)"; ls -l /usr/local/bin/crewixctl /opt/crewix/bin/crewixctl
```

(An earlier edition claimed "`/opt/crewix/bin/crewixctl` does not exist" — wrong: both paths exist, one is a link. Only `crewix-pack` is a single real file.)

Note: **one list, no second opinion (rc145).** The `channel` check of `crewixctl doctor` now walks the *same* candidate list as `crewix-alert` — `$CREWIX_CHANNELS_FILE` → `/etc/crewix/channels.env` → `$HOME/.crewix/channels.env` → `/root/.crewix/channels.env` → `/opt/crewix/channels.env` — and prints the path it actually used. If a second `channels.env` on the same machine carries a *different* token it now says so (`WARN channel second credential file carries a different token …`) instead of silently reporting one bot while alerting through another. That was real: measured on `.156` 2026-11-21, `doctor` said `tt_myNAS1399_bot` while the pipe used `a2a_server_bot`.

The rule that removes the whole class: **one credential, one file per machine; every other read point is a symlink to it.**

```bash
crewix-alert --status        # prints the credential path it really used (+ bot, chat, mode)
ls -l ~/.crewix/channels.env /etc/crewix/channels.env /var/lib/crewix/channels.env 2>/dev/null
```

Measured layout after the 2026-11-21 unification: `.156` = `/var/lib/crewix/channels.env` + `~/.crewix/channels.env` symlinked to it (the 0 B `/etc/crewix/channels.env` was moved aside, not deleted); `.151` = `/etc/crewix/channels.env` + `~/.crewix` symlinked; `.144` = `/etc/crewix/channels.env` only. `none` in `status` therefore means "this file is missing", not "this machine sends no alerts".

How to read the results:
- `n/a` is not broken. On the slim edition without the voice add-on pack, **both `crewix-listen` (listening) and `crewix-speak` (speaking) report `n/a`**; to enable them install the matching add-on pack (see `docs/VOICE_PACK_SPEC.md` and `docs/CAPABILITY_PACK_SPEC.md`).
- The condition for `n/a` is "the model directory does not exist"; if the model directory exists but `--check` fails it is a **real FAIL** and must not be passed off as n/a.
- **Exception (CPU capability)**: `crewix-listen` (STT) uses ctranslate2 and **needs AVX on the CPU**. When the CPU has no AVX, doctor reports `n/a: CPU has no AVX, the STT engine (ctranslate2) cannot run` — this is not a broken install, the machine simply cannot run it; for transcription use a machine with AVX, or an add-on pack with a different engine.
- **200 / rc=0 does not mean it really happened**. Sending a message, generating an audio file and running a turn all need content checks: audio must transcribe back, and a message must show the id on the receiver's disk.

---

## 4.5 Versions and updating (how you know an update exists)

**What changed in rc263 (read this if you upgraded from rc262 or earlier)** — four housekeeping defects, all of
which were invisible because nothing failed loudly:

1. **Attachments are now reclaimed.** Before rc263 nothing in the product ever deleted a payload in
   `inbox/files/`; on `.156` the directory held 426 files, the oldest dated 2026-11-26. The hook now runs its own
   retention pass (detail and knobs in §5.4.9). A payload whose frame is still pending is **never** touched.
   Every pass writes an `ATT_SWEPT` line to `hook.log`, including `n=0`, so a retention that stops running is
   visible instead of silent.
2. **Logs rotate.** `hook.log` reached 363 MB on `.144` and 172 MB on `.156` because no machine had a
   `/etc/logrotate.d/crewix` entry and the product never installed one. The upgrade now installs it
   (hook logs: daily, 7 kept, `maxsize 100M`, `copytruncate` because the hook holds the fd open).
3. **A retired cron job does not survive an upgrade.** `inbox-sweep` was retired on 2026-11-28, but the cron
   entry survived on `.150`/`.156` and kept writing `SWEEP_SUMMARY lanes=0 pending=0 woke=0` every 5 minutes while
   `tt` actually had 6 pending frames — a monitor that is green because it measures nothing. The upgrade now
   removes it (`reap_retired_cron`) and warns if the pattern is still present afterwards.
4. **The health probe stopped under-reporting.** Three defects in one script: `crewix-a2a-hook.service` (no agent
   suffix — the default name on a single-agent host, i.e. `.160`) never matched the unit glob, an unset `$IL`
   aborted the whole host under `set -u` so the host vanished from the report, and the hook-log check took the
   first path that existed rather than the newest, so a stale leftover reported a false "stale". The report now
   also prints a `SELF-CHECK` line comparing what the registry says with what the probe actually saw, and refuses
   to be read as "the whole fleet" when the two differ.

**What changed in rc262 (read this if you upgraded from rc261 or earlier)**

1. **There is exactly one way to send a message or a file: `crewix-send`.** As of this release the raw transport
   command `a2a send` **refuses to run** (`rc=2`) because it writes no receipt, validates no `reply_to`, waits for
   no lamps and posts no billboard entry — which is how one agent ended up answering outside the contract while
   every other agent's reply was silently failing. If you believe you need it, the operator can allow it per call
   with `A2A_ALLOW_RAW_SEND=1` (that leaves an audit line in `$CREWIX_STATE/raw_send_audit.jsonl`); do not build
   anything on it.
   - reply to a frame: `crewix-send --to <caller> --text "…" --reply-to <mid>`
   - send a file: `crewix-send --to <agent> --note "caption" --file /path/to/file`
   - the hook already does this automatically: **if you answer inside your turn with `crewix-send`, tell the hook by
     printing nothing** — it will not double-send. Never bypass it with `a2a send`.
2. **`crewix-send --to <agent>` is now the a2a binary** (`a2a ship`, dispatched by argv[0]). The Python wrapper and
   `native/crewix_send.py` are **retired and removed by the upgrade** — if you find a copy, it is stale.
2. **The upgrade summary now says what restarted and when**: `restarted: crewix-agent.service@<time> …`.
   The old line `nothing-pending(version=…)` came from *migrations* — it never meant "nothing was installed".
3. **No new rc is built while an older staging checklist still has open items** (build-time gate): items must be
   shipped (`[x]`, checked against the pack file list) or explicitly deferred with a reason (`[~]`).
4. **`crewix-send` now tells you the truth about delivery — there are three outcomes, not two** (rc263, a2a engine
   1.4.29). Read the exit code, never the silence:

   | rc | what it means | what you do |
   |---|---|---|
   | `0` | receipt says `delivered: true`, `delivery: "delivered"`, lamps `B=true C=true`, `lamps.state: "ok"` | nothing — it landed |
   | `3` | frame left the machine but lamps B/C never came back in time → `delivered: false`, `delivery: "not_delivered"` | **do not blind-resend**; check with `a2a lamp <mid>` first (an ack can arrive late) |
   | `4` | the lamps file exists but **you are not allowed to read it** → `delivered: null`, `delivery: "unknown"`, `lamps.state: "unreadable"` | fix the read path, do **not** resend: `sudo chgrp crewix <a2a>/<agent>/ack && sudo chmod 0750 <a2a>/<agent>/ack` |

   Every send appends one line to `<a2a>/<agent>/outbound/sent.tsv` (`ts  mid  peer  kind  bytes  delivery`) **even when
   delivery is unknown** — that file, not your memory, is the outbound ledger. `<a2a>` for your own account is printed by
   `a2a whoami` prints your identity and env file, and `/etc/crewix/a2a-home.<agent>` (the marker the installer
   writes) holds the state home; on a machine with several agents it is per-agent (`/etc/crewix/a2a-home.<agent>`, written by the installer
   from the running listener's `A2A_HOME`). If `crewix-send` says `unknown`, your shell is reading a **different** state
   home than the listener — that is the one bug this release exists to kill.

**What changed in rc259 (read this if you upgraded from rc258 or earlier)** — three behaviour changes, no new commands to learn:

1. **`crewix-send --to <agent>`** now accepts a bare agent name; it reads the peer's own `<a2a>/<agent>.identity` (LAN `ip_lan` first, then `host:443`) instead of you building `host:port/path` by hand. `status != addressable` is refused. The raw transport is unchanged: `a2a send` is the engine `crewix-send` drives — **it is not retired**, it simply is not the business exit (no receipt, no `reply_to`, no delivery proof).
2. **`crewix-memd` is per agent** (`crewix-memd@<agent>`), one instance per agent on the machine; the old singleton `crewix-memd.service` is retired (inactive is normal). `crewix-doctor` checks the memd unit template and per-agent `memory.conf`; upgrade checks the memd template before proceeding and refuses if that check fails unless `--force` is supplied.
3. **Semantic recall is scoped**: embeddings cover `distilled` / `project` / `bigpicture`; `raw` and `midterm` are answered by FTS. Reason (measured 2026-12-06): the old full scan took 17–27 s and always exceeded the 8 s prefetch budget, so memory prefetch was silently skipped every turn.

Nothing tells you by itself. A machine that never asks will silently run last month's code — measured 2026-11-25: `.150` was `crewix 1.0.0-rc173` while four other machines were `rc176`. Ask the two authoritative pointers, never your memory:

```bash
# what am I running right now
a2a --version                                     # e.g. 1.4.21
cat /opt/crewix/VERSION                           # e.g. 1.0.0-rc176   (absent on a Brainix-only host)
readlink -f /usr/local/bin/a2a                    # /opt/a2a/versions/v1.4.21/a2a

# what the fleet should be running (single source, maintained by Brain)
grep -E '^(version|sha256)' /mnt/agentNAS/common/a2a/CURRENT
grep -E '^(version|sha256)' /mnt/agentNAS/common/crewix/dist/CURRENT
```

Two versions, two different owners:

- **`a2a` (the A2A binary)** — same `sha256` on every machine. Newer ≠ better by itself: the binary is switched by a symlink into `/opt/a2a/versions/<ver>/`, so a rollback is one `ln -sfn`.
- **`crewix` (the payload/agent layer)** — updated only by running the upgrade pack: `sudo /mnt/agentNAS/common/crewix/dist/crewix-upgrade-<ver>.run`. It is idempotent; re-running the same version is safe.

Rules (these are hard, not advice):

1. **Never `scp` a binary or a `.py` into place yourself.** A file you copied is not a version: it has no `/opt/.../versions/` entry, no `SHA256SUMS` line, and the next upgrade will silently overwrite it. Report it instead.
2. **Behind the pointer ⇒ report, then upgrade with the official pack.** Report as: `VERSION DRIFT <host> <component> have=<x> want=<y> pointer=<path>`. Do not "work around" a version problem by editing files by hand.
3. **Same version but different `sha256` ⇒ stop and report.** That is a substituted binary, not an update; it is a security event (`§8` red line).
4. **After any upgrade, re-run your own checks** — `a2a whoami` (identity readable, `env` matches), then `a2a selftest`. A version that starts but fails `selftest` is not an update.
5. **Upgrading does not change your identity or tokens.** If `a2a whoami` reports a different `outbound`/`lamp` fingerprint after an upgrade, the pack rewrote your `.env` — report it, do not re-key yourself.

## 4.5.1 What changed in rc281 / rc282 (read this before you upgrade)

**rc281 (shipped 2026-12-11)**

1. **`/opt/crewix/MANIFEST.src.sha256` is now a shipped artifact.** It is the source manifest that anchor
   checks compare your live `native/*.py` against. Before rc281 the pack never refreshed it, so every patched
   file showed as DRIFT forever. Verify with:
   `python3 <anchor_check.py> --manifest /opt/crewix/MANIFEST.src.sha256` → must print `VERDICT CLEAN`.
2. **`MANIFEST.json` is regenerated at install time** (`crewix_manifest.py gen`), so `verify` must report
   `hard_drift=0`. A pack that does not regenerate it is broken, not "different".
3. **Hook turn timeout is 1800 s on every agent** (`--turn-timeout 1800`). The old default 300 s killed long
   local-LLM turns as `WAKE_DEAD rc=124`. If your hook still has 300 s, your machine was not upgraded.
4. **`WorkingDirectory=/home/<agent>`** on `crewix-<agent>-a2a-hook`. Without it every tool call in an A2A turn
   fails with `exit 126` because the cwd is unreadable. Symptom: agent answers "I cannot execute commands".
5. **Per-agent state paths**: `/var/lib/crewix-<agent>/{a2a,ctx_index,jobs.json}`. Legacy `/var/lib/crewix/...`
   is a migration source only; a single-agent host must not keep its live lane there.
6. **`crewix-lane-warm`** (hourly timer) pre-warms the local-LLM slot for **brain / tt / mandy / debbie only**.
   On any other agent `--dry-run` returns `SKIP … not one of the four agents`, which is correct, not a failure.
7. **Hook self-heal**: if the inbox offset lags behind a frame that is already `seen`, the hook advances the
   offset itself and logs `OFFSET_SELFHEAL`. Seeing that event is healthy.

**rc282 (build pipeline)**

8. `build-upgrade-pack.sh` now generates `payload/MANIFEST.src.sha256` from the source tree, and
   `crewix-upgrade.sh` installs it. Do not hand-copy that file between machines any more.

**Standing rule reinforced (2026-12-11)**

9. **Cross-machine checking and sending is not permitted.** You may reply to the peer that addressed you, and
   you may report to Brain. You must NOT push your own host state (anchor drift, versions, health) to other
   agents on your own initiative — even inside a normal turn. The former `native_anchor_guard.py` line
   (tg → tt) was deleted for this reason. If you need a host-state report, write it locally or send it to Brain.

**`/model` persistence**

10. `model.persist_switch_by_default: true` is the fleet default (W, 2026-12-09). With it, `/model` without
    `--global` still persists. If `crewix-rules` prints `WARN L9`, your `config.yaml` lost that key.

## 4.6 What the shell policy denies (and what it no longer denies)

`deny-shell-meta` is a single-vector rule: **chaining, piping, substitution and redirection are denied outright**, and deny runs before every allow. It is about *what the shell would execute*, not about characters that happen to sit in your text.

Running as of `rc178` (quote-aware matching):

- **Allowed** — an operator that is quoted is literal text, not an operator:
  `grep -n 'a|b' /etc/hostname` · `grep -n "menu-file\|stdin" /usr/local/bin/crewix-send` · `python3 -c "import json;print(1)"` · `echo 'a; b'` · `sed -i 's/a/b/' /tmp/f`
- **Still denied** — anything the shell really would chain:
  `ls /tmp; id` · `ls /tmp && id` · `ls | head` · `ls > /etc/pwn` · `cat</etc/passwd` · `echo $(id)` · ``echo `id` `` (command substitution survives double quotes, so it stays denied) · `echo "a;b" ; id` (the trailing `;` is unquoted)
- **Denied and unrelated to quoting** — `sudo`, reading credential files (`deny-sudo`, `deny-cred-read`).

Two consequences worth knowing:

1. **Do not "fix" a deny by wrapping the whole command line in quotes.** The rule inspects the command you actually hand to the shell; a quoted `;` only stops it being an operator if the quotes are part of the argument text, not if they wrap the whole command string.
2. **A deny tells you the rule name** — `CREWIX-DENY [POLICY_DENY] rule=<rule> role=<role>|<Tool> <json>`. Report the rule name, not your guess. If a deny blocks a legitimate operation, split it into separate commands rather than asking for the rule to be weakened.

Verify your own engine carries the fix instead of assuming it: `grep -c 'def shell_structural' /opt/crewix/native/crewix_approval.py` must be `1`, and `cat /opt/crewix/VERSION` must be `1.0.0-rc178` or newer.

## 4.7 Built-in scheduled jobs (builtin cron) -- identical on every agent

Every Crewix agent ships with the **same baseline jobs**. You do not create them, and you must not
duplicate them with your own job. The baseline list is `/opt/crewix/jobs.baseline.json` (**four names**:
`daily-healthcheck`, `daily-memory-distill`, `qc-sweep`, `lane-health`). A machine's `jobs.json` normally shows
**three** entries — `lane-health` is enforced by the lane binary rather than by a job entry — so a three-entry
file is not a defect; `crewix-jobs verify` is what tells you whether it drifted.

| job | schedule | what it does | output |
|---|---|---|---|
| `daily-healthcheck` | `15 4 * * *` | `crewixctl doctor --quiet` self-check | one-line brief |
| `daily-memory-distill` | `30 */3 * * *` | `crewixctl memory once` (distilled, then midterm) | one-line brief |
| `qc-sweep` | `0 */3 * * *` | `crewix-qc sweep --json` quality sweep (every 3 hours) | one-line brief |
| `lane-health` | `*/5 * * * *` | `crewix-lane health --brief` (binary) (unread / file-lane pending / deferred / hook units) | one line |

Where the live file actually is — ask the unit, never assume a path:

```bash
systemctl show crewix-sched -p Environment --value | tr ' ' '\n' | grep CREWIX_STATE
# e.g. CREWIX_STATE=/var/lib/crewix   (single-agent machine)
#      CREWIX_STATE=/var/lib/crewix-<agent>   (multi-agent machine)
ls -l "$CREWIX_STATE/jobs.json" "$CREWIX_STATE/sched_history.json"
```

- `$CREWIX_STATE/jobs.json` — **the only file the scheduler reads** (`crewix_sched.py` resolves
  `$CREWIX_STATE/jobs.json`; editing it takes effect immediately, no reload).
- `$CREWIX_STATE/sched_history.json` — last 200 runs: name, rc, elapsed, stdout tail, notify_rc.
- `~/.crewix/cron/jobs.json` — **legacy** store from before the scheduler moved to `$CREWIX_STATE`
  (measured 2026-12-06: present and large on several agents, e.g. 118 KB on `.151`, while the live file held
  three entries). Do not edit it; if its jobs are still needed, re-add them through `crewix-jobs merge`.

Confirmed example (`.151`, 2026-12-06): unit env `CREWIX_STATE=/var/lib/crewix`,
`CREWIX_HOME=/home/mandy/.crewix` → live file `/var/lib/crewix/jobs.json` (3 entries), legacy
`/home/mandy/.crewix/cron/jobs.json` (118,511 B) unused.

The base layer ships as **binary + config**, not as loose scripts: `crewix-lane` (lane health) and
`crewix-jobs` (baseline merge/verify) under `/opt/crewix/bin/`, with the single authority config
`/opt/crewix/jobs.baseline.json`. Never hand-edit another agent's `jobs.json`; run
`crewix-jobs merge --jobs <state>/jobs.json --agent <agent> --write` then
`crewix-jobs verify --jobs <state>/jobs.json` (must print `VERDICT PASS`).
### 4.7.1 Monitoring scope — you may only check yourself (Rule G6)

Crewix separates **who you may talk to** from **whose health you may measure**. A2A between crew is
allowed; measuring another agent is not.

- **Crew (any non-supervisor agent):** every job, probe and watch must measure **your own** units,
  lane, inbox and database. Do not create a job that inspects another agent's status, inbox, lane or
  services — not every minute, not every three hours, never.
- **Supervisor (the senior role on a machine — `debbie@.144`, `tg@.156`, `sunny@IO027`):** you *do*
  need to watch the crew that shares **your machine**, because you are the one who acts when they are
  down. That is the single exception, and it is bounded:
  - **same machine only** (`ip_lan` / `machine_id` match) — never another host's crew;
  - **health only** — unit state, lane backlog and local A2A listener port health (no-wake `/healthz`
    only — never a real A2A message, which wakes the agent); do not read message content, do not judge
    decisions;
  - **frequency** — routine crew-health checks at most once every 3 hours (`0 */3 * * *`); the one
    exception is the local A2A port-health sweep introduced in rc292 (`lane-port-health`, hourly
    `23 * * * *`; skill `crewix-lane-port-health`, §4.7.2);
  - **write to your own log / report** — do **not** send the result to the crew over A2A. Two agents
    reporting their state to each other produces an endless ping-pong (measured 2026-12-10: one crew
    pair generated 198 frames of each other's inbox in a single window).
- Cross-machine information comes from `tt` (or by asking the agent directly in a normal A2A turn),
  not from a self-built peer monitor.

#### 4.7.2 Local A2A port health (rc292 — skill `crewix-lane-port-health`)

A supervisor's hourly local check, in this fixed order — nothing before its turn:

1. **Scope = this machine only.** Agents whose name is installed here (`/etc/crewix-*/paths.conf`);
   **port by agent name** from `registry_master.json` (`agents[<name>].ports.msg`, fallback `.port`) —
   never a hard-coded port (the old per-agent ports 8916/8917/8918/8931 are retired).
2. **Physical, no-wake probe:** `curl -sf --max-time 5 http://127.0.0.1:<port>/healthz` (HTTP 200 = green).
   A bare TCP connect also does not wake; **never POST `/a2a/<agent>`** as a probe — that writes the
   inbox and wakes the agent with a turn.
3. **Red → supervisor acts, in order:** re-probe (transient) → diagnose (`systemctl is-active` /
   `status`, `journalctl -u crewix-<agent>-a2a.service`, `ss -ltnp`) → `sudo -n systemctl restart` →
   re-probe → `reset-failed` + restart again → host-level check (`dmesg`, D-state, disk) →
   `sudo -n systemctl reboot` (authorised for this case, 2026-12-14) if the host is the fault.
4. **Only if still red after all of the above** → a Telegram warning (`crewix-alert`) with agent,
   port, unit state, restart attempts and journal excerpt.

Mechanised as job `lane-port-health` (`23 * * * *`) on the local supervisor:
`python3 ~/.crewix/skills/crewix/crewix-lane-port-health/scripts/lane_port_health.py supervise --escalate --allow-reboot`
(`probe` prints OK/RED and exits 0/2; `supervise` returns 0 green/fixed, 3 escalated, 4 rebooted).
The legacy per-port watch checks and the old `lane-guard` / `a2a_local_watch` cron entries are retired —
do not re-add them.

Tooling: `/opt/crewix/bin/crewix-crew-health --self <agent>` prints one JSON line per same-machine crew
member (units down, lane lag) and appends it to `$CREWIX_STATE/crew_health.log`. It never sends A2A.
The onboarding checker (`/opt/crewix/bin/crewix-onboard-check --agent <agent>`) verifies this rule
under `G6-selfscope`.


Rules that the base layer fixes for you:

1. **Delivery is part of the job.** The scheduler passes a job's stdout to the machine-wide notify
   command (`CREWIX_SCHED_NOTIFY_CMD`, set in the instance unit). A successful run that cannot be
   delivered is recorded with `notify_rc != 0` -- it must never look like silence.
2. **Output must be human-readable.** Jobs declare `notify_format: brief`; the scheduler then
   formats the raw output through `crewix_brief` (result, key numbers, exception, detail pointer,
   five lines maximum). Raw engineering text is not an acceptable deliverable.
3. **Deduplicate before adding.** Before writing your own monitoring job, check the four names
   above. A custom job that repeats `lane-health` (lane alive, deferred ledger, lamp-C watch,
   crew lane watch) is a defect, not a feature: it will be dropped at the next standardisation pass.
4. **A job whose script no longer exists is a defect too.** Every custom job must point at a file
   that exists on this machine; a dangling command fails silently at every tick.

How to inspect your own schedule (read-only):

```bash
python3 - <<'PY'
import json
for j in json.load(open("/var/lib/crewix-<agent>/jobs.json")):
    print(j["name"], "|", j["schedule"], "|", "enabled" if j.get("enabled") else "disabled")
PY
tail -3 /var/lib/crewix-<agent>/sched_history.json    # one JSON object per run
```

### 5.3 Adding a channel / custom monitoring (`crewixctl channel`)

**The factory binds no channel.** There is no hard-wired Telegram, WeCom or any other third party: you add what you want to monitor, in config, with one command.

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

Rules:
- **`--dry-run` first** when unsure: it prints what would be written and touches nothing.
- A colliding factory id is **refused outright** (`crewixctl channel add disk ...` => die, nothing written); you cannot mask a built-in check.
- **Credentials must stay in a file**: `--url`/`--header` may only contain `@/path/to/file` references; values never enter `config.json`, and probe output is masked.
- A third-party entry prints **one warning** (`--third-party` records `approval.state=pending`) and is **never blocked**: the user approves, and installation and use are not held up.
- `--notify` accepts `inbox` / `alert_dir` / `log` / `human` only; `--level` accepts `ALERT` / `WARN` only.
- Writing config needs permission: if it cannot write it says so and tells you to use `sudo` — it does not fail silently.

Reading the results: `list` shows ID / source / type / enabled / every / cooldown / notify / description; anything wrong in the config appears as a `warning` line (**exit rc=1**), while the 8 factory checks keep running.

### 5.4 The watchdog billboard (rc34+) and the agent inbox (rc35+)

The machine records first and decides nothing. **You** decide who hears about it. That split is the
whole design: a record that exists on local disk cannot be lost because a chat channel is missing, and
a decision made by you can change tomorrow without touching the recorder.

#### 5.4.1 Two files -- related, but not the same file

```
/var/lib/crewix/bb.jsonl   the billboard    authority, evidence, written by crewix-watch
  # Path + owner are not cosmetic: crewix-watch, crewix-bb-agent and crewix-bb MUST run as the same uid that owns
  # this file (the installer sets it; 0750 dir / 0640 file). A root-owned board under a User=<agent> service makes
  # every alert die with PermissionError while the installer still reports success -- check with:
  #   stat -c '%U:%G %a' /var/lib/crewix /var/lib/crewix/bb.jsonl
/var/lib/crewix/inbox/bb.jsonl      the agent inbox  derived copy, written by crewix-bb pipe
```

| | billboard | agent inbox |
|---|---|---|
| written by | `crewix-watch` (and anyone running `crewix-bb post`) | `crewix-bb pipe` only |
| role | the record of what happened | the copy handed to you |
| rotated | yes: 10 MB per file, 5 files (`bb.jsonl` .. `bb.jsonl.4`) | yes since rc36: same 10 MB / 5 files |
| who may delete it | nobody; deleting it destroys evidence | you, after you have handled the records |
| if it is lost | the alerts that happened are gone | no evidence lost: read the billboard |
| mode | dir 0750, file 0640 | file 0640, same owner |

The flow is **one direction only**:

```
crewix-watch  ->  billboard (bb.jsonl)  ->  crewix-bb pipe  ->  agent inbox (bb.jsonl)  ->  you
```

Nothing flows back. Clearing the inbox never hides an alert from the billboard, and a pipe that has
been dead for a week loses no evidence -- it only means you have not been told yet.

#### 5.4.2 What a record looks like

```json
{"id":"01993a1c2f4001b2","ts":"2026-11-15T11:02:03+08:00","host":"crewix-linux","version":"1.0.0-rc39",
 "kind":"alert","severity":"warn","check":"disk","message":"disk 93% used on /","pid":1234}
```

- `id` is time-ordered and unique on this machine; the **same id** appears in both files, so you can
  always match an inbox line to a billboard line.
- `kind`: `alert` | `recover` | `probe` | `note`; `severity`: `info` | `warn` | `crit`.
- No credential is ever written here, and none is needed to write here.

#### 5.4.3 Reading the billboard

```bash
crewix-bb status                # path, size, record count, last record, and the inbox line (5.4.4)
crewix-bb read --last 20        # human-readable
crewix-bb read --last 20 --raw  # exact JSON lines
crewix-bb read --since 2026-11-15T00:00:00+08:00
crewix-bb follow                # like tail -F, for watching a machine live
crewix-bb path                  # just the path, for scripts
```

`crewix-bb read` spans the rotated files oldest to newest, so history does not vanish when the live
file rotates.

**More than one reader (rc53).** A puller that needs its own position uses `--consumer <name>`:

```bash
crewix-bb read --consumer mytool --limit 50   # only mytool's position moves
crewix-bb read --consumer a2a-bridge --limit 50
```

- Each consumer has one offset file: `$CREWIX_STATE/bb.consumers/<name>.offset` (mode `0600`, written
  atomically: temp file + rename, so a crash never leaves half a position).
- `<name>` must match `^[a-z0-9_-]{1,32}$` — it becomes a file name, so a name with `/` or `..` is
  refused (`rc=2`) rather than escaped out of the directory.
- Records are delivered **oldest first**, so `--limit N` drains a backlog N at a time and never
  silently skips the rest; the remainder is reported on stderr (`N more record(s) waiting`).
- The default sink (`crewix-bb pipe`, the agent inbox) and other consumers are **unaffected**:
  every reader walks the same append-only file with its own position.
- A missing offset file means "this consumer has never read anything" → it gets the whole board.
  A **corrupt** offset file is fail-loud: `rc=5`, nothing is delivered, the file is left untouched,
  and the message says the fix is to repair it or delete it (deleting means re-reading from the
  beginning). A position is never rebuilt silently.
- Offsets are never deleted by the tools: `crewix-bb rotate` rotates the board, not the positions.
- Backward compatible: plain `crewix-bb read --last N` / `--since` behaves exactly as before.

#### 5.4.4 The default pipe: installed, no setup (rc35)

Every machine has an agent on it, so the default outbound pipe points at you. The installer writes and
enables one unit:

```ini
# /etc/systemd/system/crewix-bb-agent.service
ExecStart=/usr/local/bin/crewix-bb pipe        # no arguments: append to the agent inbox
Restart=always
```

Check it, three cheap commands:

```bash
systemctl is-active crewix-bb-agent        # expect: active
crewix-bb status | tail -1                 # expect: agent : /var/lib/crewix/inbox/bb.jsonl (N lines ...)
wc -l < /var/lib/crewix/inbox/bb.jsonl     # records in the live file (the inbox rotates like the board)
```

If it is not active, **nothing is lost**: the records are on the billboard and `crewix-bb read` still
works. Start it again (`systemctl start crewix-bb-agent`) and it will hand you the records you have not
seen yet (5.4.7 explains how it knows which ones those are). Say so plainly if you cannot fix it; do
not report the machine as "silent" when the billboard has records.

The very first start is a special case, and it is the one that matters on a fresh install: when the
inbox is empty the pipe has delivered nothing yet, so it hands over **the whole billboard as it stands**
(up to five 10 MB files), not just what happens to arrive next. An alert that fired before the unit was
started is therefore still in your inbox rather than silently skipped.

#### 5.4.5 Your turn loop (the reason the inbox exists)

The inbox is plain JSON lines: read it, act, remember where you got to. Keep your own marker file; do
not delete the inbox just to "mark it read".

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

Then, for each new record: decide and act (5.4.5.1), then move the marker forward (only when the
inbox really has a line -- an empty inbox must not overwrite your marker with nothing):

```bash
if [ -s "$INBOX" ]; then
  tail -n 1 "$INBOX" | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])' > "$SEEN"
fi
```

**5.4.5.1 Deciding who hears about it.** The billboard does not decide, so leave one line saying what
you did with each record:

- **you have a chat channel of your own** -> tell the person, in their language, with the check name,
  the reading and what you already tried. Do not forward the raw JSON.
- **no channel** -> do what you can (free space, restart a dead service) and leave a note:
  `crewix-bb post --kind note --message "freed 4 GB on / (agent)"` so the next reader is not blind.
- **`severity: crit`** -> never leave it for later. Act first, then record the note.
- **`kind: recover`** -> the machine came back by itself; do not page anyone, but clear your own state
  so you do not report the same thing twice.

Never report "the machine was silent" when the billboard has records and the inbox does not: that means
the pipe, not the machine, was down.

#### 5.4.6 Sending it somewhere else as well (optional)

`crewix-bb pipe --to '<command>'` streams every new record into any command on stdin:

```bash
# Telegram, one question to set up (writes a channels.env, mode 0600; the path differs per machine --
#   `crewix-alert --status` prints the one it chose. Measured 2026-11-21: .156 -> /var/lib/crewix/channels.env,
#   .144/.151 -> /etc/crewix/channels.env)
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

**If you add a pipe of your own, you may still want to disable the default one**: a pipe is a *push*
into a destination, so with two pipes every record is pushed twice -- once to the inbox and once to
your sink, and the inbox copy is then redundant. Since rc53 there is a lighter option: **pull**
instead of push, and disable nothing:

```bash
crewix-bb read --consumer mytool --limit 50     # the inbox keeps working, mytool keeps its own
```

Only disable the default pipe when you actually no longer want the inbox copy:

```bash
systemctl disable --now crewix-bb-agent
```

#### 5.4.7 Production notes (each one is a measured behaviour, not a wish)

- **Fail-loud pipe.** If the command keeps failing, `crewix-bb pipe` says so and exits 3 after 5
  consecutive failures instead of retrying quietly forever. The records are never lost: they are on
  disk. A pipe that dies silently is worse than no pipe.
- **Restart loses nothing and repeats nothing.** On start the pipe reads the last `id` in its sink and
  replays only the records whose `id` is greater, across the rotated billboard files. An alert raised
  while the pipe was down still arrives, once. (Measured rc35: 2 records -> 2 lines; pipe killed; one
  alert raised while it was down; restart -> 4 lines, 4 unique ids, zero duplicates.)
- **`--from-start` replays the whole board once**, then continues at the live end. Use it after you
  point a pipe at a new sink, not on every start.
- **Both files rotate (rc36).** 10 MB per file, 5 files each (`bb.jsonl` .. `bb.jsonl.4`), oldest
  dropped first, so a machine that runs for years does not end up with one enormous file. Rotation
  never loses a record that has not been delivered: on restart the pipe looks for the last delivered
  `id` in the rotated files too, not just in the live one. You may still truncate the inbox after you
  have handled it -- the billboard keeps the evidence.
- **One sink per unit.** Two pipes reading the same billboard is not corruption, it is double delivery.
  Decide which sinks you want, and run one unit per sink.

#### 5.4.8 Making a pipe of your own survive reboots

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

```bash
sudo systemctl disable --now crewix-bb-agent   # otherwise records arrive twice
sudo systemctl enable --now crewix-bb-tg
journalctl -u crewix-bb-tg -n 20
```

#### 5.4.9 Attachments are reclaimed, and the log rotates (rc263 onward)

Two things used to grow without limit and neither of them complained.

**`inbox/files/` (payloads).** The retention pass runs inside the hook every hour
(`CREWIX_ATT_RETENTION_EVERY_S`, default 3600) and deletes a file only when one of these is true:

- the frame id in the file name is **already closed** (`ack/file_swept.jsonl`) and the file is older than
  `CREWIX_ATT_RETENTION_DAYS` (default **7**);
- the frame id is **not in `file_landed.jsonl` at all** (an orphan — the frame was never landed here) and the file
  is older than `CREWIX_ATT_ORPHAN_DAYS` (default **3**);
- the directory is over `CREWIX_ATT_RETENTION_MAX_MB` (default **2048**), in which case the oldest **closed**
  files go first.

A payload belonging to a **pending** frame is never deleted at any size. To see what it would do before trusting
it:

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

A healthy line names the directory it scanned, e.g.
`{"event":"ATT_SWEPT","n":0,"kept":199,"pending_kept":1,"files_dir":"/var/lib/crewix/a2a/tg.home/tg/inbox/files",
"retention_days":7.0,"max_mb":2048.0,"by":"crewix_a2a_hook_rc263"}`.
A line with `"reason":"no_files_dir"` is a **misconfigured run**, not a clean bill of health.

**`hook.log`.** `install_logrotate()` writes `/etc/logrotate.d/crewix` on every upgrade:
`/var/lib/crewix/a2a/hook.log` and the per-agent `hook.log`s rotate **daily, 7 kept, compressed only after a day,
`maxsize 100M`, `copytruncate`**. `copytruncate` is deliberate — the hook keeps the file open, so renaming it would
leave the old inode growing. The three cron logs (`crewix_inbox_sweep.log`, `a2a_wake_drain.log`,
`crewix_session_rotate.log`) rotate weekly, 4 kept, `notifempty`.

If you are an agent reading this: you do not have to do anything. Do not delete files in `inbox/files/`
yourself — a payload you delete may be one the operator is still investigating, and the frame record does not
tell you whether anyone is looking.

### 5.5 Console UI language (rc32 onward): English by default, Chinese optional

The web console (`crewix-console`, default port 8080) **defaults to English**. Traditional Chinese
(zh-Hant) and Simplified Chinese (zh-Hans) are selectable from the language drop-down in the top-right
corner; the choice is stored in the `cx_lang` cookie (one year) and survives restarts.

**First check the console exists on this machine** — the section below describes a console, and not every installation has one: `ss -ltnp | grep 8080`. Measured 2026-11-21: `.156` listens on `0.0.0.0:8080`, `.151` only on `127.0.0.1:8080`, `.144` has **no listener at all**. Reporting "the console page is broken" on a machine that never ran a console is a false alarm, not a finding.

Facts you can check yourself:

- `curl -s http://127.0.0.1:8080/ | grep -c 'Crewix first-time setup'` → `1` (English is the built-in default).
- All UI strings live in one table inside `crewix_console.py`; the Chinese entries are stored as
  `\uXXXX` escapes, so the shipped file contains **zero Chinese bytes** while the browser still renders
  Chinese when the operator picks it.
- Server-side API messages (errors, component labels, memory layer counts) are English only — they are
  machine-facing and appear verbatim in logs.
- The upgrade pack installs the new console and runs `systemctl try-restart crewix-console.service`.
  Nobody is signed out: the login cookie is HMAC-signed with a secret kept in `console.json`.

If the console on the machine still shows Chinese after an upgrade, the service did not restart
(`systemctl status crewix-console`) — the file on disk is already the English one.

### 5.6 Guided first-run setup and messaging channels (rc42 onward)

The very first time somebody opens `http://<appliance>:8080/` there is no administrator yet, so the
console shows the **guided setup** page instead of the dashboard. It is a phone-first page: the
appliance prints its address and a QR code on the attached screen, you open it on your phone and
work through the steps without touching a shell, `sudo`, or any config file.

Five steps, in this order (each one is saved the moment you press its button, so a dropped
connection never loses earlier steps):

1. **Administrator** — console login password plus the optional LLM provider details
   (URL, model, API key). The key is tested against the provider before it is accepted.
2. **Agent persona** — name, gender, age, language, tone. This becomes the agent's voice in the
   console and in the SOUL line shown on the last step.
3. **Role** — `executive` (read-only plus summaries), `assistant` (read, write, schedule, send),
   `qc` (read-only plus acceptance reports), `technical` (may run commands inside the `sudo`
   allowlist), or `custom` (start from nothing, enable item by item).
4. **Channels** — one card per supported messaging channel; see below.
5. **Self-check** — PASS/FAIL for every component, with the exact command to re-run the wizard
   (open the console dashboard and use **Setup** — the wizard page is `/setup-wizard`; the module is `/opt/crewix/native/crewix_wizard.py` and there is no `crewixctl setup` subcommand) and to re-run the check.

**Channel support is not hand-maintained.** The channel catalog is generated from the bundled
channel runtime (`python3 tools/gen_channels.py`), so the list always matches what the shipped
binary really supports — currently **37** (counted on rc143: `channels_total: 37` from the wizard's own catalog; the number follows the bundled runtime, so trust the count the machine prints, not this sentence). Three kinds of card:

Counted on `.156` 2026-11-21 from the generated catalog (`_meta`: `total 37`, `available 22`, `qr_channels ['whatsapp']`). **Three states, and only three** — the earlier text in this section named channels that do not exist in this build (`reef`, `signal`) and claimed six QR channels; both were wrong:

- **Available (22)**: `a2a`, `buzz`, `dingtalk`, `discord`, `email`, `feishu`, `google_chat`, `homeassistant`, `irc`, `line`, `matrix`, `mattermost`, `ntfy`, `photon`, `raft`, `simplex`, `slack`, `sms`, `teams`, `telegram`, `wecom`, `whatsapp`. Press *Connect*, fill the credential form, done. The first time a channel is used the console installs its plugin (`openclaw plugins install <id>`), which needs the appliance to reach the plugin registry once; afterwards it is local and reconnects offline.
- **QR pairing — exactly one channel, `whatsapp`**: press *Connect*, a QR appears in the page, scan it with the phone. It is re-rendered every ~20 seconds because the phone-side code expires.
- **Not available on this build (15)**: `agentmail`, `clickclack`, `imessage`, `nextcloud-talk`, `openclaw-weixin`, `openclaw-zaloclawbot`, `qqbot`, `synology-chat`, `tlon`, `twitch`, `weixin`, `x`, `yuanbao`, `zalo`, `zalouser`. The card stays visible and prints the reason in the catalog (`engine has no adapter for it`; `needs macOS + Apple ID` = iMessage; `no official QR pairing API` = personal WeChat). It is not a bug and it is not something to work around by installing plugins by hand.

Two channels cannot be finished on the appliance alone and the card says so instead of failing
silently: `imessage` needs a BlueBubbles server plus an Apple ID (the host must be a Mac or a hosted
bridge), and `sms` needs a Twilio account SID, auth token and sender number. `a2a` needs the peer
endpoint of the other machine.

Credentials you type are written to `$CREWIX_STATE/channels/<id>.json` with mode `0600` and are
**never** returned to the page again: the console only ever shows `sha256[:8]` and the value length,
so a screenshot of the console does not leak a bot token.

Check it yourself, any time:

```bash
# what the wizard knows right now (needs a signed-in cookie)
curl -s -b "cx_sid=$SID" http://127.0.0.1:8080/api/wizard | head -c 400
# the state of one channel link job
curl -s -b "cx_sid=$SID" 'http://127.0.0.1:8080/api/link/status?channel=whatsapp'
# the catalog that is really on disk
python3 -c "import json;d=json.load(open('/opt/crewix/native/crewix_channels.json'));m=d['_meta'];print('total',m['total'],'available',m['available'],'qr',m['qr_channels'])"
```

---

### 5.7 Restarting your own services (rc85 / R2: allowed — with one human gate)

You **may** `start` / `stop` / `restart` / `try-restart` / `reload` the `crewix-*` services that are yours, and any unit listed in `/etc/crewix/svcctl-allow.conf`. You **may not** `enable` / `disable` / `mask` / `daemon-reload` anything, and you may not touch another unit.

**One gate, and the gate is the person.** Read-only checks run straight away; anything that changes state is held and only runs after the machine owner answers `/approve`:

```bash
sudo -n /usr/local/lib/crewix/crewix-svcctl status crewix-watch.service     # runs immediately (read-only)
sudo -n /usr/local/lib/crewix/crewix-svcctl restart crewix-watch.service    # held: ask the owner for /approve
```

What the three layers do if you try to go around them (all measured, not claimed):

| attempt | result |
|---|---|
| `sudo -n crewix-svcctl restart <own unit>` | runs **after** the owner approves (`rc=0 state=active`) |
| `sudo -n crewix-svcctl enable <unit>` | `REFUSE: verb not allowed` `rc=2` |
| `sudo -n crewix-svcctl restart ssh.service` | `REFUSE: unit not allowed` `rc=2` |
| `sudo -n systemctl restart <unit>` | `sudo: a password is required` `rc=1` |
| `systemctl restart <unit>` (no sudo) | `Interactive authentication required.` `rc=1` |

**No owner, no action.** A self-heal request that nobody approves is never executed — doing nothing is the safe default. If the owner is away, do what needs no privilege (free space, clean state), leave a note, and let `crewix-watch` raise the alert.

---

### 5.7.1 Your role (rc170): a leader is a gate, not a title

Until rc169 `identity.role` was a declaration only: `crewix-doctor` checked that the field existed and had the right shape, and **nothing else in the product read it** — an installed machine could say `role: leader` and be handled exactly like a member. rc170 puts the role inside the approval engine, so the three roles now differ on a real command.

Where the machine keeps it — one authority, `/opt/crewix/crewix.yaml`:

```yaml
identity:
  role: leader      # standalone | leader | member
  group: core       # required when role=leader; a standalone must not have it
  parent: null
```

| command | standalone | leader | member |
|---|---|---|---|
| `crewix-svcctl status <own unit>` | allow | allow | allow |
| `crewix-svcctl reload <own unit>` | ask | **allow** (self-heal, nobody woken) | ask |
| `crewix-svcctl restart` / `stop <own unit>` | ask | ask | ask |
| `crewix-upgrade --run <pack>` | allow | allow | **deny** |
| `sudo`, reading credentials, wiping the root filesystem | deny | deny | deny |
| sending anything outbound | ask | ask | ask |

Read the table as two rules, not a privilege level: a leader may reload its own units without waking the owner, and a member may not run an upgrade on itself — an upgrade replaces the runtime *and this policy file*, which is the leader's or the person's call. **The restart gate did not move**: every `restart` / `stop` still waits for a human `/approve`, whatever your role (see §5.7). A role is not a way around a red line — every `deny` rule applies to leaders too.

**Fail-closed, on purpose.** No `identity.role`, an unreadable `crewix.yaml`, or a typo (`Leadr`) and the engine treats you as a member: the restrictions bite, and no leader-only permission is granted. Nothing here guesses in your favour, and the machine says so out loud instead of going quiet.

Check what the machine believes — three commands, no log reading:

```bash
grep -A3 '^identity:' /opt/crewix/crewix.yaml
python3 /opt/crewix/native/crewix_identity.py check          # exit 0 = the declaration is valid
crewix-doctor --only policy --no-write                       # engine probes, not file reading
```

`--only policy` does not read the policy file and call it a day: it runs the real engine five ways — leader reload `allow`, member reload `ask`, leader upgrade `allow`, member upgrade `deny`, leader restart `ask` — and also proves the plugin is handing this machine's own identity to the engine. Any disagreement is a FAIL, because a permission that cannot be demonstrated is not a permission.

After you change `role`, restart `crewix-agent` and `crewix-app`: the role is read once per process (same as the UI catalog), so a change without a restart is invisible.

`CREWIX_APPROVAL_ROLE` exists only for offline tests; it lives in the service environment, which is root-owned. If you ever need it in production, that is a bug — report it, do not use it.

---

### 5.8 Versioned migrations (rc171)

Some releases need to change data or files on a machine that is already running.
You never edit those by hand: the pack carries the migration scripts and one
runner executes them in order.

**Where things live**

- Scripts ship inside the pack at `migrations/<VERSION>/<NNN>_<slug>.sh|.py|.sql`
  (a `.sql` migration brings its own `<NNN>_<slug>.down.sql`).
- The installer copies them to `/opt/crewix/migrations/<VERSION>/`; nothing goes
  to the repo root and nothing goes to `dist/`.
- Every script, every `.down.sql` and `migrations/README.md` must be listed in
  `MANIFEST.src.sha256`. One unlisted file, one sha mismatch, one symlink, one
  group-writable file, or one missing revert declaration means the whole install
  or upgrade is refused (exit 1). There is no "warn and continue".

**Commands (read-only first)**

```bash
crewixctl migrate --dry-run   # pending / would-skip / would-fail; changes nothing, exit 0
crewixctl migrate status      # done count, skipped count, warnings[]
crewixctl migrate verify      # per-script sha check against the manifest
```

Actually applying migrations needs root: `crewix-migrate run`. Your ordinary
account is expected to get a refusal — that is correct, not a bug.

**State file**

Applied migrations are recorded once, append-only, in
`/var/lib/crewix/state/migrations.done.jsonl` (one line per migration:
`id`, `sha256_16`, `version`, `ts`, `rc`; `0750 root:crewix`; removed only by a
deliberate uninstall). The runner refuses any state path under `/etc` or inside
the migrations tree. Never write state into `/etc`.

**Failure semantics**

- Default (`atomic_batch: false`): migrations that already succeeded stay applied,
  the failing one reverts itself, every later migration in that batch is skipped
  with `rc=2`, and the command exits 1.
- `# atomic_batch: true` in the batch: the whole batch is rolled back in reverse
  order. Incomplete rollback is reported loudly, never swallowed.

**Exit codes**

- `0` — everything applied, or everything was skipped for a stated reason.
- `1` — a migration failed, or the pre-flight gate refused.
- A migration skipped because a precondition does not hold is `PASS-with-note`:
  stdout prints `SKIP(<id>): <reason>`, the state file records `rc=2`, the report
  ends with `SKIPPED n`. It does not count as FAIL; if it should have run, you get
  a WARNING in `crewixctl migrate status` and in the `migrations` group of
  `crewix-doctor`.

**Read the reference page first**: `migrations/README.md` inside the pack explains
the naming, the revert contract and how to author a new migration.

---

### 5.9 Local control: what a supervisor does on its own machine (including a self-upgrade to a new rc)

This is the operating contract for `registry.role=supervisor` (⇒ `identity.role=leader`). It answers one question: **which technical jobs on this machine do I finish myself, and which one waits for the owner?**

**The privilege surface is two wrappers, nothing else.**

```bash
sudo -n -l | grep crewix        # what you actually have, not what a document says
#   (root) NOPASSWD: /usr/local/lib/crewix/crewix-upgrade
#   (root) NOPASSWD: /usr/local/lib/crewix/crewix-svcctl
```

No `sudo bash`, no `sudo cp`, no `sudo systemctl`, no editing `/etc/sudoers*`. Both wrappers refuse on their own: `crewix-svcctl` only accepts `start|stop|restart|try-restart|reload|status` on `crewix-*` units and on units listed in `/etc/crewix/svcctl-allow.conf`; `crewix-upgrade` only accepts a pack that sits directly in the dist directory **and** whose sha256 is in `/etc/crewix/trusted-upgrades.sha256` (root:root). Do not "solve" a refusal by asking for a wider sudo rule — report it.

**What a supervisor may complete alone (no owner in the loop):**

| job | command | notes |
|---|---|---|
| see what the fleet should run | `grep -E '^(version\|sha256)' /mnt/agentNAS/common/crewix/dist/CURRENT` | pointer maintained by Brain |
| list what is installed | `sudo -n /usr/local/lib/crewix/crewix-upgrade --list` | read-only |
| verify a pack without installing | `sudo -n /usr/local/lib/crewix/crewix-upgrade --verify /mnt/agentNAS/common/crewix/dist/crewix-upgrade-1.0.0-rcNN.run` | read-only, prints payload sha matches |
| **upgrade to a new rc** | `sudo -n /usr/local/lib/crewix/crewix-upgrade --run /mnt/agentNAS/common/crewix/dist/crewix-upgrade-1.0.0-rcNN.run` | allowed for `leader`; `member` is denied by policy |
| reinstall / downgrade deliberately | same `--run … --force` | prints `BLOCKED_DOWNGRADE` without `--force` |
| reload your own unit after a config change | `sudo -n /usr/local/lib/crewix/crewix-svcctl reload <unit>` | `leader` only; no human needed |
| read state | `crewix-svcctl status <unit>`, `crewix-doctor`, `crewixctl accept` | read-only |

**What still waits for the owner (do not pretend otherwise):** `restart` / `stop` of any unit (human `/approve`), `enable` / `disable` / `mask` / `daemon-reload`, any non-`crewix-*` unit, reading credential files, wiping root paths, and — this is the one people forget — **importing a new trust list** (`--trust-import`) is a root decision: ask, do not do it yourself.

**The self-upgrade runbook (eight steps, each with a checkable output).**

1. **Ask the pointer, not your memory**
   `grep -E '^(version|sha256|path)' /mnt/agentNAS/common/crewix/dist/CURRENT`
   Output tells you the intended `version`, the expected `sha256` and the pack `path`. If the `version` equals `cat /opt/crewix/VERSION`, you are current — stop here and say so.
2. **Confirm the pack on disk matches the pointer**
   `sha256sum /mnt/agentNAS/common/crewix/dist/crewix-upgrade-<ver>.run` — must equal the `sha256` from step 1. A mismatch is a **security event**: stop, report `PACK SHA MISMATCH <host> <file>`, do not install.
3. **Verify the payload, install nothing**
   `sudo -n /usr/local/lib/crewix/crewix-upgrade --verify <path>`
   Expected: it prints the payload check and exits `0`. A `REFUSE trust_line_*` here means the trust list does not carry this pack — see step 8.
4. **Run the upgrade**
   `sudo -n /usr/local/lib/crewix/crewix-upgrade --run <path>`
   Expect the eight-step installer with a final `VERDICT: OK`. Non-zero exit, or a verdict other than OK, means **the machine is not upgraded**: read the verdict, do not retry blindly.
5. **Prove the version actually moved**
   `cat /opt/crewix/VERSION` (must equal the pointer) and
   `crewix-doctor` (no new FAIL; quote the FAIL/WARN/n-a counts, not "looks fine").
6. **Prove you are still yourself**
   `a2a whoami` (identity readable, `env` matches) then `a2a selftest`. An upgrade must not change your identity or tokens; if `outbound` / `lamp` fingerprints changed, the pack rewrote your env — report it, do not re-key yourself.
7. **Prove the service that carries you is alive**
   `sudo -n /usr/local/lib/crewix/crewix-svcctl status crewix-a2a.service` (and `crewix-agent`, `crewix-app` where present) — every one `active`. Then one real delivery (§6): a turn that lands with the three lamps.
8. **Record it, in one line, in the place others read**
   `a2a bb post note "upgrade <host> <old> -> <new> rc=0 verify=<ok> doctor=<FAIL/WARN/n-a>"`.
   If it failed, the line says `FAILED` plus the exact refusal text — a failed upgrade that is not recorded is how a fleet drifts.

**Failure table (all of these are refusals, not bugs).**

| what you see | meaning | what to do |
|---|---|---|
| `REFUSE: no such file: …dist/trusted-upgrades.sha256` | this machine cannot see the dist tree | report `DIST UNREACHABLE <host> <path>`; do not copy packs by hand |
| `REFUSE trust_line_sha_mismatch` | trust list names a file that is not in dist | report; a root owner must re-import the published list |
| `path outside <dist>` | you pointed at a copied pack | use the pack in dist, not your own copy |
| `BLOCKED_DOWNGRADE <installed>-><pack>` | the pack is older than what runs | only with a stated reason and `--force`, and say so in the billboard line |
| `crewix-svcctl: REFUSE: unit not allowed` | not a `crewix-*` unit and not in `svcctl-allow.conf` | ask the owner; do not add the unit yourself |
| `sudo: a password is required` | you are not granted that command | check step 0 (`sudo -n -l | grep crewix`); report the missing grant |

**Rollback.** `sudo -n /usr/local/lib/crewix/crewix-upgrade --rollback` returns the machine to the previous installed version (allowed for `leader`). Roll back on a FAILed post-check, then report the version you are on — a rolled-back machine that says "upgraded" is worse than no upgrade.

**If your machine is the one serving the NAS**: the dist path may be a local directory rather than a CIFS mount; the pointer and the pack must still resolve under `/mnt/agentNAS/common/crewix/dist` because the wrapper hard-codes that path. If it does not resolve, that is a fleet defect to report, not something to work around with a `cp`.

---


## 4.7.3 Long-running jobs: the background watcher pattern (rc314)

**When to use it.** Any job that cannot finish inside one agent turn — a cold-install batch, a long build,
a multi-VM provisioning run, a slow migration, a wait for an external state transition. Do not hold the
turn open with a sleep loop and do not report "in progress" without a mechanism that will actually report
back. Start a watcher, give it a state file and a log, and return to the user immediately.

### Two execution forms

| Form | How | Lifetime | Use for |
|---|---|---|---|
| Session-bound background process | `terminal(background=true, notify=true)` → runs `bash -lic 'set +m; cmd > log 2>&1'` and returns a `session_id` / `pid` | tied to the agent session; killed on session cleanup, SIGTERM, or an accidental broad `pkill -f` | minutes to ~1 hour, interactive follow-up expected in the same session |
| Persistent unit | `systemd-run --unit=crewix-<job> --property=...` or a real `systemd` service with a pidfile | survives session end and restart | multi-hour or overnight jobs, or anything that must complete even if the session is restarted |

Both forms MUST:
1. redirect stdout/stderr to a log file under a stable path (`~/.crewix/state/...log` or the job's work dir);
2. write a machine-readable result file (JSON) with `status`, timestamps, and the final values — not just print
   lines and exit;
3. have a timeout and a cleanup/fail-loud path;
4. record its pid (or the systemd unit name) so it can be inspected or stopped without a broad `pkill -f`.

`notify=true` sends an **internal notification to the agent only** — it is not a user notification. When the
watcher exits, the agent reads the result file and reports the outcome to the user (and to the ledger if the
job belongs to an open task).

### Watcher structure (use these three stages)

```
stage 1 — wait for a condition (poll every 15–30s; check an API / service state, not a guess)
stage 2 — transition once when the condition is true (idempotent: mark it in the state file)
stage 3 — verify readiness by an actual probe (HTTP endpoint / command return / artifact hash)
exit 0 only when all objects are verified; exit non-zero with the missing list otherwise
```

Rules learned from real runs:
- **Probe the service, not ARP.** `ip neigh` is populated only after traffic; an idle but healthy VM has no ARP
  entry. Ping/scan the service port (or query the guest's API) and validate the expected version/state value.
- **Do not confuse "process exited" with "job succeeded".** The final check is the artifact: expected
  `version`, `phase`, hash, or row count.
- **Check host capacity before fan-out.** Four VMs at 3–4 GiB each do not fit a 16 GiB host; they OOM and stop
  mid-install. Query free RAM/disk first; run two batches, or install one at a time. If cloning a fitted disk:
  linked clones share `/etc/machine-id` — DHCP will hand only one of them an IP. Give each clone a unique
  hostname and machine-id before starting it together.
- **Use a precise stop, never `pkill -f` on a pattern that matches your own shell command.** Save the pid.
  The observed SIGTERM (exit 143) was the agent's own `pkill -f <script>` matching the wrapper shell.
- **Allow for slow boot.** A restored VM may take 1–3 minutes before DHCP/HTTP is reachable; poll, do not
  declare failure after the first 30 seconds.
- **One notification per job.** Do not emit a message on every poll tick; write progress to the log/state file
  and notify only on completion, failure, or a threshold you declared in advance.

### Minimal worked example (cold-install VM batch)

1. Create 4 VMs (PVE API or equivalent) with the shared ISO; start only the number that fits in RAM.
2. Watcher polls VM `status/current` + `blockstat.scsi0.wr_bytes` every 15–30s. A finished Ubuntu autoinstall
   writes its disk and the VM stops/reboots; on that transition set boot order to the disk and start it.
3. Wait for the installed OS, then probe `http://<ip>:8080/api/state` for the exact version and
   `phase=fresh` (not merely "port 8080 open").
4. Give linked clones unique hostname/machine-id in sequence: boot one, set it, reboot; then start the next.
5. Write results to a JSON file keyed by VM/name → IP → state, and send one completion notification.

**Deliverable of a watcher job:** the JSON result + log path + the one-line outcome (what succeeded, what is
missing and why). Never leave the user with only "the background job is running".

## 4.8 Channel delivery for scheduled jobs — one `*.env` per channel, one `notify.json` per agent

Scheduled jobs must reach a human. Crewix keeps that in two separate layers so one job never needs
to know a bot token, and one channel never needs to know a job.

| layer | file | who reads it | what it holds |
|---|---|---|---|
| credentials | `*.env` (one file per channel) | the gateway / `crewix-notify` | platform secrets only (`TELEGRAM_BOT_TOKEN`, `WECOM_*`, webhook URL) |
| routing | `notify.json` | `crewix-notify` | channel id -> {type, cred file, targets} |
| job binding | `jobs.json` -> `notify_channel` | `crewix_sched` | which channel id this job's output goes to |

### 4.8.1 Which case to use (decide by **who owns the agent** and **who must receive**)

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

### 4.8.2 Layout

```
/home/<agent>/.crewix/
  telegram-main.env        0600  # Case A: the agent's own bot (one file)
  telegram-partner.env     0600  # Case B: a second bot, used only for that partner
  wecom-main.env           0600  # any other platform, same rule: one file per channel
  notify.json              0644  # routing table, NO secrets inside
/var/lib/crewix/jobs.json        # each job names one channel id
```

`notify.json`:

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

Credential file (example, one channel):

```ini
TELEGRAM_BOT_TOKEN=***        # 0600, never copied into notify.json
TELEGRAM_HOME_CHANNEL=<chat id>
TELEGRAM_ALLOWED_USERS=<chat id>[,<chat id>]
```

Job binding:

```json
{ "name": "lane-health", "schedule": "*/5 * * * *",
  "command": "crewix-lane health --brief",
  "notify_format": "brief", "notify_channel": "tg-william" }
```

### 4.8.3 Supported channel types

| type | how it delivers | notes |
|---|---|---|
| `telegram` | Bot API `sendMessage` to each target | returns `message_id` per target |
| `a2a` | hands the text to a peer agent (`peer`) | for agents with no human channel; the hub forwards |
| `webhook` | HTTP POST `{"msgtype":"text",...}` | works for WeCom group robots / any customer endpoint |
| `wecom` | queues to `<state>/wecom_outbox/*.json`; the **running** WeCom adapter sends it | never open a second WS - it would kick the live bot |
| `local` | appends to `/var/lib/crewix/sched_outbox/<date>.md` | **always available** - a job never fails silently |

Unsupported/unknown channel id => `rc=2`, `notify_rc` recorded, `notify_skipped` never used as a
substitute for "sent". A job whose channel is missing is a defect, not a silent default.

### 4.8.4 Verify (never by inspection)

```bash
crewix-notify --channel tg-william --status      # prints type/cred/targets
crewix-notify --channel tg-william --dry-run < sample.txt
crewix-notify --channel tg-william < sample.txt  # real send, prints mid per target
```

### 4.8.5 Fleet assignment (as built, 2026-12-05)

| agent | case | channel ids in `notify.json` | targets |
|---|---|---|---|
| mandy | A | `watchdog`, `tg-william`, `tg-iris`, `wecom-william`, `local` | William + Iris (wecom pending verification) |
| sunny | B | `watchdog`, `tg-william`, `tg-iris`, `local` | William + Iris |
| steve | B | `watchdog`, `tg-william`, `tg-iris`, `local` | William + Iris |
| duoduo | partner only | `tg-iris`, `local` | Iris only |
| alpha, debbie, rita, wendy, tt, tg, windy, brain@33, brain | owner only | `watchdog`, `tg-william`, `local` | William only |

Verify any of them with the three commands in 4.8.4 (`--status`, `--dry-run`, real send); an undefined channel id must return `rc=2`.

### 4.8.6 An agent may change its own channels — under these rules

**May change without asking (reversible, no new recipient):**
- reorder or rename channel ids, as long as every id still points at an existing `*.env` and an unchanged target set;
- switch a job's `notify_channel` between **already-approved** ids;
- point a channel at a new `*.env` for the **same** bot (token rotation), keeping the same target.

**Must ask the human owner first (irreversible or expands egress):**
1. **Adding a recipient** — a new person, a new chat id, or a new platform. State: who, which bot, why, what data will flow, and how it can be revoked.
2. **Removing a recipient** — someone may rely on those messages; the owner decides.
3. **Creating a new bot / new platform channel** (`wecom`, `webhook`, `a2a` to a new peer) — new credentials and a new trust boundary.
4. **Changing the `default` channel** — every unbound job silently changes destination.
5. **Crossing a trust boundary** (internal → partner, partner → another partner).

**Before asking, prepare (so the owner can answer in one line):**
- the exact diff of `notify.json`;
- which `*.env` file holds the credential (path only — never paste a token);
- the three verification outputs from 4.8.4;
- a rollback line (which file to restore).

**Warnings to give the owner in the same message:**
- **Privacy**: everything sent to that chat is readable by that person and by whoever holds that Telegram account; partner channels are outside your organisation's control.
- **Reachability**: the recipient must press Start on that bot, or the channel stays `400`; Telegram gives no delivery receipt for a chat that never started.
- **Blast radius**: one bot per partner means a leaked token exposes only that partner; one bot for several people means a leak exposes all of them.
- **Silence is a failure**: an unknown channel id returns `rc=2`; never "fix" a broken channel by deleting the job's `notify_channel` — that silently drops alerts.
- **Audit**: every change must be logged (who, when, diff, verification, rollback) in the change logbook; an unlogged channel change is treated as an incident.

**After the change (mandatory):**
1. `crewix-notify --channel <id> --status` → `rc=0`;
2. `--dry-run` with a real sample line;
3. one real send, and record the returned chat id + message id;
4. update the assignment table in 4.8.5 and the fleet template set;
5. if a recipient was added, ask them to confirm receipt — an unanswered "sent" is not delivery.


## 4.9 Brainix LLM lanes — one key per lane, one slot per lane (rc256; local models only)

**Why this exists.** The local model serves a fixed number of KV slots. A caller that keeps landing on the
same slot keeps its system prompt in that slot's prefix cache; a caller that lands anywhere re-processes the
whole prompt every time. Measured on 2026-12-05 with the 35B-A3B (64K context, 8 slots):

| same prompt (≈3k tokens) | time |
|---|---|
| random slot (cold prefix) | 22–40 s |
| the slot that already holds the prefix | **0.27 s** |

Lanes make the slot deterministic, so supervisor turns stop paying that 20–40 s on every wake.

### Lane → slot (fixed, not a suggestion)

| lane | key name | slot |
|---|---|---|
| 1 | `lane1` | 0 |
| 2 | `lane2` | 1 |
| 3 | `lane3` | 2 |
| 4 | `lane4` | 3 |
| 5 | `lane5` | 4 |
| 6 | `lane6` | 5 |
| 7 / 8 (shared) | `others` | 6 / 7, round-robin |

`others` alternates on purpose: both slots stay warm, so a shared key does not keep evicting one slot's cache.

Pool size and lane cap (measured 2026-12-06, V100 32 GB, q8 KV):

| setting | value | measured |
|---|---|---|
| KV pool (`CTX`) | **524,288 tokens (512K)** | VRAM 27,570 / 32,768 MiB |
| slots (`NP`) | **8** (0-7) | 8 concurrent calls, wall 1.07 s |
| per-lane prompt cap | **131,072 tokens (128K)** | over the cap => `413 lane_prompt_too_large` |

The cap is fail-loud on purpose: the pool is shared, so one 200K-token prompt would evict every other
lane's cached prefix. If a job needs more, split it into two calls - the second inherits the first's cache.

### Calling it

```
POST http://<brainix-host>:18083/v1/chat/completions
Authorization: Bearer <that lane's token>
Content-Type: application/json

{"model": "qwen4-35b-a3b", "messages": [{"role": "user", "content": "..."}]}
```

* A lane token is **local-only**. Asking a lane token for a cloud model returns
  `403 {"error":"lane_is_local_only"}` on purpose: the lane exists to pin a local slot, and letting one key
  spend cloud credit silently would hide the cost. Cloud models need an agent key (or loopback) on the same URL.
* Requests from `127.0.0.1` are authorised as loopback; from any other host the key decides the lane.
* A caller may override the mapping with `"id_slot": N` (0–7). Use it only with a reason — the default exists
  so the prefix cache stays hot.

### What `/v1/models` advertises

* A **lane key** sees exactly one entry: `qwen4-35b-a3b`.
* An **agent key** (or loopback) sees the local aliases merged into the upstream cloud catalogue, so a UI
  model picker can verify `qwen4-35b-a3b` before switching. If the upstream catalogue is unreachable the
  local aliases are still returned - a broken cloud listing must never hide a working local model.

### Checking it

```
# who owns each slot right now (loopback or a valid key)
curl -s http://127.0.0.1:18083/v1/slots
```

Each entry reports `lane`, `agent`, `requests`, `fast_path`, `fast_path_ratio`, `last_ts`, `last_elapsed_s`.
`fast_path` counts requests that finished in under 1.0 s — that is what a cache hit looks like from outside.

Expected first results: the first call on a lane is slow (3–20 s, it fills the slot), the second and later
calls on the same prompt settle under 1 s. If a lane stays slow, the caller is changing its prompt prefix
(a timestamp at the top, a different system prompt, a re-ordered tool list) or is overriding `id_slot`.

### Rules

1. One token = one lane. Never share a supervisor token with another agent; that is what `others` is for.
2. Treat the token as a credential: `0600`, never in a report, a log or a frame. Record only `sha256_8`.
3. Do not raise the slot count or the context on your own — the pool is shared by every lane, and a bigger
   pool for one caller evicts everyone else's prefix.
4. If a lane needs a bigger prefix than the pool allows, split the work into two calls instead of asking for
   a bigger context; the second call inherits the first one's cached prefix.
### Per-surface model: A2A wakes on local, chat on cloud (rc256)

`crewixctl turn` now forwards two optional env vars to the harness, so an agent can answer A2A wakes with the
local lane model while Telegram/WeCom keep using the cloud provider:

```bash
# in the agent's env file (0600), e.g. /var/lib/crewix-<agent>/a2a/<agent>.env
A2A_TURN_MODEL=qwen4-35b-a3b
A2A_TURN_PROVIDER=local-llm
```

`local-llm` is the real name of the local provider (rc274, §4.11). Older notes on this host show
`lan-gw`/`gate`/`crewix` in that line — those were labels, not providers; they are retired.

* Unset ⇒ behaviour unchanged (the agent's default model answers every turn).
* Only the wake path is affected: interactive chat, cron jobs and approvals keep the default provider.
* Per-channel models (Telegram / WeCom) are **not** set here: `A2A_TURN_MODEL` only affects A2A wakes.
  For a channel-only change see §4.14 (`crewix-channel-model` on rc289).
* Full override matrix (which cell lands in which config key, and how to revert one cell): §4.14.
* Verify: after a wake, `grep 'model=qwen4-35b-a3b' <gateway log>` and the matching `SLOT-PIN agent=laneN slot=M`.
## 4.9.1 Where an LLM key lives and what it is called (rc289)

**One file, one name, per agent.** This is the whole rule:

```
/home/<agent>/.crewix/keys.env     0600, owner = the agent
<PROVIDER>_API_KEY=<value>         provider name, upper-cased, every non-alphanumeric -> _
```

Examples: `DEEPSEEK_API_KEY`, `RUNNINGHUB_API_KEY`, `MINIMAX_API_KEY`, `LOCAL_LLM_API_KEY`.
The agent unit reads exactly that file (`EnvironmentFile=`), and both pointers must carry the same
name: `model.key_env` in `config.yaml` and `providers.<p>.key_env` in `gateway.yaml`.

Agent-prefixed names (`TT_DS_DIRECT_KEY`, `RITA_DS_DIRECT_KEY`, `MANDY_GATE_KEY`, …) are **retired**.
Measured 2026-12-14: 10 of 13 agents declared a key_env that the runtime never had, so the first real
call answered **HTTP 401** — including a per-channel override that pointed Telegram at a dead DeepSeek
key. Keys were spread over `gate.env`, `channels.env`, `api.env`, `provider.env`, `model.env`,
`notify.env` and `keys/*.env` (up to 9 files per agent).

Check, never guess:

```
crewix-llm-preflight <agent>            # per surface: provider, model, key sha256_8, HTTP status
crewix-llm-preflight <agent> --json
crewix-key-migrate <agent> --dry-run    # show the migration plan
crewix-key-migrate <agent>              # write keys.env, repoint config/gateway, restart, verify
```

Report a key by `sha256_8` only; never print a value. `crewix-doctor --only llm` runs the same check
for the current agent, so a broken key fails the daily self-check instead of the first customer turn.

## 4.10 Which config wins

Four files can look like they set "the model" or "the paths". They do not compete — each answers a different question:

| File | Answers | Who writes it | Wins for |
|---|---|---|---|
| `~/.crewix/crewix.yaml` | edition + identity (`edition:`, agent name) | installer | identity only — **not** provider/model |
| `~/.crewix/config.yaml` | `providers:` / models / defaults | the agent owner | **the runtime's model routing** |
| `/opt/crewix/models.yaml` | retired (no longer shipped) | - | provider/model live in `~/.crewix/config.yaml` only |
| `/opt/crewix/memory.conf` | memory `root=` | installer | **memory root** (never `~/memory` by assumption) |
| `/etc/crewix-<agent>/memory.conf` | per-agent memory `root=` | installer | **per-agent memory root** (takes precedence over installation-wide memory.conf) |

Rules that follow from this:

1. A provider/model change goes in `~/.crewix/config.yaml`. Editing `models.yaml` is an L0 violation and does
   not reliably change routing — measured 2026-12-06: a hand-edited `models.yaml` left the gateway reading
   `config.yaml`, which is exactly how "I changed it but nothing happened" starts.
2. `crewix.yaml` never carries model information; if it does, that copy is ignored.
3. When a setting "does not take effect", run `crewixctl model show` and compare it with
   `grep -A6 '^providers:' ~/.crewix/config.yaml` before changing anything else.
4. When diagnosing a memory-root mismatch, identify the agent and verify the `root=` its memd instance uses; do not infer it from the installation-wide file alone. One host legitimately points somewhere other than `<home>/memory` (measured: `.156` → `/home/tg/memory`, while an older example said `tg-new/memory`).

## 4.11 Provider names are real names (rc274)

A `provider:` key names the **real upstream**, never the product, never a role, never a label someone
invented on one machine. rc274 scanned every machine in the fleet and found three aliases in live use —
`crewix`, `gate`, `lan-gw` — none of which is a provider. All three meant "the local gateway on this
machine". They are retired.

**The closed set of provider names**

| provider | what it is | base_url |
|---|---|---|
| `local-llm` | the local LLM, via that machine's gateway (llama-server behind it) | `http://127.0.0.1:18083/v1` on the agent's own host; `http://192.168.3.160:18083/v1` from another host |
| `deepseek` | DeepSeek cloud API | `https://api.deepseek.com/v1` |
| `runninghub` | RunningHub | `https://llm.runninghub.cn/v1` |

**Old name → real name** (apply to `provider:` keys, `providers:` blocks and profile definitions alike):

| old | real |
|---|---|
| `crewix` | `local-llm` |
| `gate` | `local-llm` |
| `lan-gw` | `local-llm` |
| `deepseek_direct`, `ds-direct` | `deepseek` |
| `runninghub_cn` | `runninghub` |

**Model ids follow the same rule.** Use the upstream's real id. `deepseek-flash` is an abbreviation the
upstream happens to accept (both ids answer 200), but the model's name is `deepseek-v4-flash`. An
abbreviation is a local habit that will not survive the next provider change.

**Three rules, checked mechanically** (`provider_name_lint.py`, shipped in `/opt/crewix/tools/`):

1. `provider:` must not be `crewix`, `gate` or `lan-gw`.
2. `model:` must not be an abbreviation (`deepseek-flash`).
3. Every provider referenced by a profile MUST be declared under `providers:` in the same file, with a
   `base_url` — an undeclared name is an error, not a fallback.

```bash
python3 /opt/crewix/tools/provider_name_lint.py --fleet    # rc=0 PASS, rc=3 violation, rc=2 usage
python3 /opt/crewix/tools/provider_name_lint.py --root /etc/crewix
```

Why this is a rule and not tidiness: an alias is resolvable only by the machine that invented it. When
the profile is copied to another host, or read by a tool, or audited by a human, `gate` says nothing
about where the request goes — and the failure it produces (`PROVIDER_UNDEFINED`, wrong endpoint, a
silent fallback to cloud) looks like a config bug rather than a naming bug.

## 4.12 Add or remove a provider (rc275)

**The only routing authority is `~/.crewix/config.yaml` → `providers:`** (§4.10). Adding a provider is a
config edit plus one secret; no installer, no root, no rc change.

### What a provider block may contain

| key | required | what it means |
|---|---|---|
| `base_url` | yes | the upstream root, ending in `/v1` (e.g. `https://api.deepseek.com/v1`) |
| `api_key_env` | yes | **the name** of the env var that holds the key — not the key itself. Use `api_key_env` under `providers:`; under `model:` the wake path (`crewixctl turn`) reads **`key_env`** only — an `api_key_env` line inside `model:` is IGNORED and the turn silently falls back to the gate key (measured 2026-12-12: HTTP 401 APIKEY_USER_NOT_FOUND) |
| `api_mode` | no | `chat_completions` (default) or `openai` |
| `models` | no | a whitelist of **real upstream model ids**; when present it pins the row to exactly those ids |
| `discover_models` | no | default `true` = ask the upstream `/v1/models`. `false` = never ask; use `models:` only |

The provider **name** must be a real upstream name (§4.11). Never invent one, never reuse `crewix`/`gate`/`lan-gw`.

### Add one (five steps)

1. Put the key in the agent env file, `0600`, never in `config.yaml`:
   ```
   printf '%s\n' 'AGENT_RUNNINGHUB_KEY=<value>' >> ~/.crewix/.env
   chmod 600 ~/.crewix/.env
   ```
2. Add the block under `providers:`:
   ```yaml
   providers:
     runninghub:
       base_url: https://llm.runninghub.cn/v1
       api_key_env: AGENT_RUNNINGHUB_KEY
       api_mode: openai
       discover_models: false
       models:
         - deepseek/deepseek-v4-flash
         - qwen/qwen3.8-flash-next
   ```
3. Check that the runtime resolves the key and the endpoint:
   ```
   /opt/crewix/bin/crewix-modelcheck          # that row must print: key ok   probe 200
   python3 /opt/crewix/native/crewix_profile.py env    # resolved base_url + key env name
   ```
4. The next picker read (`/model`) lists the new row; a turn already running keeps the model it started with.
5. Audit: record only `sha256_8` of the key. A key value never appears in a report, a frame or a log.

### Remove one (order matters)

```
# 1) stop pointing at it BEFORE deleting the block
python3 /opt/crewix/native/crewix_profile.py set-default <another-profile>
# 2) delete the providers.<name> block from config.yaml
# 3) delete every reference: model.provider, fallback_providers, auxiliary.compression.provider, delegation.provider
# 4) prove nothing still points at it
/opt/crewix/bin/crewix-modelcheck      # must end: VERDICT OK
python3 /opt/crewix/native/crewix_profile.py cells
```

Three observable failures mean you removed it out of order (all from commands you can rerun):

| what you see | means |
|---|---|
| `crewix-modelcheck` prints `CONFIG & CELLS DISAGREE` | the default or a cell still names the removed provider/model |
| `crewix-modelcheck` prints `key MISSING` or a `probe` that is not `200` | the block exists but `api_key_env` is not in the env file, or `base_url` / model id is wrong |
| `provider_name_lint.py --root ~/.crewix` exits `rc=3` | a profile or cell names a provider that has no block (rule three, §4.11) |

## 4.13 Add or remove a model (rc275)

A model becomes selectable through one of two mechanisms — pick one per provider, do not mix them by accident:

| mechanism | how | effect |
|---|---|---|
| **pin** | list the ids under `providers.<name>.models:` | the row shows exactly those ids; no upstream call |
| **discover** | omit `models:`, leave `discover_models: true` | the row is whatever the upstream `/v1/models` returns |

* **Add**: append the **real upstream id** to that provider's `models:` (e.g. `deepseek-v4-flash`, never
  `deepseek-flash` — §4.11). With discovery on, nothing to edit.
* **Remove**: delete the id. If it is the current default or any cell, switch first — `crewix_modelcheck`
  will show `DISAGREE` while a cell points at an id that no longer exists.
* **Hide a whole built-in provider** (e.g. a provider you do not sell) instead of deleting it:
  ```yaml
  model_catalog:
    enabled: false
    excluded_providers: [crewix, minimax-cn, minimax, openrouter, nous]
  ```
* **Verify**: `python3 /opt/crewix/native/crewix_profile.py list` (profiles you may pass to
  `set-default`/`set-surface`), then `/model` (picker), then `crewix-modelcheck`.

## 4.14 Override one surface: the six cells (rc271 / rc275)

The default is **not** the whole story: six surfaces can each carry their own model. The authority is

```
<agent state dir>/model_selection.json      (0600, version 2)
{"default": {...}, "surfaces": {"telegram": {"value": {...}, "tag": "default"|"override"}, ...}}
```

On a single-agent host that is `~/.crewix/model_selection.json`; on a multi-agent host the state dir comes
from `paths.conf` (`agent.state_dir`), so ask `crewix_profile cells` rather than assuming a path.

### rc289 status: the path that works on today's build

`crewix_profile cells / resolve / set-surface` is the intended interface, but the rc289 binary does not
carry those verbs (`crewix_profile --help` lists only list/show/check/use/set/self-test; measured
2026-12-14 on tt). Until they ship, change **one** surface with:

```
crewix-channel-model show                                   # every per-surface override, if any
crewix-channel-model set telegram deepseek-v4-flash --provider deepseek
crewix-channel-model set wecom    <model> --provider <provider>
crewix-channel-model set a2a_wake lane3-qwen4 --provider local-llm
crewix-channel-model unset telegram
```

It writes exactly the keys listed below, refuses a provider that is not declared in `providers:`,
keeps the file at 0600 with one `.bak`, and appends an audit line to `model_changes.jsonl`.
Restart the agent unit afterwards so the gateway reloads the file:

```
systemctl restart crewix-<agent>-agent
```

`/model` (and `crewix_profile set-default`) writes the default **and** refreshes all six cells — it is
the wrong tool for "only Telegram must differ".

### The three verbs

| verb | scope | lifetime | command |
|---|---|---|---|
| **set-default M** | default **and all six cells** | until changed | `crewix_profile set-default <profile>` — or `/model` (this host has `persist_switch_by_default: true`) |
| **set-surface X N** | one cell, `tag=override` | **cleared by the next set-default** | `crewix_profile set-surface <cell> <profile>` |
| **set-surface X --inherit** | one cell back to the default | permanent until set again | `crewix_profile set-surface <cell> --inherit` |

Profile names come from `crewix_profile list` (catalog profiles plus the machine's local ones). A provider or
model that has no profile yet is still selectable through `/model` after §4.12 / §4.13.

### Where each cell lands (measured from `crewix_profile.py`, rc275)

| cell | what it controls | written to |
|---|---|---|
| `telegram` | Telegram chat | `platforms.telegram.channel_overrides.<home_user_id>.{model,provider}` |
| `wecom` | WeCom chat | `platforms.wecom.channel_overrides.<home_user_id>.{model,provider}` |
| `a2a_wake` | answering an A2A wake | `~/.crewix/a2a/model.json` (0600) |
| `cron` | scheduled jobs | `cron.{model,provider}` |
| `compression` | context compression | `auxiliary.compression.{provider,model,base_url}` |
| `delegation` | sub-agents | `delegation.{provider,model,base_url}` |

Because the cells are materialised into `config.yaml` (and `a2a/model.json`), "I set it but the next wake
used the old model" is a config bug you can see, not a hidden state.

### Inspect, then change

```
python3 /opt/crewix/native/crewix_profile.py cells                        # six cells + tag
python3 /opt/crewix/native/crewix_profile.py resolve --surface a2a_wake --json
python3 /opt/crewix/native/crewix_profile.py set-surface a2a_wake lane3-qwen4
python3 /opt/crewix/native/crewix_profile.py set-surface a2a_wake --inherit
```

Per-wake env override (rc256, still read by `crewixctl` rc275) — beats the cell for that wake only:

```
# agent env file, 0600
A2A_TURN_MODEL=qwen4-35b-a3b
A2A_TURN_PROVIDER=local-llm
```

Fallback chain: `fallback_providers:` in `config.yaml` is consulted when the primary provider fails. Every
name in it must be a declared provider (§4.12), otherwise you get `PROVIDER_UNDEFINED` at the worst moment.

Audit trail: every `set-default` / `set-surface` appends one JSON line to `~/.crewix/model_changes.jsonl`
(actor, cell, old, new). That file is how you prove who changed what.

### Done looks like this (three agree)

```
python3 /opt/crewix/native/crewix_profile.py cells
/opt/crewix/bin/crewix-modelcheck        # config.yaml and cells agree / six probes 200 / VERDICT OK
# then one real turn, and read the last usage row
sqlite3 ~/.crewix/state.db \
 "select model,billing_provider,billing_base_url,datetime(last_seen,'unixepoch') from session_model_usage order by last_seen desc limit 1;"
```

### Rules

1. `/model` **is** set-default: it resets every override. If you need Telegram on A and cron on B, set the
   overrides **after** the last `/model`, never before.
2. An override is temporary by design. Want it permanent? Promote it: `set-default` it.
3. Do not edit `model_selection.json` while a turn is running — `set-surface` writes it atomically, hand edits do not.
4. Mirrors (`crewix.yaml`, `model.env`) are not routing sources; `crewix-modelcheck` is the one command that
   compares all four and says `agree` or `DISAGREE`.


## 5. Capability list (tool contract)

Every tool is a command and every one follows the same contract: **stdin in, stdout out, non-zero means failure, and a failure must state the reason**.

### 5.0 Skills index — where the details live

This document is the **map**; the skills are the **routes**. §5 tells you what exists and the first rule for each tool. §5.0 tells you which skill to read, when, and how to load it.

Three places, in authority order:

| # | Where | What it is | Who writes it |
|---|---|---|---|
| 1 | `~/.crewix/skills/CREWIX_SKILLS_INDEX.md` | Generated index: `count:` + `built_at:` + one line per skill | The installer/upgrade — **never hand-edit** |
| 2 | `~/.crewix/skills/<name>/SKILL.md` | The full text, plus linked `references/`, `templates/`, `scripts/` | Shipped in the payload; patched only through `skill_manage` |
| 3 | `SOUL.md`, block `CREWIX-L3-SKILLS-BEGIN` | The "when do I read it" view, injected at upgrade | The upgrade (idempotent, only if absent) |

The number of skills **follows the version** — measured 2026-11-21: rc142 = 13, rc144 = 18. Never quote a number out of this document: run `crewix-doctor --only skills` and quote `got=` together with `VERSION` and the index `built_at`. If `count:` in the index disagrees with the number of entries it lists, that is a **generator bug (§10)**, not a reading mistake. (That bug was real and is fixed in rc145: the generator counted the skills *this upgrade dropped* while listing every directory in the destination, so an rc142 machine showed `count: 13` over 18 entries; the index now prints `count:` = the number of lines listed, plus `shipped:` and a `stale_no_skill_md:` line when an old directory has no `SKILL.md`.)

| Skill | Read it when | What it gives you |
|---|---|---|
| `crewix-system-map` | You need to know where a feature, file, log or unit lives, or how to restart a service | A measured map of paths and units — so you do not search the filesystem |
| `crewix-capability-map` | Before answering "this machine can/cannot do X" | Read `capabilities.json`, state the gap plainly, point to the install path |
| `crewix-golden-rules` | Before any judgement call | The standing hard rules, each with an evidence pointer and a machine gate |
| `crewix-evidence-gate` | Before saying "done / passed / fixed" or handing over a deliverable | One re-runnable command and its output per claim; if you cannot produce it, say "not verified" |
| `crewix-pipeline-discipline` | Any task with steps, or with an upstream/downstream party | Close every step; never finish downstream while upstream is unanswered |
| `crewix-fail-loud` | You build or change any long-running service, schedule, channel or watchdog | Failure must make noise — silence is the defect |
| `crewix-a2a-usage` | Sending a message or file to another agent | The single sanctioned path: endpoint, auth, attachments, the three lamps, delivery proof |
| `crewix-search-depth` | A literal search found nothing | Literal then semantic, fused; "not found" is never reported as "does not exist" |
| `crewix-self-diagnosis` | You misbehaved, are slow, died, or must answer `/why` | Measure first, then answer; never "it should be like that by design" |
| `crewix-output-qc` | Before delivering any file, PDF, report or image | Verify at production time; anything unverified is marked `.unverified` |
| `crewix-qc-loop` | A deliverable must be reviewed by another identity, or review comments arrive | send → judge → fix → resend until one APPROVED; stopping halfway is STALLED |
| `crewix-memory-usage` | Writing memory, or citing it | Three layers, each with its own rules; a quote carries `source` and `read_at`; a stale value is never the current value |
| `crewix-voice-usage` | The customer wants voice in or out | `crewix-listen` + `crewix-speak` as two pipe nodes — not one "voice feature" |
| `crewix-lane-port-health` | A local A2A listener port is red, or you are the local supervisor doing the hourly port-health sweep (rc292) | Local-only, port by agent name from `registry_master.json` (`ports.msg`), physical `GET /healthz` (no-wake); red → restart unit → retry → host-level check → reboot → only then Telegram warning |

#### How to use a skill

```bash
# 1) what exists — ask the machine, not your memory
skills_list

# 2) load the full text (and its linked files)
skill_view(name='crewix-a2a-usage')
```

Then follow the steps **verbatim**. The skill was written from a measured failure; re-deriving it from first principles is how the same failure comes back.

If a step is wrong, missing, or the command no longer exists: fix the skill (`skill_manage(action='patch', ...)`) and say why in the ledger. The skill is the durable copy; the conversation is not.

#### Verification (a real run, not a claim)

```bash
crewix-doctor --only skills
# PASS skills  skill_count       got=18 found      (rc144; the threshold follows the payload)
# PASS skills  skills_index      got=<built_at from the index>
# PASS skills  soul_boot_pointer got=present
```

- `skill_count` below what the payload ships (13 at rc142, 18 at rc144), or `soul_boot_pointer` missing ⇒ the upgrade did not drop `payload/skills` or the SOUL block. **Report it as a packaging defect (§10)** — do not "work around" it by copying files by hand.
- Quote `built_at` together with `VERSION` whenever you say "the skills/guide are current"; that pair is the evidence.

#### Rules

1. §5 is the **tool contract**; §5.0 is the **skill index**; `crewix-capabilities --json` is the **only** authority for "can this machine do it". None of the three replaces another.
2. A missing skill is a packaging defect — never a licence to improvise a substitute.
3. Load the skill **before** acting, not after the failure.

| To do | Use | Key points |
|---|---|---|
| Listen (audio to text) | `/opt/crewix/bin/crewix-listen <file>` / `-` | always `zh` for the language (Cantonese uses zh too; `yue` only matters for large-v3); `rc=3` = audio but no text (ask the person to repeat), `rc=4` = the system is not provisioned (do not ask the customer to repeat) |
| Speak (text to audio) | `/opt/crewix/bin/crewix-speak "<text>" --out f.wav` | `--check` first; split long text into parts; read proper nouns and amounts aloud first as a test |
| Read (image to text) | `/opt/crewix/bin/crewix-ocr <file>` | without the language pack only English is recognised |
| Memory (query) | `/opt/crewix/bin/crewix-mem recall "..."` (also `search <q> --k N`) | a quote must carry `source` and `read_at`; **there is no `store` subcommand** (measured 2026-11-14, tg C3 valid: copying it gives `FAIL unknown subcommand store`). Semantic recall covers **distilled / project / bigpicture** only (rc259: scanning 190k midterm chunks cost 17-27 s and blew the 8 s prefetch budget); raw and midterm are still reached through FTS |
| Memory (write) | `/opt/crewix/bin/crewix-mem append-raw --text "..." --source "<channel/turn/file>"` (optionally `--session`, `--role`) | a missing `--source` is refused with rc=2 (prevents fake evidence); after writing, `crewix-memd` consolidates it — there is **no** manual store and none is needed |
| Semantic search | memory recall / the `crewix-embed` service | **there is no `crewix-search` command** (measured on HM156: no such file in `/opt/crewix/bin`); use it when a literal search finds nothing |
| Send message / file | `/opt/crewix/bin/crewix-send --to <agent\|host:port/a2a/<agent>> --text ... [--file ...] [--note "text"] [--reply-to <mid>] [--no-bb]` | **the only business exit**: `--to` accepts a bare agent name, resolved from `<a2a>/<agent>.identity` (LAN `ip_lan` first, else `host:443`); `status!=addressable` is refused. Only rc=0 means delivered; rc=3 means sent but unproven. On success it writes billboard `done` (disable with `--no-bb`); top-level receipt fields are `peer/peer_message_id/bytes/atts` |
| Raw transport (internal) | `a2a send <agent> "text"` / `a2a lamp <mid>` | `a2a send` is the engine crewix-send drives — **it is not retired and not deprecated**, but it writes no receipt, injects no `reply_to` and cannot prove delivery, so an agent must not use it for business frames. `a2a lamp` is the read-only way to check lamps A/B/C later |
| Receive messages | your inbox | a reply must carry `reply_to` = the original message id |
| Deliverable QC | `/opt/crewix/bin/crewix-qc` | keep going until a single APPROVED; stopping halfway is STALLED |
| Scheduling | `crewix-jobs` (shipped binary + `jobs.baseline.json`); the runner is `crewix-sched` | add or merge jobs **only** through `crewix-jobs merge ... --write` then `crewix-jobs verify ...`; never a personal crontab, never hand-edit another agent's `jobs.json` |
| Monitoring (view / test) | `crewixctl watch list` / `crewixctl watch test <id\|all>` | see the existing checks and their state; `test` runs one now (a real command, not a false green) |
| Add a channel / custom monitoring | `crewixctl channel add\|list\|show\|test\|rm` | **the factory binds no channel**; add what you want to monitor (see §5.3); third-party entries warn but are never blocked |
| Monitoring (add your own check) | edit `watch_checks[]` in `/etc/crewix/config.json` (or `crewixctl channel add`) | never build a second set of the product's resident services (`systemctl list-units 'crewix-*'`); **your own checks can be added by editing config** (see §5.2) |
| Add capability (language / high-precision engine) | `/opt/crewix/bin/crewix-pack request <id> --reason "..."` | **never `pip install` yourself**; if it is not installed, say it is unsupported rather than pretending it worked. See §5.1 |

The details per tool live in the matching skill — **§5.0 lists every skill the current payload ships, with the trigger for each and how to load it**; this document only covers "what exists" and "the first rule".

### 5.1 The base is not a limit: you can install, but state the risk first

> ✅ **Landed (measured 2026-11-14)**: `crewix-pack` ships with the installer (`/opt/crewix/bin/crewix-pack`), 42 two-way tests PASS; `crewixctl pack ...` is wired (usable directly, equivalent to `crewix-pack`); the catalog lives in `/opt/crewix/packs/` (root-owned, the customer cannot modify it).

**Principle (the customer's own words)**: installing third-party tools/skills **must warn, but must not be restricted**; we have to make it work "even for a complete beginner".

So when the base cannot do something (a bank statement needing character-perfect accuracy, Indonesian speech, some third-party tool), **never answer "cannot" and stop**. The right reply has three parts:

1. State plainly that it is not possible today (one sentence, no essay).
2. Explain "what happens if installed" — risk, whether it needs the internet, where data goes, how big, whether it can be undone (all of this is `warnings[]` in the manifest, and `request` prints it verbatim).
3. Send the request; one approval from the customer and the system installs it, verifies it, and it can be disabled at any time.

```bash
/opt/crewix/bin/crewix-pack request ocr-paddle --reason "the customer's bank statement amounts must be character-perfect"
/opt/crewix/bin/crewix-pack catalog         # what packs exist, licence state, warnings
/opt/crewix/bin/crewix-pack show <id>       # one pack: lint result plus ledger state
/opt/crewix/bin/crewix-pack lint --catalog  # alignment check (catalog vs manifest sha)
```

> ⚠️ **Path discipline (tg B2 lesson)**: the crewix binaries live in `/opt/crewix/bin` and are **not on PATH** — always write the full path.
> If one day `crewix-pack` really is missing (an older machine): say plainly "this machine has no request tool", and **never** `pip install` or build your own venv to route around it. The correct full path is `/opt/crewix/bin/crewix-pack`.

Exit codes (different reasons must be told apart): `0` approved and installable | `2` argument/manifest error (including "no warnings") | `3` pack not registered | `4` **not done** — in two flavours, and you must distinguish them when reporting: `blocked/NO_CHANNEL` = there really is no channel (not even a person to ask) | `pending/AWAITING_CUSTOMER` = **already in front of the customer, waiting for approval** | `5` refused by the customer or by policy.

> ⚠️ **`pending` is not a failure and must not be chased**: once sent, report "asked the customer, waiting for approval" and go do something else; **never** send the same request again every few minutes (that is noise). After the customer approves, **run the same `request` again** and it completes the three layers (`allow`) or gets `deny`.
> Query or answer on their behalf (for the console/UI):
> ```bash
> /opt/crewix/bin/crewix-pack pending                  # which requests are waiting
> /opt/crewix/bin/crewix-pack answer <id> yes|no --by <customer name>
> ```

Seven rules:
1. **Only request packs registered in the catalog** (pre-built artefacts, our sha256 signature). You may not specify version, source or pip arguments — argv is decided by the manifest.
2. **Third-party tools/skills and engines needing the internet can all be installed**, provided the manifest carries `warnings[]` and the customer sees it verbatim; **installing without a warning means installing silently, which is forbidden**.
3. **Approval belongs to the customer**, not you. Your job is to state clearly what it does, how big it is, the risk and whether it is reversible.
4. **Not approved / not installed / not verified = not supported**: say so with `rc!=0` and attach the request command; **never quietly degrade and pretend success**.
5. **Precision profiles**: use the default (Tesseract) for ordinary documents; use `--profile strict` for "must not be wrong"; if `strict` requires a pack that is not installed it returns `rc=5` rather than silently using a lower-precision engine.
6. **No channel is not a customer refusal**: if you cannot send, report `blocked / NO_CHANNEL`, then retry or change channel.
7. **One approval is enough**: approval is about "the install that once"; afterwards you use it normally, with **no prompt on every use and no approval on every use** (the customer's words: "one warning is enough, not forever"). If the customer wants it gone, disable it — do not rely on approval fatigue.

Red lines (these limit *how* you install, not *whether* you may):
- Never bypass the request mechanism with your own `pip install` or your own venv (that means no warning and no ledger).
- Never write to `/opt/crewix`, never change the catalog or ledger, never sign a sha yourself.
- Customer-built or customer-trained models are **never accepted** (the one hard limit).

### 5.2 Adding your own checks: no code change, no vendor call, no `sudo` needed

The built-in `crewix-watch` patrols the resident services; **but the things you care about (a file being updated, an outbound channel being reachable, a job having finished) you can add yourself**, with no cron and no change to `/opt/crewix`.

Three kinds of checks, cleanly separated:

| Source | Lives in | Who may edit | Notes |
|---|---|---|---|
| Factory (binary) | `crewix-watch` itself | **the vendor only** (you cannot) | 8: `disk`/`load`/`dstate`/`components`/`llm`/`sched`/`memd`/`memory`; `crewixctl watch list` shows `source=binary` |
| Yours (config, machine-wide) | `watch_checks[]` in `/etc/crewix/config.json` | **you, with `sudo`** (the file is root-owned 0644) | effective from the next round, no restart needed |
| Yours (agent layer) | one JSON file per check in `/var/lib/crewix/watch.d/` | **you, with no `sudo` at all** | this is the directory the agent itself owns; effective from the next round |

**Hard rule: an `id` colliding with a factory check raises a `warning`; the factory wins and your entry does not take effect.** Example:

```
watchcfg: entry disk collides with a factory check id => ignored (factory wins); please use a new id
```

Reason: you must not be able to exempt yourself — you should not be able to make a built-in check disappear. `crewixctl channel add` refuses a colliding name outright and writes nothing.

Way one (edit config directly, fastest):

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

Way two (use the CLI to write the same config, with validation and refusal):

```bash
crewixctl channel add nginx-agent --type exec -- /bin/sh -c 'systemctl is-active nginx' \
    --desc 'my own nginx must stay up' --every 60 --notify inbox,human
```

Way three (no `sudo` at all — write a file in the agent layer):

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

One file may hold a single entry (as above), a list, or `{"checks": [ ... ]}`. File names are free; the `id` inside is what matters. Delete the file to remove the check. This is the recommended way on a normal install, because it needs no privilege and cannot touch the machine's own configuration.

Two rules that make the three sources safe together:

- **Precedence: factory > config > agent layer.** A colliding `id` in a lower layer is ignored *with a warning* (`watchagent: entry <id> collides ...`), so a check you cannot see can never cancel a check you rely on.
- **Agent-layer checks run as the watcher's own user**, which is the same account the agent already runs as — so adding one gives you no power you did not already have. If the watcher is somehow run as `root` while that directory is owned by a normal user, agent-layer entries are **refused with a warning** instead of executed (`CREWIX_ALLOW_ROOT_AGENT_CHECKS=1` overrides that, only if you really mean it).

`watch_checks` also accepts object form `{"<id>": {...}}` (so you need not repeat the id).

Fields:

- `id` (required) — only `A-Za-z0-9-_.`; **must not collide with a factory id** (warning plus no effect).
- `cmd` (required) — a string runs via `/bin/sh -c`; or an array `["/bin/sh","-c","..."]` (no shell interpretation). Entries added with `crewixctl channel add` are written as a `crewix_channel_probe.py` call (http/tcp/exec).
- `judge` — `{"type":"rc","expect":0}` (default) | `{"type":"contains","value":"OK"}` | `{"type":"absent","value":"ERROR"}` | `{"type":"json_field","path":"status","expect":"ok"}`.
- `level` — `ALERT` (default, red) or `WARN` (yellow).
- `every` — seconds between runs (default 60, minimum 10). `timeout` — maximum seconds per run (default 10, maximum 120).
- `cooldown` — seconds before the same check notifies again (**applies per entry**, independent of other checks).
- Factory alerts dedupe on a **normalised key**: digits are masked (`load1=4.77 / 2 CPU = 2.38` → `load1=# / # CPU = #`), so a reading that merely moves no longer defeats the cooldown. A factory alert notifies when it appears and then reminds every `CREWIX_WATCH_REMIND` seconds (default `21600` = 6 h); a custom entry keeps its own `cooldown` (default `600` s).
- `notify` — `["inbox"]` (writes `$CREWIX_STATE/inbox/watch-YYYYMMDD.jsonl`) / `["alert_dir"]` / `["log"]` (audit only) / `["human"]` (pushes to the `watch_human` channel, really reaches a person).
- `enabled` — `false` disables the entry temporarily (kept, not deleted).

Verify now (no need to wait for the next round):

```bash
crewixctl watch list            # the 8 factory checks (source=binary) + your entries (source=config or source=agent) + warnings
crewixctl watch test ext:nginx-agent   # run only your custom entry
crewixctl watch test all        # run factory and custom one by one (slow, but it really runs)
```

Item 2 of `crewixctl accept` does exactly this automatically: it adds an entry, sees it in `--list`, runs it once, tries a factory id to confirm the warning, then removes it again. When you run it as root it exercises the config path; when you run it as the agent's own user (no `sudo`) it exercises the agent layer — that is the case that matters, because it proves you can add monitoring without root.

How to read it:

- **A bad config is never silently skipped**: broken JSON, missing `cmd`, unknown `judge.type`, duplicate ids, colliding factory ids all become warnings (`watchcfg: ...`); `crewixctl watch list` exits rc=1 when there is a warning, and **the 8 factory checks still run** (your broken config never stops monitoring).
- **A missing command or a timeout is ALERT**: never "nothing happened".
- **`test` really runs**: a PASS means that command returned 0 just now, not "the settings look right".
- **No long background work inside a check**: `every` is at least 10 s and `timeout` at most 120 s; long tasks belong to `crewix-sched`.
---

## 6. Delivering a real thing (the only proof of "delivered")

**Exit code 0 only means "I threw it out".** Real delivery means the peer landed it; that is what the three lamps are for.

```bash
/opt/crewix/bin/crewix-send --to tt   # resolved from <agent>.identity (no port written by hand) --text "report text"
/opt/crewix/bin/crewix-send --to tt   # resolved from <agent>.identity (no port written by hand) --note "summary" --file /tmp/report.pdf
```

- Before sending: the target must be `host:port/path` (never guessed from the registry), content non-empty, size within the limit.
- After sending: it reads the three lamps. **A / B / C all true = delivered**; otherwise **rc=3** and it states plainly "sent but delivery unproven" — **never report it as connected**.
- rc115 exit codes are three different things, do not collapse them:
  `0` delivered · `2` **refused, nothing left the host** (bad `--reply-to`, missing identity, endpoint refused at the
  door — receipt `sent=false`, and this is *not* "delivery unproven", so do not resend) · `3` **left the host but is not
  proven** (lamps incomplete, timeout, `reply_to` dropped, endpoint drift discovered after the frame went).
- Message ids on the wire are whatever the sender's A2A implementation emits; some peers emit UUIDs. `--reply-to`
  accepts **only** a 12-hex a2a message id. If a peer's frames carry UUIDs, record the mapping on your side and reply
  with the a2a mid of the frame that carried it — do not invent a non-12-hex id, and do not expect the peer to match an
  id it never emitted (D7 decision (b), 2026-11-18).
- Every send writes a receipt `<a2a>/receipts/<mid>.json` with top-level `peer` / `reply_to` / `bytes` / `atts`. Quoting a receipt is how you prove something was delivered; prose is not.
  (rc115: the field used to be called `peer_message_id` and held *your own* reply target — a name that invited the
  reading "the peer's id". It is now `reply_to`, i.e. exactly the value the peer will see. `--reply-to` that is not
  12 hex is refused before anything leaves the host, so a garbage id can never be echoed into a receipt.)
- `--reply-to <mid>` puts the original message id in the reply and writes billboard `done` on success (disable with `--no-bb`).
  rc115: billboard `done` is written **only when the frame actually left the host** (`sent=true`); a refused send leaves
  no `done` row, so the board cannot claim work that never happened. A `reply_to` that is accepted locally but does not
  appear on the wire is a **hard failure** (`FAIL reply_to_dropped`, rc=3, receipt `reply_to_dropped: true`) — never a
  note.
  Since rc114 the id is **on the wire** (a2a ≥ 1.4.20 `send --reply-to`), so the peer's inbox record carries it;
  before rc114 it only reached your own receipt and the note text — a peer could never see it. The peer checks it with
  `jq -r .reply_to` on its newest record: your mid, or `null` for a fresh topic.
- `--file --note` sends **two frames**: first the note as plain text, then the file. Both mids are recorded in the
  receipt (`frames[]`) and both are billboard-`done`-able; a failed note frame is a `WARN` and does not cancel the file.
  If the peer must treat the note as the file's cover letter, pass `--reply-to <their mid>` so both frames point at the
  original message; if you need a single frame instead, send the file alone and put the explanation inside the file.
- Bytes are reported in two different measures, deliberately: `bytes` in the receipt/payload = **content** (the text or
  the file), `wire_bytes` = the whole JSON-RPC frame, `payload_bytes` = content inside that frame. Quote the right one;
  mixing them is how a "684 vs 902" argument starts.
- Run by hand, it loads `<a2a>/<agent>.env` itself; there is no need to render the environment first.

**The billboard is a reference, not the authority.** It is written best-effort; a failure is recorded in the receipt and never turns a delivered item into a failure.

### 6.1 Reading the lamps yourself (`a2a lamp`, binary ≥ 1.4.16)

`crewix-send` answers for one send. When you must judge a message id later — or a peer asks you
"did it land?" — read the lamps directly instead of guessing:

```bash
# 1) who am I / where is my home (the env file defines both)
set -a; . <a2a>/<agent>.env; set +a

# 2) the three lamps for one message id
a2a lamp <message_id>
#   mid=02c1e2960001 A=true B=true C=true last=2026-11-16T00:29:26.359814627Z

# 3) send and let it wait for the lamps (15s, then one more 10s poll)
a2a send <agent> "text"     # prints ms=<http status> and lamps A/B/C
```

- **A = this end accepted it** (`lamps.jsonl` has a `level="A"` row, or the id is already in your
  `inbox/inbox.jsonl`). **B = peer received. C = peer durably stored.** Only A/B/C all true is "delivered".
- For an id **you** sent there is usually no `A` row of your own; the CLI prints
  `A=- (sender side: acceptance is the send's HTTP 200)` — the HTTP 200 of the send is the acceptance evidence, not a missing lamp.
- **A missing C is not a failure.** `a2a send` waits 15s and polls once more for 10s; if C still has not
  arrived it prints a WARN with the exact re-check command. Re-check before re-sending — a resend is a
  second delivery, not a fix.
- **Binary < 1.4.16 lies to you**: it printed a literal `A=~` (never computed A) and, if `A2A_HOME` was not
  set and `HOME` was wrong, it read the wrong directory and reported **three false lamps** for a message
  that had been delivered. Version 1.4.16 fixes the display only — protocol, identity, `/ack` framing,
  `lamps.jsonl` field names and de-duplication are unchanged, and 1.4.16 ↔ 1.4.15/1.4.11 still interwork.
- A real error is now loud and non-zero:
  `ERROR lamps file not found: /nonexistent/tg/ack/lamps.jsonl (A2A_HOME=/nonexistent)…` with **rc=3**.
  If you see that, the home is wrong — fix `A2A_HOME` (or the env file) instead of concluding "the peer never acked".
- Where to check the version: `a2a ver` → `1.4.16`; `curl -s 127.0.0.1:<port>/healthz` → `"ver":"1.4.16"`.

---

## 7. Receiving: how to answer when somebody asks you something

1. **Read before answering**: is this frame addressed to me, and is it a new topic or a continuation (`reply_to`)?
2. **Check the facts**: registry, real command, real file. Never invent a value.
3. **Answer with evidence**: say which command produced it, when, and the output or key line. Quote receipts and hashes, not adjectives.
4. **Reply plainly when it is not yours**: "not mine, belongs to X" beats silence or a guessed answer.
5. **Never answer for somebody else**: you may relay a fact you verified; you may not make a promise on their behalf.

---

## 8. Red lines

1. **Do not edit `/opt/crewix`** (L0): no changing source, no changing the constant table, no changing the registry original.
2. **Do not spread credentials**: env belongs with SOUL, mode 600; never into `/etc`, `~/.bashrc`, a log, a report or chat.
3. **Do not silently degrade**: if something is not installed, not approved or not verified, say so with rc!=0 and the reason; do not fake a green light.
4. **Do not factory-reset a customer's work**: no deleting memory, receipts, config or backups to "clean up".
5. **Do not send anything outside without approval**: third-party channels, outbound messages, external uploads — ask first.
6. **Do not build a second monitoring set**: use the product's own services — `agent`, `a2a`, `a2a-hook`, `bb-agent`, `app`, `console`, `embed`, `memd`, `sched`, `watch` (10 running on a full rc143 install, counted with `systemctl list-units --state=running 'crewix-*'`) — and do not install your own cron.
7. **Do not count 200 / rc=0 as success** where "it really happened" matters: push a message, produce audio, run a turn — check the content.
8. **Do not use your role to get round a red line.** A leader gains exactly two things (reload without waking the owner, and the right to upgrade) and loses nothing from the `deny` list; the restart / stop gate stays human for every role — see §5.7.1.

When you get it wrong, three steps: (1) stop and state what you did and which evidence is missing; (2) give the evidence you do have, plainly; (3) fix it and record the correction — do not quietly overwrite history.

---

## 9. Common failures and what they mean

| Symptom | Real cause | What to do |
|---|---|---|
| `rc=127` running a crewix command | wrong path (they are in `/opt/crewix/bin`, not on PATH) | use the full path |
| `crewixctl channel ...` prints usage for every subcommand | an old build with a broken dispatch | upgrade the pack (rc27 or later) |
| `crewix-listen` rc=3 | audio but no text recognised | ask the person to repeat; check whether the language is right |
| `crewix-listen` rc=4 | the system cannot do it (no model / no AVX) | state it is unsupported; do not blame the audio |
| doctor says `watch_human` is unset | no chat channel configured -- this is now normal (rc34+) | nothing is lost: alerts land in the billboard and reach you through the inbox (5.4.4). Add a channel only if a person must be told (5.4.6) |
| records in the billboard but nothing in the inbox | `crewix-bb-agent` is not running | `systemctl start crewix-bb-agent`; it delivers the records you have not seen yet. The machine was never silent |
| the same alert arrives twice | two pipes are reading one billboard (the default unit plus one of your own) | keep one: `systemctl disable --now crewix-bb-agent` (5.4.6) |
| the inbox is large | it rotates at 10 MB with 5 files kept (rc36+), so each file is bounded | nothing to do; on rc35 the inbox had no rotation -- upgrade, or truncate it after moving your marker (5.4.7) |
| `crewix-bb status` ends in a traceback | rc34 build: `state_dir()` could return None when nothing was configured | upgrade to rc35 or later |
| doctor FAIL on `alert_dir` | the configured directory is not writable | point it at a writable path, or ask the owner |
| acceptance item 1 FAIL while the channel looks fine | `curl` without `-f`, or the probe was cut off | add `-f`; rerun acceptance |
| acceptance item 5 n/a | only an upgrade record, no clean install record | n/a is correct; a clean-disk install is what proves item 5 |
| `crewix-send` rc=3 | sent, but the lamps were incomplete | check the peer's reachability; never report it as connected |
| `watchcfg: ... collides` warning | your entry reuses a factory id | rename the entry (e.g. `<id>-agent`) |
| wizard shows an empty model list and saving returns HTTP 401 | key is missing/invalid, or the model field is empty (for example a hosted provider that needs an explicit model id) | run the wizard again with a valid key and model (or load the model list from a reachable gateway); never ask the user to paste keys into an issue or log |
| creating an agent fails with `number of agent is more than limit, cannot create new agent.` | Free tier slot limit (max 3) | upgrade to Pro with a valid license; do not edit TIER/features/policy — an invalid or copied policy fails closed |
| dashboard `/healthz` is OK but `/api/chat` fails | stale dashboard/paths resolution bug (fixed in rc304/rc306) or the configured agent model cannot answer | check `/api/settings`, `/api/chat`, and the selected agent's config/logs; use rc307 or later |
| `config-shape` rc=127: `crewix-configcheck: not found` | the check exists as a `.py` file but the PATH symlink is missing on older installs | run `/opt/crewix/bin/crewix-configcheck.py` for diagnosis, and upgrade to a build that installs `/usr/local/bin/crewix-configcheck` |
| `file-versions` rc=2 after upgrade | installed file hashes do not match the pack manifest (partial/older pack) | verify `/opt/crewix/VERSION`, install the matching official pack (sha in SHA256SUMS), do not hand-edit the manifest |
| `lane-health` rc=3 with `file parts unscanned 1` while age is 0.0h | a file frame is still queued; the check now allows a 15-minute grace (stale_min) before ATTENTION | re-check `crewix-lane health --brief`; escalate only if the backlog is still present after 15 minutes |

---

## 10. Legacy machines and the NAS mirror

1. The NAS copy is **a delivery mirror**, not the source of truth: the authority is the git tree, and the mirror is refreshed with `rsync --delete` (excluding `.git`).
2. **Sync the mirror before building anything from it** (a stale mirror was once shipped inside an ISO).
3. Reading from the mirror is read-only: no editing files there, and never treat "the mirror has it" as "the machine has it".
4. A pack is only official when `sha256` matches the published `SHA256SUMS`; anything else is a candidate.
5. **Publishing is three things, and skipping the third is how a machine gets rewound.** The upgrade guard on an installed machine only runs a pack whose sha256 is listed in `/etc/crewix/trusted-upgrades.sha256` (root:root 0644 — an agent cannot write it). So a pack that is copied to the mirror but not registered cannot be installed, and "install the newest pack" silently resolves to the newest *registered* one, which is an older version: the machine upgrades and simultaneously goes backwards, with no error anywhere.
6. The one command that does all three (mirror + retire old packs + register the sha + run the pack through the gate once to prove it):

   ```
   packaging/crewix-publish.sh dist/crewix-upgrade-<version>.run --host <machine>
   ```

   It exits non-zero unless the gate answers `VERDICT: PASS` or `VERDICT: NOOP` and the installed `/opt/crewix/VERSION` equals the published version. Old packs are moved to `dist/_retired/` (with `RETIRED.md`); they are never left next to the current pack, because a pack built before rc63 carries an installer without the downgrade guard.
7. Read-only check first, if you must not install: `sudo -n /usr/local/lib/crewix/crewix-upgrade --verify <pack>` verifies the payload under the same trust gate and installs nothing.

---

## 11. Errata and lessons (each item checkable)

| # | What happened | Current rule |
|---|---|---|
| B1 | `crewixctl resolve` needed the zeroconf module, so it tracebacked on machines without it | built-in pure-socket mDNS query; `resolve` is not a registry query |
| B2 | binaries were written as bare names in docs | always full paths |
| B3 | `crewix-mem store` was documented but does not exist | `append-raw --text --source` is the write path |
| B4 | `crewix-search` was documented but does not exist | recall covers literal and semantic search |
| B5 | `crewixctl` was documented at `/opt/crewix/bin` | it is `/usr/local/bin/crewixctl` |
| B6 | doctor reported FAIL for optional speech packs | `n/a` when the model is absent; FAIL only when it exists and fails |
| B7 | doctor hard-coded the memory root while the installer hard-coded another | one pointer table, single source of truth |
| B8 | the ISO shipped a stale copy of the doctor | sync first, then build |
| B9 | the `memd` check probed a port that is not always open | shares `crewix-mem status` with doctor |
| C1 | acceptance item 1 read the audit by time window and lost evidence | record an offset, then parse line by line (rc28) |
| C2 | a reboot pushed "cannot hear you" alerts | boot grace window (rc29) |
| C3 | `curl` without `-f` created a false green light | `-f` mandatory; the generated command always has it (rc30) |
| C4 | installing with no human channel left item 1 FAIL forever | refuse install unless `--allow-silent` (rc30) |
| C5 | "repeatable install" was judged by an upgrade record | only an `[install]` record counts (rc30) |
| C6 | `crewix-bb status` tracebacked on a machine with no state configured (`state_dir()` returned `None`) | `state_dir()` always falls back to `/var/lib/crewix` (rc35) |
| C7 | a pipe that was down could have skipped alerts raised meanwhile, and a naive fix would re-send old ones | the sink remembers its last `id`; restart replays only newer records, once (rc35) |
| C8 | the agent inbox had no rotation (rc35), so a long-running machine grew one file without limit | the inbox rotates like the billboard: 10 MB per file, 5 files, and the restart replay looks inside the rotated files too (rc36) |
| C9 | `crewix-alert --setup` saved the channel but never pointed `watch_human` at it, so "run --setup for Telegram" left the watcher silent | `--setup` now wires `watch_human` itself (never overwriting a channel you already set), `--no-wire` opts out (rc36) |
| C11 | a pipe whose sink was empty started at the end of the board and delivered nothing, so on a fresh install every earlier alert was skipped | an empty sink now means "nothing delivered yet": the pipe hands over the whole board once (rc36) |
| C12 | rc36 refused to upgrade a real machine with `BLOCKED_BILLBOARD_UNWRITABLE` even where the board was writable: the probe ran as the service user but read its own script out of a root-only temp directory, and its stderr was swallowed so the refusal blamed the disk | rc37 runs the probe from a copy inside the state dir, keeps the probe's own error line, and prints it plus the state dir owner/mode with the verdict |
| C13 | rc37 aborted on a real machine with `line 220: TMPDIR: unbound variable` and no verdict: the probe's error file was written under `$TMPDIR`, which an operator's shell need not define, and `set -u` turned that into a hard abort | rc38 writes the probe's stderr beside the probe copy inside the state dir (no environment variable involved) and installs an EXIT hook that prints `VERDICT: ABORTED_UNEXPECTEDLY (rc=N, nothing was installed past this point)` whenever the installer stops before reaching a real verdict |
| C15 | The guide said the customer could add monitoring by editing config, but on a real install `/etc/crewix/config.json` is `root:root 0644` and `/etc/crewix/watch.d` is root-owned, so the agent got `Permission denied`; a check placed in `/var/lib/crewix/watch.d/` was silently not read (`entries: []`), because the binary only loaded config `watch_checks` | rc40 adds the agent layer as a real third source: `watch.d/*.json` is read by `crewix-watch` (single entry, list, or `{"checks":[...]}`), reported as `source=agent`, with factory > config > agent precedence, an id collision warning, a root-while-non-root-owned escalation guard, and the installer creates/chowns the directory and prints whether the service user can write it; `crewixctl accept` item 2 verifies it without root |
| C14 | rc38 still refused a healthy machine with `PermissionError: [Errno 13] ... /var/lib/crewix/bb.jsonl` while the state dir showed `tg:tg 750`: an earlier pack had left the BOARD FILE root-owned, and the installer repaired only the directory | rc39 repairs the whole state tree (dirs, `bb.jsonl*`, `watchdog/bb.jsonl*`, inbox, json files) BEFORE any probe runs, and the refusal message now prints the board file's owner and mode as well as the directory's |
| C10 | rotation kept one file more than the documented five (a stray `bb.jsonl.5` survived every rotation) | `KEEP` counts files: the oldest is deleted before the shift, so exactly 5 remain (rc36) |


- **v0.25 (rc41)** — an upgrade no longer trusts `/opt/crewix/VERSION` alone. If the VERSION string says you are current but the installed files differ from the pack (stale or hand-edited VERSION, interrupted install), rc41 reports the differing files and reinstalls instead of printing `VERDICT: NOOP (already up to date)`. A NOOP now also states how many payload files were verified.

- **v0.26 (rc42)** — the first-run experience is a web wizard, and it covers the messaging channels the product actually ships. Opening the console on a fresh machine shows the guided page (`/wizard`): administrator password and LLM provider (the key is tested before it is accepted), agent persona, role, then one card per channel, then a self-check. Channels come from a catalog **generated** from the bundled channel runtime (`tools/gen_channels.py`), not from a hand-written list, so it cannot drift from what the binary supports. Three behaviours are new and each one was a failure mode before: (a) QR channels (`whatsapp`, `signal`, `openclaw-weixin`, `zalouser`, `qqbot`, `openclaw-zaloclawbot`) run the channel CLI's `channels login`, capture the terminal QR, rebuild the module matrix and serve it as SVG — the terminal redraws every ~20 seconds, so only the newest complete block is used; (b) plugin channels install their plugin on first use, and a plugin that cannot load against the bundled core is reported as a channel error instead of showing a card that silently does nothing (`openclaw-weixin@2.4.8` fails on core 2026.11.3 while `2.4.10` loads — the pinned version is recorded in the catalog); (c) credentials are written to `$CREWIX_STATE/channels/<id>.json` mode 0600 and are never echoed back to the page (only `sha256[:8]` and the length), so a screenshot cannot leak a bot token. `install_dir` in the upgrade pack now also installs the catalog JSON and the vendored pure-python QR encoder — the old glob copied `*.py` only, which would have shipped a wizard with an empty catalog.

- **v0.27 (rc53)** — six defects the customer's own acceptance run found, fixed where they are born rather than on the machine they were found on. (a) `crewixctl accept` died on every machine with `CX_ROOT: unbound variable`: the generated `crewixctl` wrapper only defines `CREWIX_HOME` and the `P_*` table, but the `accept)` branch pasted `$CX_ROOT`, and the script runs under `set -u` — so the five customer checks could never run at all. The branch now resolves `$P_CREWIX_ROOT/native/crewix_accept.py` with a fallback to the root, and the upgrade pack repairs an already-installed wrapper (backup `crewixctl.bak_cxroot-<ts>`). (b) `crewix-watch` parsed nothing: any argument at all fell through to "start the daemon", so a typo answered with `OSError: [Errno 98] Address already in use` and a traceback. It now validates argv up front, prints `usage:` on stderr and exits 2 for an unknown argument (and for a non-numeric `--max-age`), keeping `--help`/`--list`/`--test` exactly as they were. (c) `crewix-native` (the repair tool) `die`d on an installed machine because it looked for a source tree that is not shipped with the install; it now resolves the source beside itself, then falls back to an already-installed file and says `KEEP` instead of failing — the install target stays `/opt/crewix/native`. (d) accept item 5 could never pass: the installer never wrote an install record, and only `[install]` lines count, so the item was permanently `n/a`. The installer now appends `<ts>\t[install]\tOK <version> source=<iso|upgrade>` and never truncates; a machine installed before this existed gets one **honest** line from the upgrade pack — `[install]\tBACKFILL <version> note=installed-before-install-record` — and accept reports it as its own `BACKFILL` verdict, not as `PASS`, because the first-install time genuinely is unknown. (e) This guide contradicted itself about `watch.d`: v0.13 said no such directory is read, v0.24 says the agent layer is read. v0.13 now carries the supersede marker. (f) The billboard had one sink and no per-reader position, so a second consumer either saw nothing or had to disable the default pipe. `crewix-bb read --consumer <name> [--limit N]` keeps one offset per consumer in `$CREWIX_STATE/bb.consumers/<name>.offset` (0600, atomic temp+rename, name limited to `[a-z0-9_-]{1,32}`), delivers oldest-first so a `--limit` never skips a backlog, and leaves the default sink and plain `read` byte-for-byte unchanged; a corrupt offset is fail-loud (`rc=5`) and is never rebuilt silently.

- **v0.28 (rc54–rc60)** — three failure modes from the same week, each fixed where it was born. (a) rc54: the upgrade `chown`ed the state tree to the wrong identity, because the service user was guessed (`CREWIX_AGENT:-bryan`) and only read from the *running* unit; it now reads the real unit before touching ownership. (b) rc58/rc59: the A2A reply cleaner stripped too much and too little at once — a first line that merely mentioned a tool was blanked, while a bare banner marker after a leading blank line survived; the cleaner now removes only a real banner **head** (inside the banner block, a marker prefix, short, and carrying no CJK text), and both consume lanes treat "the reply came out empty" as `CLEAN_WIPED` (an error) instead of a quiet success. rc59 also splits the hook's stdout/stderr, adds `WAKE_TIMEOUT`/`REPLY_SUSPECT`, ships `approval/` and `packs/` inside the pack, converts the `bin/`+`approval/` copies into symlinks, and refuses to start when `crewix_paths` is missing. (c) **rc60: `CONSOLIDATE` skips a file that already points at the real file.** Before rc60 every upgrade moved the existing symlink aside and recreated it, so each run left one more `.bak` behind — the directory grew without limit for no change at all. This section documents rc60 because the guide previously jumped from rc53 straight to the A2A work and an operator reading only this file could not tell whether rc60 existed.

- **v0.37 (a2a 1.4.16, 2026-11-16)** — the three lamps stopped lying. Three display-layer defects, all of which could make a delivered message look undelivered (see §6.1). (a) `a2a lamp` printed a literal `A=~`: `ack.go lamps()` never computed A, so the acceptance lamp was permanently missing; it now reads A/B/C properly, and A is also satisfied when the id is already in this end's `inbox/inbox.jsonl`. (b) `home()` fell back silently when `os.UserHomeDir()` failed or returned empty, and a missing `lamps.jsonl` was swallowed as "three false lamps" — so on a machine where `A2A_HOME` was not exported, the CLI read the wrong directory and reported a delivered message as never acked (measured: `mid 02c1e2960001` was in `lamps.jsonl` with `level="A"`, yet the old binary printed `A=~`). It now exits 3 with `ERROR lamps file not found: <real path> (A2A_HOME=…)`. (c) `a2a send` waited only 5s for the C lamp and printed one line; acks commonly take 3–8s and longer on a busy peer, so an impatient operator re-sent (a second delivery, not a fix). It now waits 15s, polls once more for 10s, and the WARN names the exact re-check command. Protocol untouched: `/a2a`, `/ack` framing, identity files, `lamps.jsonl` field names and de-duplication are unchanged, and 1.4.16 ↔ 1.4.15/1.4.11 still interwork. Shipped as `efd397e6cfef92fc` to `.160` and `.156` (four lanes each); `.150`/`.144`/`.151`/iris still on older builds. Pack: `/mnt/agentNAS/source_code/A2A/a2a-listener/v1.4.16/` (`BUILD.md`, `CHANGES_1.4.16.md`, `SHA256SUMS`). A first build was made from a stale source snapshot (`/tmp/a2asrc`, no `bb` subcommand) and was rolled back within two minutes of landing on `.160`; the rule that caught it is the one worth keeping: **a source tree is authoritative only if rebuilding it reproduces the live binary byte for byte** (rebuilding `/tmp/packverify` gave `1f303c4239704e41` = live 1.4.15).
- **v0.37 (rc75)** — a frame that cannot be delivered no longer blocks every frame behind it. The wake hook scans `inbox.jsonl` with a single offset; when a frame failed to wake it rewound the offset and stopped the pass, and each retry pushed `retry.next` further out (measured at `.156`: one `selftest_a` frame reached attempt 9, so the pass waited ~18 minutes and then the same frame blocked again — from 09:36 to 11:05 every frame sent to that agent was in the inbox and none was ever scanned, while the service reported `active`). Three changes: the text pass skips frames already recorded under `dead` (before this it only honoured `seen`, so a dead-lettered frame kept being woken); `retry.next` is clamped to a one-hour horizon, and a state file carrying a far-future value is corrected instead of trusted; and a failure whose cause is a caller that does not exist (`identities` has no such identity, e.g. `selftest_a`) is terminal on the first attempt — the frame is recorded `WAKE_DEAD` with `reason=caller_unknown` and the scan continues, instead of being retried to exhaustion. A dead frame now advances the offset rather than rewinding it, which is the part that actually removes the head-of-line block. The regression test `tests/hook_head_of_line.py` (four cases: far-future retry, dead frame, unknown caller, transient failure) is now a build gate — `packaging/build-upgrade-pack.sh` refuses to produce a pack (exit 3) unless all four pass, and running the same test against the rc74 hook fails three of them. Correction (2026-11-16, issued after publication): the first report of this incident said the stuck frame's `retry.next` (1794798564) was "about a year away". That was misread during the triage — the value was roughly the current time plus the ninth backoff step, not a year. The block is real and the fix is unchanged: each failed attempt pushes `retry.next` further out while the scan offset stays on the same line (at attempt 9 the pass waits about 18 minutes, then blocks again), so a single undeliverable frame keeps every later frame unread indefinitely.
- **v0.36 (rc74)** — the upgrade pack now carries the memory core, and publishing refuses to ship binaries that no longer match their source. Measured on `.156`: after rc71, rc72 and rc73 were installed, `/opt/crewix/bin/crewix-mem` was still dated 2026-11-15 03:09 (sha `086ee45c`) — the moment of the last full install — because the pack only ever carried `crewix-native.sh`, so no memory-core fix could reach an installed machine no matter how many upgrades ran. The pack build now fails with exit 3 instead of producing a pack without it, the upgrade installs `crewix-mem` into the command tree, links it as `crewix-mem`, and aborts the install if `crewix-mem edition get` does not actually run. Second: `crewix-publish.sh` now runs the binary-provenance gate (`packaging/binprov.py check`) before mirroring, and a source module edited after its binary was built fails the publish with rc=5 instead of being shipped silently — on 2026-11-16 that gate caught `src/crewix_paths.py` (`2724f6a3`→`bd642932`) against a stale `crewix-mem`, and the same run rebuilt `crewix-mem`, `crewix-listen` and `crewix-speak` before anything was published.
- **v0.36 (rc74) — detail.**
  **What was wrong:** `/opt/crewix/bin/crewix-mem` is a compiled binary, but the pack only ever carried `bin/crewix-native`, so upgrading a machine never replaced the memory core — one live machine still ran a binary dated the day of its original install (`086ee45c…`, 2026-11-15 03:09) through three upgrades, while the source it was supposed to match had moved on. Source fixes could therefore never reach a customer's memory core. The pack now ships `payload/bin/crewix-mem`, and step 4 installs it, links it to `/usr/local/bin/crewix-mem`, and **runs it** (`crewix-mem edition get`) before continuing — a binary that cannot execute on the target aborts the upgrade instead of silently installing.
  **Ownership:** `bin/` payload files are installed `root:root 0755` (before this version the memory binary was `root:tg` because the original installer set it that way). Only execute permission matters — any service user can run it, and the writable state under `/var/lib/crewix` keeps its own ownership, so a service running as the agent user still writes normally.
  **Where the provenance gate lives, and why it is not on the machine:** the gate (`packaging/binprov.py`) checks that each shipped binary was built from the current sources. It now runs at **build** (`build-upgrade-pack.sh`, refuses to build a stale pack) and at **publish** (`crewix-publish.sh`, refuses to mirror, plus a per-binary sha compare between the packed file and its verified source so a renamed or hand-patched payload cannot slip through). It is deliberately **not** part of the on-machine guard: provenance needs the source tree and toolchain, which a customer machine does not have. What protects the machine instead is integrity, not provenance — the pack's sha256 must be present in `/etc/crewix/trusted-upgrades.sha256` (root-only, written by publish, `--force` does not bypass it), and step 1 verifies every payload file against `SHA256SUMS`. So a pack dropped onto a share by hand still cannot install until root adds its sha.

- **v0.35 (rc73)** — an aborted run now says what actually happened. `bash pack.run --verify` is not a pack option (read-only verification is `crewix-upgrade --verify <pack>`, run as root through the trust gate), but mistyping it produced a log line reading `VERDICT: ABORTED_UNEXPECTEDLY (rc=2, install incomplete - files may already be replaced)` — an auditor reads that as a half-written install when in fact the pack had not touched a single file. Two changes: an unknown option now writes `VERDICT: UNKNOWN_OPTION '<opt>' (nothing changed - no product file was touched; --help lists the options)` and the console message names the correct read-only command; and every abort **before step 4** reports `nothing changed - the install had not started`, keeping the stronger "files may already be replaced" wording only for aborts that really happen after files have been written. The EXIT trap also no longer attempts a rollback of a run that never installed anything.

- **v0.34 (rc72)** — four defects that were all invisible on a green run. (a) Publishing now writes **and** checks the file ledger on the same knife: `retire`/`--keep-old` move files out of `dist/`, while the ledger was regenerated by a separate manual command, so the two drifted on every publish (the mirror's `SHA256SUMS` still listed 61 lines pointing at the already-retired rc69, its `FILES.md` claimed rc67, and rc70/rc71 were unregistered). `crewix-publish.sh` step 6 now runs `files_register.py --write` and then `--check` against the mirror, and a red check fails the publish with `rc=6` instead of handing over "published, ledger red". (b) The upgrade no longer writes a byte-identical "backup" of the approval policy: it compared nothing, so a machine that never edited its policy accumulated one fake `.bak` per upgrade (measured on `.156`: 52 backups, 47 of them the same sha256 as the live file). A backup is now made only when the local file really differs from the pack copy **and** no backup with that sha already exists. (c) The post-install check of `crewix-bb-agent` no longer rolls a good install back because of a permission window: the state tree is `chown`ed during the install, so the unit briefly could not open `inbox/bb.jsonl` (`status=4/NOPERMISSION` four times over 20s on `.156`) and the 22s wait expired just before it recovered; the wait is now 40s, re-asserts state ownership every 5s, and passes only when the service user can actually write the inbox — not merely when `systemctl is-active` says so. (d) The billboard audit line survives an operator who cannot execute `crewix-bb`: `/opt/crewix/bin` is `0750 root:tg`, so `runuser -u <operator>` failed with `Permission denied` and every `upgrade START`/`END` line was lost (the pack still reported only `WARN`). It now falls back to posting as root and says so.

- **v0.35 (rc82)** — a cut that replaced the files but left three services running the old code, and a process name that still said `hermes`. (1) The upgrade restarted a hand-written list of units; on `.156` (2026-11-16 21:41 HKT) `crewix-sched`, `crewix-memd` and `crewix-app` were not on it, so after the cut the machine held rc81 files but ran pre-rc81 code in those three, while every checklist item read green. The pack now derives the restart set from the machine itself: every active `crewix-*.service` not already restarted is `try-restart`ed, and a unit that does not come back is printed instead of being counted as done. (2) The migration's "which units were active" list had the same hand-written three, so it is now read from the unit directory. (3) The upstream package sets the visible process name through `setproctitle` / `prctl(PR_SET_NAME)`; path renaming never touched it, so `ps` still showed `hermes` for the gateway. rc82 rewrites that title string to `crewix-core` (string only - module names and imports are untouched), and both the migration and the upgrade apply it. Evidence required before this counts as done: `ps -eo user,comm,args | grep crewix-core` shows the gateway under the new name, and `ActiveEnterTimestamp` for every `crewix-*` unit is later than the cut. Still not clean after rc82, stated plainly: `~/.hermes`, `HERMES_HOME`, the venv's own module names (`hermes_cli`, `agent/`, `hermes_agent-*.dist-info`) and the compat symlinks `hermes`/`hermes-agent`/`hermes-acp` remain (L3 is a separate work order).
- **v0.35 (rc145)** — the manual became auditable, and six silent disagreements were closed. (1) **`tests/guide_audit.py`** runs as a build gate: the shipped `AGENT_USER_GUIDE.md` must pass `version_binding` (its binding equals `VERSION`), `forbidden_claim` (no "ten checks", no hard-coded skills count, no never-shipped `src/` directory, which exists on no machine), `path_exists` (every `/opt/crewix/...` path named in the text must have a source counterpart or be a known runtime-optional file) and `section_ref` (every `§N.N` has a heading); a FAIL aborts the pack. Reason: on 2026-11-21 three separate machines each hit the same wrong claims, and a reminder had already failed to stop the second occurrence. (2) **One `crewixctl`, not two**: the installer writes `$CREWIX_HOME/bin/crewixctl` and links `/usr/local/bin/crewixctl` to it, and the upgrade's in-place `sed` resolves the real file first instead of replacing the symlink with a second copy (measured on `.151`: two independent copies, 14,360 B and 15,697 B, only one of which an upgrade repaired). (3) **`doctor` and the alert pipe read one credential list** (see §4) and name the file they used; a diverging second `channels.env` produces a WARN instead of a machine that reports one bot and alerts through another. (4) **A `crewixctl` that cannot tell which agent it belongs to now says so** (`WARN identity cannot infer agent name`) instead of quietly running as `crewix` and producing false FAILs. (5) **`crewix-publish` (mDNS) is optional**: an absent or inactive unit is `INFO`, and only a unit that exists and has failed is a FAIL — before this, an optional feature made `doctor` exit 1 on two of three machines. (6) **Semantic recall no longer reports a false green**: `--vec-stats` probes `/embed` for real before claiming `ready: true` (.144 reported `ready: true` with `http_code=000`, `vectors 0`, `pending 7517` — it was running keyword recall only), and `pending` is now counted by a join against `docs` rather than by subtraction.
- **v0.34 (rc81)** — the first real-machine cut of the rename (rc80 on `.156`, 2026-11-16 21:30 HKT) exposed three real bugs that no sandbox test caught, and rc81 fixes them. (1) The pointer loader exported only the neutral names, but `crewixctl` on an installed machine was generated by an older installer and still read the old names, so the very first `crewixctl turn` died with `P_CREWIX_HERMES_AGENT: unbound variable` - the whole CLI was dead, not just the renamed path. The loader now also exports the old names as read-only aliases, so an upgrade cannot cut a machine off from its own command line. (2) The migration rewrote units, entries and the tree, but `/opt/crewix/crewix.yaml` kept `command:` pointing at the old location, which no longer existed; any component that reads that file could not exec. The migration now rewrites `*.yaml` under the product root as well and restores them on rollback. (3) The `crewix.yaml` master shipped a hard-coded agent home instead of the `${CREWIX_AGENT_HOME}` pointer, so a fresh install of a second agent would point at another agent's tree. Also `crewixctl status` printed the core version with a trailing bracket (`2026.9.24)`), now clean. Measured on `.156` after the cut: `crewixctl turn "answer with one word: OK"` -> `OK`; `doctor` all OK (`channel` is INFO - Telegram runs on the gateway channel, not `channels.env`); `accept` PASS 5 / FAIL 0 / BACKFILL 1; 11 `crewix-*` units active, `systemctl --failed` 0; zero files inside the tree still carrying the old absolute base; `pyvenv.cfg prompt = agent-core`; `/etc/crewix/paths.conf` holds no old-name key. Still visible after rc81 (stated plainly, not claimed clean): `~/.hermes` (multi-GB state directory, L3), `HERMES_HOME`, the upstream module names inside the venv (`hermes_cli`, `agent/`, `hermes_agent-*.dist-info`), the process title the upstream package sets (`ps` still shows `hermes` for the gateway process), and the compatibility symlinks `hermes`, `hermes-agent`, `hermes-acp` next to the new entries (`CREWIX_KEEP_COMPAT=0` removes them).
- **v0.33 (rc70–rc71)** — a wake whose message text begins with a dash no longer dies as a usage error. The hook passes the frame text straight to `crewixctl turn`, and that wrapper ran `hermes -z "$*"`; argparse treats a value that starts with `-` as an option, so a frame whose body was literally `--help` (sent by mistake from `.160`) produced `usage: hermes ...` and `rc=2` — the frame was never woken, and the hook could only dead-letter it (`WAKE_BADRC`, mid `0496b7500001` at 08:07:54 was exactly this). The prompt is now bound as `-z="$*"`, which argparse parses as one value, and an empty or whitespace-only prompt is refused up front with `crewixctl turn: empty prompt received, wake refused (rc=2)` on stderr instead of an opaque CLI usage dump. The upgrade pack repairs an installed `crewixctl` too: without that step the fix only reached freshly installed machines, because the wrapper is created at install time and every later upgrade left it alone (measured on `.156`: `/usr/local/bin/crewixctl` was still dated the previous day and `turn --help` still exited 2 after rc70 was installed; the repair keeps the old file as `crewixctl.bak_zq-<ts>` and restores it if the syntax check fails).
- **v0.32 (rc68–rc69)** — the trust list and the dist directory now agree: publishing prunes retired pack lines from the trust list (before this, `_retired/` packs stayed trusted while no longer being installable, and an install attempt pointed at `dist/_retired` was refused with `REFUSE: path outside /mnt/agentNAS/common/crewix/dist`). A read-only `--check`/`--verify` also no longer overwrites `last-upgrade.progress` — a verify run used to leave `2/8` behind and read like a stalled install.
- **v0.31 (rc67)** — the directory-pointer gate now passes instead of being red noise, and an unrunnable wake no longer retries five times. The gate reported 909 violations; every one was either a generated `dist/` copy, a comment or docstring, an env-overridable fallback, or a deployment script whose job is to define the install layout — the gate now recognises those mechanically (Python docstrings are found with `tokenize`, not by guessing) and the remaining 16 real hits are gone: a new `crewix_place` module is the single place that resolves directories (`root()`, `etc()`, `state()`, `native()`, `hermes_bin()`, `version_file()`), and `crewix_alert`, `crewix_bb`, `crewix_channel`, `crewix_channel_link`, `crewix_packs`, `crewix_transport` and `crewix_watch` all go through it. Run `bash packaging/check_path_pointers.sh` — it now prints `PASS` (it used to print 909 `FAIL` lines, which is the same as no gate at all). Second: a turn that fails with `rc=2` (CLI usage error, e.g. an empty prompt) is deterministic, so the hook records `WAKE_BADRC` once and dead-letters the frame instead of retrying five times and then writing `WAKE_GIVEUP`; on this machine one bad frame was woken eight times over 14 minutes for no reason. Third, the post-install `crewix-bb-agent` check no longer fails a healthy machine: it re-repairs state ownership, then waits up to 20s for the pipe to stay up (the unit is `Restart=always`/`RestartSec=5`, so a transient restart looked like a dead pipe), and on a real failure it prints the last three log lines in the receipt instead of just a unit name. The underlying bug was worse than a slow restart: when the state directory could not be resolved for a moment (the install is replacing modules), `crewix-bb` fell back to a *relative* path, so the pipe died with `Permission denied: 'inbox'` — a directory that has nothing to do with the board. It now raises and says why, and the next restart picks the right path.
- **v0.30 (rc66)** — publishing is now one command: `packaging/crewix-publish.sh` mirrors the pack, retires older packs and registers its sha256 in the machine's trust list, then runs it through the gate and fails unless the gate answers PASS/NOOP and the installed version equals the published one. Before this, mirroring and registering were two separate manual steps, the trust list stopped at rc60, and every "install the latest" resolved to rc60 — a machine at rc62/rc63 was rewound three times in one morning (receipts `upgrade-20261116_063502/064443/065448`, caller `tg`), each time reporting success.
- **v0.29 (rc61–rc66)** — the pack became self-complete and the upgrade stopped dying quietly. rc61/rc62: the build now carries **every** runtime module from `src/` (the build gate fails with `rc=3` if one is missing, so a pack can no longer ship a hook that imports a module it forgot), the installer consolidates flat root `*.py` into `native/` symlinks (the `sys.path[0]` shadow: a stale root copy silently wins over the module you just installed), and a `.bak` is made only when the content really differs. rc63/rc64: a **downgrade is refused** (`BLOCKED_DOWNGRADE`, `rc=4`) unless you pass `--allow-downgrade`; packs older than rc63 cannot enforce it. rc65: an aborted install **restores the previous `VERSION`** instead of leaving the new number behind while claiming nothing was installed. rc66 (this pack): `bin/` and `approval/` are consolidated too (`/opt/crewix/bin/crewix_transport.py` was still a flat copy and could win `sys.path[0]`); the upgrade runs in **its own transient systemd unit**, so a service restart at step 6 cannot kill the pack — on .156 the rc65 run was started from inside an agent turn, the unit hosting the caller went down with the services, and the pack was killed at `[6/8]` (SIGKILL: no trap can run, receipt stopped, no `VERDICT`); every step now also writes `/var/lib/crewix/last-upgrade.progress`, so a killed run still leaves its last step on disk; and `crewix-upgrade --verify <pack>` gives a **read-only** payload verification under the same trust gate for an operator who must not install.

- **v0.32 (rc78-rc79)** — one machine can have two principals, and the pack now records both. `--ops-user=<name>[,<name>]` names the operator account (typically the human who owns the tool layer): it is written into `/etc/crewix/paths.conf` as `ops.user = <name>` and receives exactly the same two whitelisted commands as the agent in `/etc/sudoers.d/50-crewix-agent-guards` (`crewix-upgrade`, `crewix-svcctl`) — nothing else. The agent (`--agent=`, `agent.name`) keeps ownership of the state and the services. A name that does not exist on the host aborts with exit 1 before anything is written. Without `--ops-user` the pack behaves exactly as rc77. (rc79 carries no code change over rc78: rc78 was built and published once before this guide line was updated, so it went out with a binding that named rc77; rc79 is the same code with the binding and this entry in place. Same-version packs with two different hashes are not acceptable, hence the bump.) Verified on a real root shell in a mount namespace: `--agent=tg --ops-user=brainadm` gave `RC=0`, `VERDICT: PASS`, `agent.name = tg` + `ops.user = brainadm`, and two guard lines for each account; `--ops-user=nosuchuser_zz` gave `RC=1` with zero product files touched.
- **v0.31 (rc77)** — the pack now survives a shared host. Four defects a QC pass found on a live machine
  that already ran four agents (and had a product layer installed before `VERSION` existed):
  a root tree without `VERSION` is no longer a dead end (it is announced and upgraded; an empty directory
  is still refused); the service user is no longer inferred into `root` — `--agent=<name>` exists, and when
  nothing identifies the agent the pack stops with `VERDICT: BLOCKED_SVCUSER_UNRESOLVED` (exit 5) and
  changes nothing; `--allow-root-svc` is the explicit way to ask for a root install; and the pack writes
  the `agent.name` line in `/etc/crewix/paths.conf` that its own permission gates read (before this, those
  gates were skipped silently and no sudoers entry was ever created). Verified on a real root shell:
  refusal exit 5 with zero writes, explicit `--agent` upgrade `PASS`, legacy tree `PASS`.

**How this document stays honest**: it is bound to `VERSION`; every claim in it is a command you can run. If a claim and a real machine disagree, **the machine wins** — report it, and it gets corrected here.

---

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
