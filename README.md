# Hossein

I build Windows desktop tools, Linux networking utilities, and Python automation. My public projects cover per-app WireGuard routing, cloud server management, and Persian-language media processing.

## Selected projects

### RouteDesk · Windows desktop and release engineering

A C#/.NET desktop app that lets users choose which Windows applications send traffic through WireGuard. It includes an offline installer that bundles the connection prerequisites and detects compatible installations. GitHub Actions builds x64, ARM64, and x86 packages and verifies offline installation on a disconnected Windows x64 runner.

[Repository](https://github.com/hosseinpv1379/RouteDesk) · [Offline installation test](https://github.com/hosseinpv1379/RouteDesk/actions/runs/48357301719)

### ServerManagerBot · Cloud automation

A Python Telegram bot for managing servers across multiple Hetzner Cloud accounts. It uses the official Hetzner Cloud SDK for server lifecycle operations and SSH key management, with access restricted to configured Telegram administrators.

[Repository](https://github.com/hosseinpv1379/ServerManagerBot)

### Persian subtitle and dubbing bot · Media processing

A Telegram bot that generates Persian subtitles and dubbed audio for YouTube videos. It reports job progress in chat and provides a web player with selectable subtitles and a separate SRT download. The repository includes Docker Compose setup.

[Repository](https://github.com/hosseinpv1379/yt)

### virtlink · Linux networking

A Linux tunnel management utility with an interactive shell setup for creating, configuring, and running GRE, IPIP, and WireGuard tunnels as services.

[Repository and releases](https://github.com/hosseinpv1379/virtlink)

## Technical skills

- **Languages** — C#, Python, PowerShell, Bash
- **Platforms and tooling** — .NET, Windows, Linux, Docker Compose, GitHub Actions, Inno Setup
- **Networking and integration** — WireGuard, Linux tunnels, Telegram Bot API, Hetzner Cloud SDK
