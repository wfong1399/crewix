# Crewix FAQ

## Installation

**Which download should I choose?**
For a fresh machine use the full installer ISO. For an existing Crewix installation use the `.run` upgrade package.

**What are the minimum requirements?**
A Linux / Ubuntu VM with 4 CPU and 4 GB RAM recommended; internet access for the LLM API and messaging channels; an OpenAI-compatible API key.

**How do I verify the download?**
Run `sha256sum -c --ignore-missing SHA256SUMS` and check that every line reports `OK`.

**How do I check the installation after setup?**
Run `crewix-doctor --quiet`; expected result is `PASS` with zero FAIL lines.

## LLM and channels

**Can I use a local LLM?**
Yes. Configure a local OpenAI-compatible endpoint such as the one provided in the setup wizard, or use a cloud API.

**Which messaging channels are supported?**
Telegram, WeCom (Enterprise WeChat) and WeChat are supported. Each Telegram agent needs its own bot token.

## Agents and limits

**How many agents can I create in Free?**
One supervisor plus up to three crew agents (four agents total).

**Can I run Crewix on more than one machine?**
Crewix Free is the single-host edition. For multi-host and Pro options, contact helpdesk@testatt.net.

## Repository and licensing

**Does this repository contain source code?**
This repository is the release and documentation site for Crewix Free; it hosts installers, checksums and documentation. For source or licensing questions, contact helpdesk@testatt.net.

**What license applies?**
The repository contents are under the Apache License 2.0; see LICENSE.

## Support

Contact technical support at **helpdesk@testatt.net** and include your Crewix version, OS/VM details, steps to reproduce and any error text or screenshots.
