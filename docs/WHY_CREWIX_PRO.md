# Why Upgrade from Crewix Free to Crewix Pro?

**Crewix Free** is the complete single-host edition: one supervisor, up to three crew agents, local memory, LLM and messaging channels, with the same security and operational rules as the paid tiers.

**Crewix Pro** is for teams that have outgrown a single host or the four-agent ceiling, or that want one place to manage several machines on the same LAN.

![Crewix Free vs Crewix Pro](demo/free-vs-pro.svg)

## Six reasons to move to Pro

### 1. Double the agent capacity on a host

- **Free:** 1 supervisor + 3 crew agents = **4 agents** (slots 0–3)
- **Pro:** 1 supervisor + 7 crew agents = **8 agents** (slots 0–7)

If you are already hitting the Free error `number of agent is more than limit, cannot create new agent.`, Pro removes the four-agent ceiling without adding another machine. The five-port-per-agent model and local Dashboard workflow stay the same.

### 2. Coordinate multiple machines on your LAN

Free runs on one host / one IP. Pro adds **multi-host A2A** for machines on the **same `/24` subnet** (`192.168.X.0/24`):

- Each host keeps its own autonomous supervisor and its own local operation.
- Hosts can work together; the cluster dashboard is a control surface, not a single point of failure for local agents.
- Public IPs, Cloudflare tunnels and cross-subnet peers are rejected **fail-loud**; Pro clustering is intentionally LAN-only.

### 3. Pro Dashboard: multi-agent meetings and cluster view

| Dashboard | Crewix Free | Crewix Pro |
|---|---|---|
| 1:1 Chat | Yes | Yes |
| Agent Setting | Yes | Yes |
| Multi-agent meeting | — | Yes |
| Cluster host dashboard | — | Yes |

The Dashboard is a separate package from the core; upgrading from Free to Pro adds the Pro dashboard without changing the Free agents or their data. The Dashboard does not count as an agent and does not consume a license slot. If the Dashboard host goes down, local agents on other machines keep running.

### 4. Optional shared AgentNAS storage

Free keeps memory and data on the local host. Pro can optionally point to one **AgentNAS** on your network for shared storage. The NAS is selected in local configuration; because a Pro license is bound to the machine (`machine_id`), changing NAS does not require reissuing the license.

### 5. Offline, per-machine licensing — no phone-home

- One **offline signed license file per machine**, bound to `machine_id`.
- The license carries the tier/product and limits (including max agents).
- No license server call and no dependency on a vendor control plane.
- A Pro license is per machine, not cluster-wide; Brainix includes Pro rights and does not add another Crewix license fee.

### 6. A clear path to Brainix and 5-layer memory

Crewix Pro keeps the **3 memory layers**: raw → distilled → mid-term.  
**Brainix** is the next product: the same agent experience plus **5 layers** — raw, distilled, mid-term, **project**, and **big-picture** — on a GPU host.

Important distinction:

- **Pro** = more agents + multi-host LAN + Pro dashboard + optional AgentNAS; **3 memory layers**.
- **Brainix** = Pro rights **plus** the two additional memory layers; requires a GPU host.

A team that expects to grow into long-range project and big-picture memory can standardise on the Crewix family now and move to Brainix without changing the agent model.

## Free vs Pro at a glance

| Capability | Crewix Free | Crewix Pro |
|---|---|---|
| Agents per host | 1 supervisor + 3 crew (4 total) | 1 supervisor + 7 crew (8 total) |
| Host scope | Single host / single IP | Multi-host A2A, same `/24` subnet only |
| Memory layers | 3 | 3 (5 with Brainix) |
| Local LLM + cloud API | Yes | Yes |
| Telegram / WeCom / WeChat | Yes | Yes |
| AgentNAS | — | Optional, one shared NAS |
| Dashboard | Agent Setting + 1:1 Chat | Multi-agent meeting + cluster host dashboard |
| License | Apache-2.0; no license file | Offline signed license, one per machine |
| Delivery | GitHub public release | Binary + private module + license |

## What stays the same when you upgrade

Pro does not weaken the fundamentals:

- Same security model, per-agent credential isolation and secret handling
- Same backup, fail-loud, health-check and doctor rules
- Same three-layer memory integrity and local-first operation
- Same five-port-per-agent model; no hardcoded IP/port/path
- Same supervisor-per-host model
- Local agents keep running if the cluster dashboard is unreachable

## Is Free still enough?

Stay on Crewix Free if:

- You run one host and need at most three crew agents.
- You want local storage and 1:1 chat only.
- You do not need multi-agent meetings or a cluster dashboard.

Move to Crewix Pro when any of these is true:

- You need more than three crew agents on the same host.
- You want agents on several machines to collaborate on your LAN.
- You need multi-agent meetings or a single cluster view.
- You want an optional shared AgentNAS.
- You plan to adopt Brainix 5-layer memory later.

## How to upgrade

1. Email **helpdesk@testatt.net** with subject **`Crewix Pro waitlist`** (or `Crewix Pro enquiry`) and tell us your company, host count, required agent count, use case and whether you need shared AgentNAS.
2. Receive the Pro package (binary + private module) and the offline license file bound to each machine's `machine_id`.
3. Install the Pro dashboard package; existing Free agents and data remain.
4. Verify with your normal checks (`crewix-doctor`, `crewix-uniform check`).

> If a Pro host is downgraded to Free while slots 4–7 contain agents, the extra agents are **frozen, not deleted**; data is preserved and no new agents can be created until a slot is freed or Pro is restored.

## Contact

- **Sales / Pro enquiries:** helpdesk@testatt.net
- **Company website:** https://www.testatt.net
- **Technical specification:** [TECHNICAL_SPEC.md](TECHNICAL_SPEC.md)
- **Installation guide:** [INSTALLATION_GUIDE.md](INSTALLATION_GUIDE.md)

*Crewix Free 1.0.0-rc319 · Apache License 2.0.*
