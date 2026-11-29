<div align="center">

# ● prism-discord
### *Discord Bot Management, Interactive Embed Studio & Automation Suite*

[![CI](https://github.com/an1zy/prism-discord/actions/workflows/build.yml/badge.svg?style=for-the-badge)](https://github.com/an1zy/prism-discord/actions/workflows/build.yml)
[![Python](https://img.shields.io/badge/python-3.9%2B-18181b.svg?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-win_|_linux_|_mac-18181b.svg?style=for-the-badge)](#)
[![Release](https://img.shields.io/badge/release-windows_x64-18181b.svg?style=for-the-badge)](https://github.com/an1zy/prism-discord/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-18181b.svg?style=for-the-badge)](LICENSE)

**English** · [Русский](README.ru.md)

<br/>

<img src="assets/logo.png" alt="prism-discord logo" width="180" />

</div>

---

Terminal studio to design Discord embeds, manage bot and webhook profiles, and run persistent interactive modules (tickets with modals and HTML transcripts, AutoMod, AI assistant, welcomer, giveaways, and role selectors).

## Features

- **Ticket Support Engine**: Deploy ticket panels with native Discord modals, auto-created private threads, staff pings, and a close button that exports a dark-themed `.html` transcript to the thread and log channel.
- **AutoMod & Moderation**: Filters invite links, message floods, excessive caps, and banned words; includes in-chat moderation commands (`!ban`, `!kick`, `!mute`, `!unmute`, `!clear`, `!warn`, `!slowmode`).
- **AI Chat Assistant**: Connects to Google Gemini, OpenAI, Groq, or OpenRouter with per-user conversation memory and channel/mention triggers.
- **Welcomer & Auto-Roles**: Sends greeting embeds and assigns starting roles when members join.
- **Interactive Components**: Persistent buttons (up to 5 per row), select menus (up to 25 options), and timed giveaways persisted in `components.json`.
- **Background & Tray Mode**: Minimize the bot listener to the Windows system tray (`--tray`) for continuous operation.

## Quick Start

### Standalone Executable (Windows)

Download `prism_windows_x64.exe` from [Releases](https://github.com/an1zy/prism-discord/releases) and launch it directly.

### Run from Source

```bash
git clone https://github.com/an1zy/prism-discord.git
cd prism-discord
pip install -r requirements.txt
python prism.py
```

## CLI Usage

```bash
# Run 24/7 listener in console
python prism.py --listen --bot "MyBot"

# Run listener minimized to Windows system tray
python prism.py --listen --bot "MyBot" --tray

# Preview or list embed presets
python prism.py --preview rules
python prism.py --list

# Dispatch a preset via webhook
python prism.py --send announcement --webhook "https://discord.com/api/webhooks/..."
```

## Build from Source

```bash
python build_exe.py
```

The standalone binary is written to `dist/prism_windows_x64.exe`.
