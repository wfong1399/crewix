# Crewix Free — Illustrated Installation Guide

**Version:** 1.0.0-rc319  
**Applies to:** Crewix Free (single-host edition)  
**Last updated:** 2026-12-18

This guide walks through a fresh installation of Crewix Free from the full installer ISO, from download to first chat. It also covers the upgrade path for an existing Crewix host and the checks to run before you call it done.

> **Which file do I need?** Use the **full installer ISO** for a fresh machine, or import the **prebuilt VM image (qcow2)** if you prefer not to run the installer. Use **`.run` or `install.sh`** only to upgrade a machine that already runs Crewix. `.run` is not a fresh installer.

![Crewix Free fresh install flow](demo/install-flow.svg)

## 1. Before you start

| Item | Requirement |
|---|---|
| Machine | Linux / Ubuntu VM or physical machine, x86_64 |
| Resources | 4 CPU, 4 GB RAM, 40 GB disk recommended |
| Installer | `crewix-installer-1.0.0-rc319.iso` (3.58 GB) |
| Browser | Any modern browser for the setup wizard and Dashboard |
| LLM | An OpenAI-compatible API key (local endpoint or cloud provider) |
| Optional | Telegram / WeCom / WeChat credentials, if you want a messaging channel during setup |

Allow about 15–25 minutes in total for download and VM setup; the wizard itself takes about 5 minutes once the host has booted.

## 2. Download and verify

Download the ISO and the checksum file from the download portal:

```bash
curl -LO https://downloads.crewix.dev/crewix-installer-1.0.0-rc319.iso
curl -LO https://downloads.crewix.dev/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

Expected output:

```text
crewix-installer-1.0.0-rc319.iso: OK
```

The ISO SHA256 is:

```text
1a19080ce0b6b424e785e5430463926651483280aa8e04c1293a6a31d23c7228
```

If the checksum does not match, delete the file and download it again. Do not boot a mismatched image.

### Option B — Prebuilt VM image (qcow2)

If you prefer a ready-boot disk, download `crewix-free-1.0.0-rc319.qcow2` from https://downloads.crewix.dev/ and import it as a 4 vCPU / 4 GB RAM VM disk. It boots to the same setup wizard at `http://<host-ip>:8080/`. See [PREBUILT_VM.md](PREBUILT_VM.md) for Proxmox, QEMU/KVM and libvirt import steps.

## 3. Create the VM and boot from the ISO

1. Create a new VM (or prepare a physical machine) with **4 vCPU**, **4 GB RAM** and **40 GB disk**.
2. Attach `crewix-installer-1.0.0-rc319.iso` as the boot image.
3. Boot the machine. The installer starts in a text console, runs its base setup, and prints the address to open.
4. From your browser, open:

```text
http://<host-ip>:8080/
```

Replace `<host-ip>` with the address shown on the machine console.

## 4. Complete the setup wizard

The rc319 first-run wizard has three pages. Each page saves when you press its button, so a dropped connection does not lose the earlier pages.

![Setup wizard pages](demo/wizard-pages.svg)

### Page 1 — OS settings

- Set the **root password** for the host.
- Choose whether to enable **SSH** access (leave it off if you do not need a shell).
- Press **Save & Confirm**.

Keep the root password somewhere safe; it is not shown again.

### Page 2 — Crewix settings

- Enter **your name** (the owner name shown in Crewix).
- Set the **Dashboard password**.
- Continue to the next page.

### Page 3 — Agent settings

The first agent you build is the **supervisor** (slot 0). It coordinates the other agents on this host.

1. Enter the agent **name** and choose a **job title** (preset list, or **Others**).
2. Under **LLM**, select the provider, enter the **provider URL** and **API key**, then:
   - press **Load Model** and choose a model;
   - press **Save and Test**. Do not continue until the test passes.
3. Under **Communication channel**, choose the channel you want to connect and fill its required key fields (for example a Telegram bot token and allowed user ID).
4. Press **Build Agent**. An installer log window opens and shows progress.

Wait until the installer finishes with **`rc=0`**. Keep the browser tab open until it completes.

> The first agent is the supervisor and starts on slot 0. Free supports one supervisor plus up to **three crew agents** (four agents total).

## 5. Open the Dashboard

When installation finishes, open:

```text
http://<host-ip>:24080/
```

![Crewix Free Dashboard](demo/05_dashboard.png)

You should see the **Chat** view with your supervisor listed. Send a short message such as `Hello` and confirm the agent replies.

The Dashboard has two areas:

- **Chat** — talk to an agent 1:1
- **Agent Setting** — view and manage agent settings

## 6. Add crew agents (optional)

1. Click **+ New Agent** in the Dashboard.
2. Enter the agent name and job title.
3. Configure its LLM and channel.
4. Build the agent.

Limits in Crewix Free:

- **1 supervisor + up to 3 crew agents** (slots 0–3)
- Each Telegram agent needs **its own bot token**; credentials are not shared between agents
- Every agent is bound to one LLM provider and one messaging channel

See the [Dashboard screenshot with a crew agent](demo/06_dashboard_friday.png) for an example with a second agent.

## 7. Verify the installation

Run the health check on the host:

```bash
crewix-doctor
```

On a verified rc319 cold install the expected result is **PASS 28 / 0 FAIL / 5 n/a**. In particular there must be **zero FAIL** lines.

Useful checks:

```bash
crewix-doctor
sudo crewix-uniform check
```

A failed check should include the exact command, output and your rc319 version when you contact support.

## 8. Optional capabilities

On first contact the supervisor can offer to install optional local capabilities:

- **OCR** — reads text from images
- **STT** — speech to text
- **TTS** — text to speech

These are installed system-wide by the supervisor so all local agents on the host can use them. You can decline and continue with the core setup.

## 9. Upgrading an existing installation

If the machine already runs Crewix, upgrade it with the pinned `.run` package. **Do not use this on a fresh machine.**

One-line upgrade (downloads the package, verifies size and SHA256, then runs it):

```bash
curl -fsSL https://downloads.crewix.dev/install.sh | sudo sh
```

Manual upgrade:

```bash
curl -LO https://github.com/wfong1399/crewix/releases/download/v1.0.0-rc319/crewix-upgrade-1.0.0-rc319.run
curl -LO https://downloads.crewix.dev/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
sudo sh crewix-upgrade-1.0.0-rc319.run
```

Expected `.run` SHA256:

```text
520b7251d0caf47fdbe8e4f8a37a328b04e6bef03f49ff1953be22cab4c084fc
```

The upgrade pack backs up the product configuration before applying changes and rolls back automatically if a step fails. A fresh machine must start from the ISO instead.

## 10. Troubleshooting

| Symptom | What to check |
|---|---|
| Cannot open `http://<host-ip>:8080/` | Confirm the VM has finished booting and is on the same network; check the address printed on the console |
| `SHA256 MISMATCH` | Delete the download and fetch it again; never run a mismatched file |
| LLM test fails on Page 3 | Check provider URL, API key, model name and outbound network access |
| Telegram agent does not reply | Confirm the bot token, allowed user ID and that no other process is polling the same bot token |
| `number of agent is more than limit` | Free allows 1 supervisor + 3 crew agents; remove an unused agent or contact us about Pro |
| Installer does not reach `rc=0` | Keep the installer log; check the last 30–50 lines for the failing step |
| Dashboard page loads but chat fails | Run `crewix-doctor` on the host and capture the failing check |

When contacting support, include:

- Crewix version (`1.0.0-rc319`)
- Host OS / VM details and install method (ISO or `.run`)
- The exact steps you took
- The exact error text or log excerpt, with secrets masked
- A screenshot if useful

## 11. Security checklist

- Change any temporary passwords immediately; keep root and Dashboard passwords private.
- Do not share API keys or bot tokens; mask them before sending logs.
- Keep the host firewall closed to the public internet; expose only the ports you actually need.
- The scheduler and watchdog ports bind to localhost only; keep them local.
- Take a VM snapshot or backup before upgrades.

## Support and links

- **Technical support:** helpdesk@testatt.net
- **Company website:** https://www.testatt.net
- **Download portal:** https://downloads.crewix.dev/
- **GitHub:** https://github.com/wfong1399/crewix
- **Quick start:** [QUICKSTART.md](QUICKSTART.md)
- **FAQ:** [FAQ.md](FAQ.md)
- **Technical specification:** [TECHNICAL_SPEC.md](TECHNICAL_SPEC.md)

*Crewix Free 1.0.0-rc319 — Apache License 2.0.*
