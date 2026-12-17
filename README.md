# Crewix Free

**Version: 1.0.0-rc319**

Crewix Free is the standalone single-host edition: one supervisor + up to 3 crew agents (4 agents total), each agent with 5 local ports (msg/ack/app/sched/watch).

## Download

| Artifact | Where | Size | SHA256 |
|---|---|---|---|
| Full installer ISO | https://downloads.crewix.dev/crewix-installer-1.0.0-rc319.iso | 3,584,067,584 bytes | `1a19080ce0b6b424e785e5430463926651483280aa8e04c1293a6a31d23c7228` |
| Upgrade / slim install `.run` | GitHub Release assets (`v1.0.0-rc319`) | 10,521,741 bytes | `520b7251d0caf47fdbe8e4f8a37a328b04e6bef03f49ff1953be22cab4c084fc` |
| Checksums | https://downloads.crewix.dev/SHA256SUMS and release `SHA256SUMS_rc319_github_public` |  |  |

ISO > 2 GB, so it is hosted on the R2 download mirror (`downloads.crewix.dev`); GitHub hosts the smaller `.run` package and checksums.

Verify before installing:

```bash
sha256sum -c SHA256SUMS
```

## Install (ISO, recommended for a clean machine)

1. Boot the machine/VM from the ISO and open the setup wizard: `http://<host-ip>:8080/`
2. Page 1 — OS setting: set root password, SSH ON/OFF, Save and Confirm
3. Page 2 — Crewix setting: your name and dashboard password
4. Page 3 — Agent setting: first agent (must be `supervisor`) — name, role/about, LLM provider/model/API key, communication channel
5. Wait for installer to finish (running log window), then open the Dashboard: `http://<host-ip>:24080/`
6. Add more agents with **+ New Agent** (max 3 crew agents in Free); each Telegram agent needs its own bot token.

## Requirements

- Linux host / VM (Ubuntu-based autoinstall ISO), 4 CPU / 4 GB RAM recommended
- Internet access for LLM API and channel (Telegram/WeCom/WeChat as configured)
- Model API key (any OpenAI-compatible endpoint supported by the wizard)

## First contact

On first contact the supervisor asks whether you want optional capabilities installed: OCR, STT (speech-to-text), TTS (text-to-speech). These are optional; the supervisor installs them system-wide for all local agents after you confirm.

## License / usage

Crewix Free is provided for evaluation and standalone use. For multi-machine / Pro features contact Crewix.

Downloads: https://downloads.crewix.dev/
