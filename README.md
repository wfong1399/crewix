# Crewix

**A self-hosted multi-agent system. Run multiple AI assistants on your own machine.**

[![Release](https://img.shields.io/github/v/release/wfong1399/crewix?style=flat-square)](https://github.com/wfong1399/crewix/releases)
[![Downloads](https://img.shields.io/github/downloads/wfong1399/crewix/total?style=flat-square)](https://github.com/wfong1399/crewix/releases)
[![License](https://img.shields.io/github/license/wfong1399/crewix?style=flat-square)](LICENSE)
[![Issues](https://img.shields.io/github/issues/wfong1399/crewix?style=flat-square)](https://github.com/wfong1399/crewix/issues)
[![Discussions](https://img.shields.io/github/discussions/wfong1399/crewix?style=flat-square)](https://github.com/wfong1399/crewix/discussions)

[**↓ Download full ISO (3.6 GB) — fresh install**](https://downloads.crewix.dev/crewix-installer-1.0.0-rc323.iso) · [**↑ Upgrade .run (10.5 MB) — existing install**](https://github.com/wfong1399/crewix/releases/download/v1.0.0-rc323/crewix-upgrade-1.0.0-rc323.run) · [Architecture](#architecture) · [Agent User Guide PDF](docs/agent_user_guide_20261220/crewix_agent_user_guide_stage2_en_20261220.pdf)

⭐ **If Crewix is useful, star the repo — it helps other self-hosters find it.**

> **Repository scope:** this is the **release and documentation repository** for Crewix Free (installers, checksums, release notes and docs). Source code is not published here. For source or licensing questions, contact **helpdesk@testatt.net**.

**Verified release:** rc319 cold install `rc=0` · `crewix-doctor` PASS 28 / 0 FAIL · SHA256SUMS published · Apache-2.0

**One-line upgrade (Ubuntu, existing install):**

```bash
curl -fsSL https://downloads.crewix.dev/install.sh | sudo sh
```

Crewix runs on your own host (Linux / Ubuntu VM): one supervisor plus up to three crew agents, each with five local ports (message, ack, app, scheduler, watch). All data stays on your machine, with no third-party cloud dependency. Built for people who want to self-host personal assistants, automate workflows, and collaborate across machines with local or cloud LLMs (such as DeepSeek).

Checksums: https://downloads.crewix.dev/SHA256SUMS · Prefer manual download? See [Download](#download).

---

## Highlights

- **Self-hosted and self-owned**: the whole system runs on your machine; your data never leaves it. Local LLM APIs are supported.
- **Multi-agent coordination**: one supervisor plus up to 3 crew agents; machines can talk to each other over the A2A protocol.
- **Three memory layers**: conversation stream, distillation, and mid-term memory; Brainix can extend this to five layers.
- **Multi-channel**: Telegram, WeCom (Enterprise WeChat), and WeChat are supported.
- **One-step single-host install**: fresh install from ISO, or in-place upgrade with the `.run` package.

## Why Crewix

- **Own your stack:** runs on your own Linux host; memory and data stay local; local or cloud LLM endpoints.
- **Small team, clear roles:** one supervisor coordinates up to three crew agents; each agent has its own identity, memory and five local ports.
- **Private by design:** per-agent credential isolation; no hardcoded secrets; local-first storage.
- **Install once, operate simply:** guided three-page setup, one Dashboard, `crewix-doctor` health checks.
- **Grow when ready:** Free is single-host; Pro adds more agents and LAN multi-host; Brainix adds 5-layer memory on a GPU host.

Read [Why Crewix Pro](docs/WHY_CREWIX_PRO.md) for the upgrade paths and [Technical specification](docs/TECHNICAL_SPEC.md) for the architecture details.

## Demo

🎬 **[Watch the 30-second demo (MP4)](https://downloads.crewix.dev/assets/crewix-demo-30s.mp4)**

[![Crewix 30-second demo](docs/demo/crewix-demo-30s-poster.jpg)](https://downloads.crewix.dev/assets/crewix-demo-30s.mp4)

![Crewix quick demo](docs/demo/10_demo_preview.gif)

![Crewix dashboard](docs/demo/05_dashboard.png)

## Architecture

![Crewix architecture](docs/architecture.svg)

```
        ┌─────────────────────────┐
        │        supervisor       │   coordination / scheduling / monitoring
        └───────────┬─────────────┘
        ┌────────────┼─────────────┐
   ┌────┴───┐  ┌─────┴───┐  ┌──────┴────┐
   │ agent A│  │ agent B │  │ agent C   │   up to 3 agents
   └────────┘  └─────────┘  └───────────┘
   Each agent: 5 local ports (msg / ack / app / sched / watch)
```

Cross-machine collaboration uses the A2A (Agent-to-Agent) protocol. Each agent is bound to one communication channel and one LLM provider.

## Download

| Item | Use | Source | Size | SHA256 |
|---|---|---|---|---|
| Full installer ISO | **Fresh install** (recommended) | https://downloads.crewix.dev/crewix-installer-1.0.0-rc323.iso | 3,584,067,584 B | `1a19080ce0b6b424e785e5430463926651483280aa8e04c1293a6a31d23c7228` |
| Upgrade `.run` | **Existing installation** only | [GitHub Release v1.0.0-rc323](https://github.com/wfong1399/crewix/releases/download/v1.0.0-rc323/crewix-upgrade-1.0.0-rc323.run) | 10,607,193 B | `cd00a1b2836849fead42ba67fbaece5116b30aadf8cab3bfd089a8ebb3ee4077` |
| Prebuilt VM image (qcow2) | Import into Proxmox / KVM / libvirt; boots to the setup wizard | https://downloads.crewix.dev/crewix-free-1.0.0-rc319.qcow2 | 3,320,578,048 B | `f6f458e1b3f2868dc797400c052284efad2ac5c8cea1d10c04645172ae7f308d` |
| Checksums | Verify before install | https://downloads.crewix.dev/SHA256SUMS | — | — |

```bash
# Verify before installing
sha256sum -c --ignore-missing SHA256SUMS
```

The ISO is larger than 2 GB, so it is hosted on the R2 download mirror (downloads.crewix.dev). GitHub hosts the smaller upgrade package and checksums. The `.run` file upgrades an existing Crewix host; fresh machines should start from the ISO or the prebuilt VM image. See the [Prebuilt VM image guide](docs/PREBUILT_VM.md) for import steps.

## Quick start

**Fresh machine (ISO, about 5 minutes after boot):**

1. Boot from the ISO and open the setup wizard: `http://<host-ip>:8080/`
2. Page 1: OS settings — set the root password and SSH toggle, then Save and Confirm
3. Page 2: Crewix settings — enter your name and Dashboard password
4. Page 3: Agent settings — create the first agent (must be `supervisor`): name, role, LLM provider, and channel
5. Wait for installation to finish, then open the Dashboard: `http://<host-ip>:24080/`
6. Use **+ New Agent** to add agents (Free edition supports up to 3 crew agents); each Telegram agent needs its own bot token

**Existing installation (`.run`):**

```bash
sudo sh crewix-upgrade-1.0.0-rc323.run
```

**Requirements:** Linux / Ubuntu VM, 4 CPU / 4 GB RAM recommended; internet access (LLM API and messaging channels); an OpenAI-compatible model API key.

See [docs/QUICKSTART.md](docs/QUICKSTART.md) for the detailed checklist.

## Free vs Pro

| Feature | Free | Pro |
|---|---|---|
| Single-host deployment | Yes | Yes |
| Agents per host | 1 supervisor + up to 3 crew agents | More agents / multi-host options |
| Local LLM and cloud API | Yes | Yes |
| Telegram / WeCom / WeChat | Yes | Yes |
| Memory layers | 3 layers | Extends to 5 layers with Brainix |
| Multi-host cluster | — | Available on request |

For Pro or licensing enquiries: helpdesk@testatt.net

## FAQ

**What do I need to run Crewix?** A Linux / Ubuntu VM with 4 CPU / 4 GB RAM recommended, internet access, and an OpenAI-compatible API key.

**Which file should I download?** Use the full ISO for a fresh machine. Use the `.run` package only to upgrade an existing Crewix installation.

**Can I use a local LLM?** Yes. Crewix supports local LLM endpoints as well as cloud OpenAI-compatible APIs.

**Does my data leave the machine?** The system runs on your host and keeps its data there. Model calls follow the provider you configure.

**Is source code included in this repository?** This repository is the release and documentation site for Crewix Free; it hosts installers, checksums and docs. For source or licensing questions, contact helpdesk@testatt.net.

**Where do I get help?** Contact technical support at helpdesk@testatt.net — see the [FAQ](docs/FAQ.md) for common questions.

## License

This project is licensed under the **Apache License 2.0**; see [LICENSE](LICENSE). Crewix Free is the single-host edition: one supervisor plus up to three crew agents. For multi-host / Pro features, contact Crewix.

## Links

- Company website: https://www.testatt.net
- Technical support: helpdesk@testatt.net
- Download portal: https://downloads.crewix.dev/
- GitHub Releases: https://github.com/wfong1399/crewix/releases
- Prebuilt VM image: [docs/PREBUILT_VM.md](docs/PREBUILT_VM.md)
- Documentation: [Illustrated installation guide](docs/INSTALLATION_GUIDE.md) · [Technical specification](docs/TECHNICAL_SPEC.md) · [Why Crewix Pro](docs/WHY_CREWIX_PRO.md) · [Quick start](docs/QUICKSTART.md) · [FAQ](docs/FAQ.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Support and security: [SUPPORT.md](SUPPORT.md) · [SECURITY.md](SECURITY.md)
- Issues: https://github.com/wfong1399/crewix/issues · Discussions: https://github.com/wfong1399/crewix/discussions
