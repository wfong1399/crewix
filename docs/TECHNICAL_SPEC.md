# Crewix Free — Technical Specification

**Product:** Crewix Free  
**Version covered:** 1.0.0-rc319  
**Edition / tier:** `edition=crewix` · `tier=free`  
**Deployment model:** single host / single IP  
**License:** Apache License 2.0  
**Last updated:** 2026-12-18

## 1. Overview

Crewix Free is a self-hosted multi-agent system for a single Linux host. One **supervisor** agent coordinates up to **three crew agents** (four agents in total). Each agent has its own identity, configuration, local memory, five local network ports, and its own LLM and messaging-channel binding. All state stays on the customer's machine.

Crewix Free is the single-host edition. Crewix Pro and Brainix are separate editions/tiers and are described in §11.

![Crewix architecture](demo/09_architecture.png)

## 2. System requirements

| Area | Requirement |
|---|---|
| OS | Linux, Ubuntu primary; x86_64 |
| CPU / RAM | 4 CPU / 4 GB RAM recommended |
| Disk | 40 GB recommended |
| GPU | Not required for Crewix Free; CPU-only is supported |
| Network | Outbound HTTPS for LLM API and messaging channels; local browser access to the host |
| Browser | Modern browser for setup wizard, Console and Dashboard |
| LLM | OpenAI-compatible HTTP API (local endpoint or cloud provider) |
| Messaging | Optional: Telegram, WeCom (Enterprise WeChat), WeChat credentials |

## 3. Editions, tiers and limits

| Property | Value |
|---|---|
| Edition | `crewix` — 3 memory layers (raw / distilled / mid-term), CPU only |
| Tier | `free` — single host, single IP |
| Agent slots | 0–3 (4 agents): slot 0 = supervisor; slots 1–3 = crew agents |
| Supervisor | One per host/IP, created by the installer; required |
| Subagents | Internal workers; do not count toward the agent limit and have no A2A port, identity or token |
| External A2A cluster | Not part of Free (single host only) |
| Memory layers | 3: raw (verbatim) → distilled → mid-term |
| AgentNAS shared storage | Not included in Free (local storage only) |
| Host dashboard | Crewix Free Dashboard: Agent Setting + 1:1 Chat |

Enforcement: attempting to create an agent beyond the Free limit returns the error string:

```text
number of agent is more than limit, cannot create new agent.
```

and exits non-zero without creating the agent.

## 4. Architecture

### 4.1 Host layers

| Layer | Contents |
|---|---|
| System layer (L0) | Product code, binaries, service definitions under `/opt/crewix` |
| State layer | Service state, receipts, health/doctor results under `/var/lib/crewix` |
| Agent layer (L2) | Per-agent home: identity/SOUL, configuration, env (mode 600), memory, workspace |
| Local registry | `/etc/crewix/registry_master.json` (local scope for a Free host) |

Paths are resolved through configuration pointers (`paths.conf` / identity files); IPs, ports and paths are not hardcoded into product logic.

### 4.2 Agent slot and port model

Every agent owns five local ports derived from its slot number `s`.

| Role | Default formula | Example slot 0 | Bind | Purpose |
|---|---|---|---|---|
| `msg` | `24000 + s` | 24000 | `0.0.0.0` | A2A message / inbox listener |
| `ack` | `24010 + s` | 24010 | `0.0.0.0` | A2A acknowledgement listener |
| `app` | `24020 + s` | 24020 | `0.0.0.0` | Agent app HTTP API (`/ask`) |
| `sched` | `24030 + s` | 24030 | `127.0.0.1` | Scheduler health |
| `watch` | `24040 + s` | 24040 | `127.0.0.1` | Watchdog health |

Host-level defaults:

| Service | Default port | Bind | Notes |
|---|---|---|---|
| Crewix Console / first-run setup wizard | 8080 | `0.0.0.0` | First run: guided setup; afterwards Console login |
| Crewix Free Dashboard | 24080 | `0.0.0.0` | Chat + Agent Setting |

Slot allocation uses the lowest free slot. Ports follow the same table across agents and tiers; the single port table is the source of truth.

### 4.3 Runtime components

| Component | Function |
|---|---|
| Agent service (`crewix-<agent>-agent` / `crewix-agent`) | Runs the agent runtime |
| A2A listener (`crewix-<agent>-a2a`) | Accepts authenticated A2A message frames |
| A2A hook (`crewix-<agent>-a2a-hook`) | Wakes the agent from its inbox |
| App service (`crewix-<agent>-app` / `crewix-app`) | Serves the agent app HTTP API |
| Scheduler (`crewix-<agent>-sched` / `crewix-sched`) | Schedules and runs jobs |
| Watchdog (`crewix-<agent>-watch` / `crewix-watch`) | Runs health/monitoring checks and alerts |
| Memory queue (`crewix-memd`) | Processes memory writes and layers |
| Embedding service (`crewix-embed`) | Optional semantic search; FTS fallback is available |
| Console (`crewix-console`) | Guided setup, LLM settings and host status |
| Dashboard (`crewix-dashboard`) | Free Dashboard: Chat and Agent Setting |
| First-boot service (`crewix-firstboot`) | One-time host initialization |

The exact unit set differs by agent count. On a verified rc319 Free host with two agents (supervisor + one crew), the active set includes `crewix-console`, `crewix-dashboard`, `crewix-app`, `crewix-sched`, `crewix-watch`, `crewix-memd`, and per-agent `agent`, `a2a`, `a2a-hook`, `app`, `sched`, `watch` services.

## 5. Agent model and roles

| Role | Slot | Purpose | Privileges |
|---|---|---|---|
| Supervisor | 0 | Coordinates the host, first-contact capabilities, local agent operation | Elevated administrative rights on the host (system-wide optional components) |
| Crew agent | 1–3 | Works for the supervisor; executes tasks | Own service user; no root |
| Subagent | — | Internal worker of a parent agent | No A2A identity, port or token; not counted in the limit |

The first agent created by the setup wizard is the supervisor. Each agent has its own identity, configuration, memory and channel credentials. Credentials are not inherited across agents.

## 6. LLM configuration

- Interface: OpenAI-compatible HTTP API; local or cloud.
- Configured during Page 3 of the wizard (provider, base URL, API key, model) and testable before saving with **Save and Test**.
- Models can be listed with **Load Model** on the wizard page.
- Each agent has its own LLM configuration; a model/provider change is an agent-level configuration change.
- API keys are stored in the agent's environment configuration with mode `600`; secrets are never shared between agents.
- Crewix Free does not require a GPU; local LLM hosting is an external endpoint you provide.

## 7. Messaging channels

- Supported channels include **Telegram**, **WeCom (Enterprise WeChat)** and **WeChat**.
- Each agent is bound to one messaging channel.
- Telegram agents require a distinct bot token per agent.
- Setup is completed on Page 3 of the wizard or from the agent settings; credentials go into the agent's protected environment.
- Channel connectivity and agent state are visible from the Console/Dashboard and health checks.

## 8. Memory and data

- Three memory layers: **raw** (verbatim record), **distilled** (condensed knowledge), **mid-term** (working memory).
- Memory is stored locally per agent; the memory root is resolved by pointer, not hardcoded.
- Project and big-picture layers are not part of Crewix Free; they are added by Brainix (5 layers, GPU host).
- Model calls go to the LLM provider configured by the customer. No license server is required for Crewix Free, and the upgrade package does not send data back.

## 9. Security model

- **Secrets:** per-agent env files are mode `600`; credentials are not inherited by new agents; logs and reports should mask secret values.
- **Supervisor privileges:** the supervisor has elevated host rights for system-wide first-contact components (OCR/STT/TTS). Crew agents run without root.
- **Console and Dashboard:** access is password-protected (set during the wizard). Keep the console on a trusted network.
- **Network exposure:** `sched` and `watch` bind to `127.0.0.1` only; `msg`, `ack`, `app`, Console and Dashboard bind externally by default. Restrict the host firewall / cloud security group to ports you actually need.
- **A2A authentication:** A2A frames use per-agent identity and tokens; the local registry controls local addressing.
- **Fail-loud:** errors and limit violations return explicit errors and non-zero exit codes; missing optional components degrade explicitly (for example embeddings fall back to FTS) rather than silently passing.
- **Health checks:** `crewix-doctor` verifies the host; `crewix-uniform check` verifies per-agent shape consistency.

## 10. Operations and lifecycle

### 10.1 Install paths

| Method | Use | Size |
|---|---|---|
| Full ISO `crewix-installer-1.0.0-rc319.iso` | Fresh machine | 3,584,067,584 B |
| Upgrade `.run` `crewix-upgrade-1.0.0-rc319.run` | Existing Crewix host only | 10,521,741 B |
| `https://downloads.crewix.dev/install.sh` | One-line upgrade wrapper for existing hosts | downloads and verifies `.run` |
| Prebuilt VM image `crewix-free-1.0.0-rc319.qcow2` | Fresh machine via import (Proxmox / KVM / libvirt) | 3,320,578,048 B |

Checksums are published at `https://downloads.crewix.dev/SHA256SUMS`. The ISO is hosted on R2 because it exceeds GitHub's 2 GiB per-asset limit.

### 10.2 Upgrade and rollback

- The `.run` package verifies the checksum of every file; on failure it rolls back automatically to the previous version.
- It backs up `/opt/crewix` and `/etc/crewix` before applying changes and preserves existing configuration and user data.
- `install.sh` downloads the pinned `.run`, checks size and SHA256, aborts on mismatch, and refuses to run on a host with no existing Crewix installation (fresh installs must use the ISO).
- Re-running a same-version pack is normally refused; `--force` is an explicit repair option in the upgrade pack.

### 10.3 Verification commands

| Command | Checks |
|---|---|
| `crewix-doctor` | Host health; on verified rc319 cold install: PASS 28 / 0 FAIL / 5 n/a |
| `sudo crewix-uniform check` | Per-agent shape and identity consistency |
| `crewix-watch --list` | Installed watchdog checks |
| `crewix-accept` | Five acceptance items |

### 10.4 Storage and backup responsibility

The host holds `/opt/crewix` (product), `/var/lib/crewix` (state) and per-agent home directories. Upgrades back up product configuration automatically; customers should still take VM snapshots or file-level backups before major changes.

## 11. Free vs Pro vs Brainix

| Capability | Crewix Free | Crewix Pro | Brainix |
|---|---|---|---|
| Memory layers | 3 (raw/distilled/mid-term) | 3 | 5 (adds project/big-picture) |
| Hosts | Single host / single IP | Multi-host A2A, same `/24` subnet only | Same as Pro |
| Agents per host | 4 (slot 0–3: 1 supervisor + 3 crew) | 8 (slot 0–7: 1 supervisor + 7 crew) | 8 (slot 0–7) |
| Supervisor | One per host | One per host | One per host |
| Ports per agent | 5 (msg/ack/app/sched/watch) | 5 (same table) | 5 (same table) |
| AgentNAS | Not included (local storage) | Optional shared AgentNAS | Same as Pro |
| Dashboard | Free: Agent Setting + 1:1 Chat | Pro: multi-agent meeting + cluster host dashboard | Same as Pro |
| License | Apache-2.0; no license file | Offline signed license per machine (`machine_id`) | Includes Pro rights + 5-layer memory |
| Purchase/delivery | GitHub public release / download mirror | Binary + private module + license | Binary + private module + license |

Pro is a separate paid tier; Brainix is the next product with 5-layer memory on a GPU host. See [WHY_CREWIX_PRO.md](WHY_CREWIX_PRO.md).

## 12. Known limitations (Free)

- Single host / single IP only; no multi-host A2A cluster.
- Maximum four agents: one supervisor + three crew agents.
- Three memory layers only; no project or big-picture layer.
- No shared AgentNAS storage.
- No multi-agent meeting or cluster host dashboard.
- Linux only (Ubuntu primary); x86_64 expected.
- ISO is 3.58 GB and hosted outside GitHub due to the 2 GiB asset limit.
- `.run` is an upgrade package for existing installations only, not a fresh installer.

## 13. Support and licensing

- License: Apache License 2.0 (see `LICENSE`).
- Technical support: **helpdesk@testatt.net**
- Company website: https://www.testatt.net
- Downloads: https://downloads.crewix.dev/
- Repository: https://github.com/wfong1399/crewix
- Related docs: [Illustrated installation guide](INSTALLATION_GUIDE.md) · [Quick start](QUICKSTART.md) · [FAQ](FAQ.md) · [Why Crewix Pro](WHY_CREWIX_PRO.md)
