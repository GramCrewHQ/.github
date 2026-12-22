<p align="center">
  <img src="https://raw.githubusercontent.com/GramCrewHQ/.github/main/profile/banner.png" alt="GramCrew: Connect all your Telegram accounts to your own AI, safely" width="100%" />
</p>

<h1 align="center">GramCrew</h1>
<p align="center">
  <strong>Connect all your Telegram accounts to your own AI, safely.</strong><br />
  Local-first multi-account Telegram MCP gateway with flexible sync rules, read-receipt protection, draft-first replies, and full audit logs. Works with Claude, ChatGPT, Grok Bot, Gemini, Muse, OpenClaw, and any MCP-compatible AI.
</p>

<p align="center">
  <a href="https://github.com/GramCrewHQ/telegram-mcp"><img src="https://img.shields.io/badge/Open_Source-telegram--mcp-0B4A3D?style=flat-square&logo=github" alt="telegram-mcp" /></a>
  <a href="https://gramcrew.com"><img src="https://img.shields.io/badge/Website-gramcrew.com-1A5E4B?style=flat-square" alt="Website" /></a>
  <a href="https://t.me/GramCrewHQ"><img src="https://img.shields.io/badge/Telegram-%40GramCrewHQ-3390EC?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Channel" /></a>
  <a href="https://x.com/GramCrewHQ"><img src="https://img.shields.io/badge/X-%40GramCrewHQ-0D1C17?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
</p>

---

## Live repository

### [`GramCrewHQ/telegram-mcp`](https://github.com/GramCrewHQ/telegram-mcp) (Apache-2.0)

Our auditable open-source Go core and standalone CLI for connecting Telegram accounts to AI tools locally:

- **Native multi-account support**: connect work, personal, and support accounts side by side with isolated OS keychain encryption and per-account rules.
- **Flexible sync rules engine**: sync All DMs, All Groups, or specific Telegram Folders, with per-chat and batch exclusions where **Exclude always wins**.
- **Cross-account safety guards**: when multiple accounts share the same group, AI calls must target the right account explicitly so replies never go out from the wrong profile.
- **Safe by default**: zero unread-badge damage when reading, draft-first outbound replies, and a local audit log of every AI request.
- **Runs anywhere**: standalone CLI binary, Docker image (`ghcr.io/gramcrewhq/telegram-mcp`), or bundled inside the free GramCrew desktop app with automatic shared-daemon detection.

## Two ways to use GramCrew

| Mode | Best for | Status |
| --- | --- | --- |
| **Free Desktop App + Open-Source CLI** | Zero-setup QR sign-in, visual multi-account sync rules, 14 languages (including Arabic RTL), and built-in `gramcrew` CLI | **Available now** ([gramcrew.com](https://gramcrew.com) · [`telegram-mcp`](https://github.com/GramCrewHQ/telegram-mcp)) |
| **Cloud Always-On** | Phone, web, and 24/7 access when your laptop is off | **Coming soon** ([Early Access on `@GramCrewHQ`](https://t.me/GramCrewHQ)) |

## Links & Contact

- Website & Guides: [gramcrew.com](https://gramcrew.com)
- Open-Source Core: [github.com/GramCrewHQ/telegram-mcp](https://github.com/GramCrewHQ/telegram-mcp)
- Updates & Help: [t.me/GramCrewHQ](https://t.me/GramCrewHQ)
- Follow on X: [x.com/GramCrewHQ](https://x.com/GramCrewHQ)
- General Inquiries: [hello@gramcrew.com](mailto:hello@gramcrew.com)
- Security Disclosures: [security@gramcrew.com](mailto:security@gramcrew.com)

---

<sub>Independent Telegram AI connector and MCP gateway. Not affiliated with, endorsed by, or officially connected to Telegram, Anthropic, or OpenAI.</sub>
