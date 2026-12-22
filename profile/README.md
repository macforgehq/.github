<p align="center">
  <img src="https://raw.githubusercontent.com/macforgehq/.github/main/assets/logo.svg" width="88" alt="MacForge">
</p>

<h1 align="center">MacForge</h1>

<p align="center">
  <b>Open-source Mac apps.</b><br>
  Native Swift and SwiftUI. Local-first. No accounts, no telemetry, no subscriptions.
</p>

<p align="center">
  <img alt="macOS 13+" src="https://img.shields.io/badge/macOS-13%2B-0a84ff">
  <img alt="Native Swift" src="https://img.shields.io/badge/Swift-native-f05138">
  <img alt="Open source" src="https://img.shields.io/badge/open%20source-MIT%20%2F%20GPL--3.0-34c759">
  <img alt="No telemetry" src="https://img.shields.io/badge/telemetry-none-8e8e93">
</p>

<p align="center">
  <a href="https://macforgehq.github.io"><b>macforgehq.github.io</b></a> — every app, with screenshots
</p>

---

## What we build

Small, focused Mac apps you can read the source of. Every app in the forge is:

- **Native** — Swift, SwiftUI and AppKit. Not a web page in a trench coat.
- **Local-first** — your data stays on your Mac. No accounts, no tracking, no telemetry.
- **Free and open** — MIT or GPL-3.0. Read it, build it, fork it.
- **Small on purpose** — one job per app, done properly.

## Apps

| App | What it does | Stack |
| --- | --- | --- |
| **[Banish](https://github.com/macforgehq/banish)** | The Mac uninstaller that shows you everything, moves it to the Trash, and lets you put it back. | Swift · SwiftUI |
| **[AutoFrame](https://github.com/macforgehq/autoframe)** | Screen recorder with automatic auto-zoom — raw capture plus cursor telemetry, rendered to 16:9, 4:5, 9:16 or 1:1. | Swift · Python |
| **[Passdrill](https://github.com/macforgehq/passdrill)** | Password trainer: generate or type a password, drill it from memory, then let it disappear. Offline and sandboxed. | Swift · AppKit |
| **[ClearMic](https://github.com/macforgehq/ClearMic)** | Real-time microphone enhancer — removes keyboard clicks, fan and room noise before any call app hears you. | C · Swift |
| **[FocusLock AI](https://github.com/macforgehq/FocusLockAI)** | A quiet fullscreen study workspace with an on-device library, Canvas deadlines and a multi-turn AI tutor. | Swift · SwiftUI |
| **[Keyflux](https://github.com/macforgehq/Keyflux)** | AI-coached typing trainer that takes intermediate typists past the 100 WPM barrier. | HTML · Swift |
| **[leakcheck](https://github.com/macforgehq/leakcheck)** | Finds leaked API keys in your files, staged changes, git history and GitHub repos before you push — masked report with revoke links, pre-commit hook, GitHub Action and MCP server. | Go · CLI |
| ~~**[Zelquen](https://macforgehq.github.io/zelquen/)**~~ | ~~Private hold-to-talk dictation for macOS: hold a key, speak, let go, and the words are typed at your cursor — transcribed on your Mac.~~ **Closed for now.** | macOS |

### Also in the forge

- **[topframe-detect](https://github.com/top-frame/topframe-detect)** — private, on-device AI text and image detection for macOS.
- **[devreport](https://github.com/macforgehq/devreport)** — what did I do today? A local daily report over your sessions and GitHub activity.
- **[ai-humanizer](https://github.com/macforgehq/ai-humanizer)** — local, auditable text humanizer with a clean web UI.

### Sister project

- **[Top Frame](https://github.com/top-frame/top-frame)** — the menu bar monitor and manager, in its own org: [top-frame](https://github.com/top-frame).

## How we build

- SwiftPM or Xcode, bundled into a real `.app`: ad-hoc signed for development, Developer ID signed and notarized for release.
- Releases are a DMG or ZIP on GitHub Releases — or a Homebrew cask where one exists.
- Nothing phones home. If an app needs the network, it says so, and it asks first.
- The process is written down as an agent skill: [macforgehq/skills](https://github.com/macforgehq/skills).

## Contributing

Issues and pull requests are welcome on any repo. Found a bug? Open an issue with your macOS version and the steps to reproduce it.

## License

Each app carries its own license (MIT or GPL-3.0) in its repository.
