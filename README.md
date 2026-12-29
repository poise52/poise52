# Egor / poise52

**Backend & Systems Developer**

Building software at the intersection of systems programming, networking, developer tooling, and desktop applications.

I enjoy working close to the system: understanding protocols, optimizing performance, designing reliable services, and building tools that solve real problems.

[Portfolio](https://amaecp.xyz/#about) · [Telegram](https://t.me/equipoise1) · [Email](mailto:equipoise52@gmail.com)

### GitHub Stats

<div align="center">

  <picture>
  <source media="(prefers-color-scheme: white)" srcset="https://github-readme-stats-fast.vercel.app/api?username=poise52&show_icons=true&theme=radical">
  <img alt="GitHub stats" src="https://github-readme-stats-fast.vercel.app/api?username=poise52&show_icons=true&theme=default">
</picture>
<br><br>
<picture>
  <source media="(prefers-color-scheme: white)" srcset="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=poise52&theme=radical">
  <img alt="Top Langs" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=poise52&theme=default">
</picture>

  <br><br>
  
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=poise52&theme=white&hide_border=true" alt="streak" />

</div>
<br>
<details>
<summary>☕ <b>Support My Open-Source Work</b></summary>

If you find my projects useful, you can support their development.

<a href="https://app.lava.top/553174570?tabId=donate"><img src="support-lava.svg" alt="Support on Lava.top" height="36"></a>

### 💳 CloudTips

[![CloudTips](https://img.shields.io/badge/CloudTips-Donate-4B70E2?style=for-the-badge)](https://pay.cloudtips.ru/p/e961c0fa)

Thank you for supporting independent open-source development.

</details>

---

## Featured Projects

### [SpotyGo](https://github.com/poise52/SpotyGo)
**A lightweight, music-only Spotify desktop client written in Go.**

A pure-Go, zero-CGO client with a small memory footprint and no podcasts or promo clutter.

- Spotify Web API with OAuth 2.0 PKCE
- Lossless playback through Spotify Soloist
- Jam support with live queue sync
- `⌘K` / `Ctrl+K` command palette, English and Russian UI
- macOS, Windows, and Linux

**Tech:** Go, Wails v3, Nuxt 4, shadcn-vue

### [USBview HS](https://github.com/poise52/USBview-HS)
**A native USB inspector and device manager for macOS.**

Explore the USB topology, inspect devices and hubs, and reconnect unresponsive USB devices without physically unplugging them.

- Native macOS interface and menu bar integration
- USB device tree and port diagnostics
- Device and hub reset capabilities
- Command-line tooling

**Tech:** Swift, SwiftUI, Haskell, IOKit

### [Readio](https://github.com/poise52/readio)
**A cross-platform ebook reader with text-to-speech.**

Read EPUB, FB2, and TXT books, generate speech, and listen offline.

- Text-to-speech with multiple providers
- Offline audio caching and playback
- Bookmarks and reading progress
- Windows and macOS support

**Tech:** Rust, Tauri, TypeScript, SQLite

### [virm](https://github.com/poise52/virm)
**An experimental networking core written in Zig.**

Exploring low-level network I/O, memory management, and event-driven architectures.

- Buffer pools and bounded queues
- TCP connection lifecycle management
- kqueue-based TCP relay
- Low-level networking experiments

**Tech:** Zig, TCP/IP, kqueue

### [amae](https://github.com/poise52/amae)
**A JavaScript package manager written in Rust.**

A content-addressable package manager designed to avoid redundant files and speed up dependency installation.

- Global content-addressable storage
- Hard-linked dependencies
- Workspace and lockfile support
- Embedded scripting with Lua and JavaScript/TypeScript
- Cross-platform native binaries

**Tech:** Rust, Tokio, V8

---

## Open Source Contributions

I contribute to [MHSanaei/3x-ui](https://github.com/MHSanaei/3x-ui), an open-source proxy and server management panel, and [quill](https://github.com/shinycake/quill), a Telegram desktop client written in Rust.

### [Native TUIC v5 Server — PR #6577](https://github.com/MHSanaei/3x-ui/pull/6577)
**Merged · October 2026**

Implemented a native, in-process TUIC v5 server in Go, replacing the external Rust sidecar.

- Integrated TCP and UDP traffic with Xray routing
- Added per-client traffic accounting and quota enforcement
- Implemented hot client updates without restarting the listener
- Eliminated the need for an external TUIC server binary

### [Discord Notification Service — PR #6486](https://github.com/MHSanaei/3x-ui/pull/6486)
**Merged · September 2026**

Implemented native Discord notifications using the Discord REST API and the existing event bus.

- System health and network connectivity alerts
- Xray crash and security event notifications
- Rate limiting and credential protection
- Dedicated settings interface and automated tests

### More merged pull requests

| Project | Pull request | Change |
| --- | --- | --- |
| 3x-ui | [#6875](https://github.com/MHSanaei/3x-ui/pull/6875) | Preserved TUIC client identity for Xray user-based routing |
| 3x-ui | [#6723](https://github.com/MHSanaei/3x-ui/pull/6723) | Fixed TUIC client speed display and certificate button layout |
| 3x-ui | [#6513](https://github.com/MHSanaei/3x-ui/pull/6513) | Documented the Discord bot in READMEs, guides, and locales |
| 3x-ui | [#6511](https://github.com/MHSanaei/3x-ui/pull/6511) | Documented TUIC v5 in READMEs, guides, and protocol references |
| quill | [#1546](https://github.com/shinycake/quill/pull/1546) | Fixed Telegram mini apps rendering as a blank screen |
| quill | [#1541](https://github.com/shinycake/quill/pull/1541) | Kept queued mini app commands across the initial shell navigation |

---

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Go, Rust, Python, FastAPI, Node.js |
| Systems | Zig, Haskell, Linux, macOS |
| Networking | TCP/IP, UDP, QUIC, SOCKS5, Xray |
| Frontend | TypeScript, JavaScript, Vue, Nuxt, shadcn-vue, React, SwiftUI |
| Desktop | Wails, Tauri, SwiftUI |
| Infrastructure | Docker, Nginx, Git, CI/CD |
| Databases | PostgreSQL, SQLite |

---

## What I'm Interested In

- Network protocols and high-performance networking
- Systems programming and low-level optimization
- Developer tools and package management
- Reliable backend architecture
- Open-source collaboration

I prefer building things that are practical, maintainable, and technically interesting.

---

## Connect

- **Website:** [amaecp.xyz](https://amaecp.xyz/#about)
- **GitHub:** [@poise52](https://github.com/poise52)
- **Telegram:** [@equipoise1](https://t.me/equipoise1)
- **Email:** [equipoise52@gmail.com](mailto:equipoise52@gmail.com)


<details>
<summary>☕ <b>Support My Open-Source Work</b></summary>

If you find my projects useful, you can support their development.

<a href="https://app.lava.top/553174570?tabId=donate"><img src="support-lava.svg" alt="Support on Lava.top" height="36"></a>

### 💳 CloudTips

[![CloudTips](https://img.shields.io/badge/CloudTips-Donate-4B70E2?style=for-the-badge)](https://pay.cloudtips.ru/p/e961c0fa)


Thank you for supporting independent open-source development.

</details>
