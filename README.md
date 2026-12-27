<p align="center"><img src="agent/PhoneBox.Agent/phonebox.ico" width="72" alt="PhoneBox icon"></p>

<h1 align="center">PhoneBox</h1>

<p align="center"><b>Turn an old Android phone into a desk panel for your computer.</b><br>
PC stats, AI coding sessions, music and touch controls over USB or Wi-Fi.<br>
Windows, Linux and macOS. No root, PhoneBox account or cloud service required.</p>

<p align="center"><img src="docs/hero-0.6.png" width="900" alt="PhoneBox on three phones showing automation, home and planner pages"><br>
<sub>Example layouts with demo data.</sub></p>

PhoneBox pairs a full-screen **Android app** with a small **desktop agent**. Build your panel in a browser-based
visual editor: **171 widgets**, **36 templates**, multiple pages and a live preview. Connect several phones with
their own layouts, or switch one phone between paired computers.

## What you can do

| Use it for | What appears on the phone |
|---|---|
| **PC monitoring** | CPU, GPU, RAM, disks, network and ping; charts, CPU and GPU details and process controls |
| **AI coding** | Claude, Codex, GitHub Copilot, Grok, Antigravity, Mistral Vibe and other quotas, reset times and burn-rate forecasts; local Claude Code, Codex, OpenCode and Cursor sessions (native and inside WSL), plus Grok, Antigravity, Pi, Gentle Shell, WorkBuddy, Vibe, Cline and Hermes sessions; GitHub reviews and CI status; a local LLM router (llama-swap) |
| **Touch controls** | App and URL shortcuts, key combinations and macros; application audio, microphone, media, OBS and system controls through Control Deck |
| **Everyday use** | Now Playing, internet radio, clocks, weather, calendars, Slack mentions, prayer times, notes, checklists, pomodoro and timers |
| **Automation** | Webhook values and notifications, MQTT, Home Assistant controls and dashboards, and rules that react to activity on the computer |

No Android phone at hand? Turn on the **browser panel** and open the panel in Safari on an iPhone or iPad, an old
tablet or any computer's browser over Wi-Fi or Tailscale, then add it to the home screen.

Tap an AI session for its model, timing and token details. Opt in to Codex, Claude Code, OpenCode, Cursor, Pi, Gentle
Shell or WorkBuddy permission prompts to answer **Allow**, **Deny** (and **Always allow** for OpenCode) from the phone,
answer Claude Code's and OpenCode's questions, or reply to Claude Code when a turn ends. Optional
CodexBar integration adds quota providers and a cost overview.

<p align="center"><img src="docs/tour-0.6.gif" width="780" alt="PhoneBox tour showing notifications, a Claude Code permission prompt and automatic page switching"><br>
<sub>A tour with demo data: notifications, permission prompts and automatic page switching.</sub></p>

## Quick start

You need an **Android 5+ phone** (Android 6 or later recommended) and a supported computer. USB uses a data cable and USB debugging; Wi-Fi pairing
works without either. Release agents include .NET, so you do not need to install the runtime.

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [`PhoneBox-win-x64.7z`](../../releases) | Run installer → launch PhoneBox |
| **Linux x64** | [PhoneBox-Linux-x64.run](../../releases) | `chmod +x` → run installer |

For **Windows 10/11 x64**, without a terminal:

1. Open the latest release and, under **Assets**, download `PhoneBox-<version>-win-x64-setup.exe`.
2. Run it. It needs no administrator rights. Leave **Start PhoneBox now** ticked at the end.
3. Double-click the PhoneBox icon next to the clock to open the settings (by default <http://127.0.0.1:8765>).

> **Windows may show a warning:** the installer is not code-signed yet, so SmartScreen may say "Windows protected your PC".
> If you downloaded it from this repository's releases page, choose **More info → Run anyway**. If Smart App Control
> blocks it, there is no such choice; keep that protection on.

The installer does not include adb, which a **USB** connection needs. **Wi-Fi** works without adb.

The installer does not install the phone app either: with the phone connected over USB, choose
**General → Install the phone app** in the settings.

> **Official downloads only:** PhoneBox is free and is published only on this repository's releases page.
> It has no other website. A copy-cat site has served a modified "PhoneBox" download that, according to a report we
> received, installs a cryptocurrency miner; if you ran an agent from anywhere else, see SECURITY.md.

> **Windows signing:** release agents are still unsigned: SignPath Foundation accepted PhoneBox and test signing works, and releases are signed once its release certificate is issued.
> SmartScreen or antivirus software may warn or block them. USB debugging should be authorized only on computers you trust.

## Connect the phone

| USB | Wi-Fi only |
|---|---|
| Enable **Developer options → USB debugging**, connect a data cable and accept the phone's authorization prompt. Use **Install the phone app** under **Settings → General → Phone connection** (shown when the phone doesn't have it). | Install the APK from the latest release. Wi-Fi is off by default: open the settings page (tray icon, or `http://127.0.0.1:8765`), turn on **General → Wi-Fi & Tailscale → Let the phone connect without the USB cable**, click **Save**, then **Restart to apply** at the top. Choose **Pair a phone over Wi-Fi**, scan the pairing QR code and confirm the matching check code. |
| Wakes and opens the panel on connection; supports app updates over adb. | No adb or developer options needed; tap the update notice on the panel to update the app over Wi-Fi. |

The phone app is not in any app store; it comes only from this repository's releases. It runs on Android 5.0 and
newer.

For automatic USB/Wi-Fi fallback, enable Wi-Fi and connect the phone over USB once.

## Make it yours

Open <http://127.0.0.1:8765> (or double-click the Windows tray icon). Under **Pages**, choose a template, drag and
resize widgets, then **Save**. Use **Live preview** to see unsaved edits with live data.
Swipe, tap the page dots or use the phone's volume keys to move between pages.

## Pages & templates

Start with Home, System, AI quotas, Sessions, Music, Planner, Automation or a Control Deck template, then adapt the
12 × 6 grid to your phone. Portrait and landscape layouts are supported. Smart Stack puts up to 12 widgets in one slot.

| Home | AI sessions |
|---|---|
| ![Clock, weather, media and PC metrics](docs/screenshots/home.png) | ![Coding sessions and GitHub activity](docs/screenshots/work.png) |
| **System** | **Layout editor** |
| ![CPU, GPU, memory and network charts](docs/screenshots/system.png) | ![Pages and widget settings in the visual editor](docs/screenshots/settings-editor.png) |

Screenshots use demo data.
Change fonts, size, spacing, corners and surfaces globally or for one page or widget with the appearance guide.

## Platform support

| | Windows | Linux | macOS |
|---|---|---|---|
| Release builds | x64 / ARM64 (Windows 11) | x64 / ARM64, glibc | Apple silicon / Intel |
| CPU, RAM, disks, network, processes | ✓ | ✓ | ✓ |
| GPU data | Windows counters; NVIDIA via `nvidia-smi`; extra sensors via LibreHardwareMonitor | NVIDIA / AMD; Intel clock | Apple silicon, when exposed by macOS; discrete AMD GPUs and eGPUs in Intel Macs |
| Media | System media sessions | `playerctl` | `nowplaying-cli`; Spotify / Music fallback |
| Volume | Native | `wpctl` / `pactl` | System output; availability varies by device |
| Agent interface | Tray icon + browser settings | Browser settings | Menu bar icon (PhoneBox.app) + browser settings |

Widgets depend on the host's hardware, installed tools and permissions. Advanced Control Deck features have
their own platform requirements. Windows on ARM requires Windows 11.
Musl Linux (such as Alpine) has no release build.

## Community add-ons

Add-ons by other people extend PhoneBox: a GNOME top-bar applet, an ESP32 touchscreen, an iPhone app, a homelab
page, keyboard shortcuts, a plane radar, game pages and more.

## Security & privacy

The desktop settings server listens on `127.0.0.1:8765`, or on the port saved under **System → Local port**. USB
reaches the agent through `adb reverse` on a loopback port of its own, over TLS pinned like Wi-Fi, with a key the
phone app makes and the agent reads over adb.
Optional Wi-Fi uses HTTPS on port 8766 with a pinned certificate and a paired key. Settings and pairing endpoints
stay local. The optional browser panel serves the panel there to browsers you pair with a one-time code, each with a
revocable key of its own in a secure cookie. The phone requests configured actions by ID; commands and integration credentials stay on the computer.

PhoneBox has no telemetry, analytics or accounts of its own. Optional widgets and integrations contact external
services for weather, quotas, GitHub and other data, and the agent checks GitHub for updates.
Supported public feeds can fall back through the agent over USB when the phone has no internet.
The privacy policy lists outbound connections and how to disable them.
To report a vulnerability, follow SECURITY.md.

## License

MIT
