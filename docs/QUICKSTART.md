# Crewix Quick Start

For a step-by-step version with screenshots, see the [Illustrated installation guide](INSTALLATION_GUIDE.md).

## 1. Verify the download

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

Expected: the checksum line for `crewix-installer-1.0.0-rc319.iso` reports `OK`.

## 2. Fresh install from ISO

1. Create a Linux VM (4 CPU, 4 GB RAM recommended, 40 GB disk) or use a physical machine.
2. Boot from `crewix-installer-1.0.0-rc319.iso`.
3. Open `http://<host-ip>:8080/` and complete Page 1 (OS setup), Page 2 (Crewix account) and Page 3 (first agent).
   - The first agent must be the `supervisor`.
   - Choose an LLM provider, enter its API key, and test the model before saving.
   - For Telegram, use a bot token from BotFather and set the allowed user ID.
4. Wait for the installer to finish; the final log should report `installer rc=0`.
5. Open the Dashboard at `http://<host-ip>:24080/`.

## 3. Add a second agent

Use **+ New Agent** in the Dashboard. The second agent is a `crew` role and gets the next slot and port range automatically.

## 4. Optional capabilities

On first contact the supervisor asks whether to install OCR, STT (speech-to-text) and TTS (text-to-speech). These are system-wide tools shared by all local agents on the host.

## 5. Upgrade an existing installation

One-line upgrade (downloads the pinned `.run`, verifies its SHA256, then runs it):

```bash
curl -fsSL https://downloads.crewix.dev/install.sh | sudo sh
```

Manual upgrade:

```bash
sudo sh crewix-upgrade-1.0.0-rc319.run
```

The `.run` package is an in-place upgrade for an existing Crewix host; it is not a fresh install. Fresh machines should start from the ISO.

## 6. Verify health

```bash
crewix-doctor --quiet
```

Expected: `PASS` with zero FAIL lines.

## Getting help

- FAQ: [FAQ.md](FAQ.md)
- Technical support: helpdesk@testatt.net
- Company website: https://www.testatt.net
