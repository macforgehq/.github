<p align="center">
  <img src="https://raw.githubusercontent.com/macshed/.github/main/assets/logo.svg" width="88" alt="MacShed">
</p>

<h1 align="center">MacShed</h1>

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
  <a href="https://macshed.github.io"><b>macshed.github.io</b></a> — every app, with screenshots<br>
  <a href="https://macshed.github.io/vision/"><b>the vision</b></a> — every app now and next, with every repo and website
</p>

---

## What we build

Small, focused Mac apps you can read the source of. Every app in the shed is:

- **Native** — Swift, SwiftUI and AppKit. Not a web page in a trench coat.
- **Local-first** — your data stays on your Mac. No accounts, no tracking, no telemetry.
- **Free and open** — MIT or GPL-3.0. Read it, build it, fork it.
- **Small on purpose** — one job per app, done properly.

## Apps

| App | What it does | Stack |
| --- | --- | --- |
| **[Banish](https://github.com/macshed/banish)** | The Mac uninstaller that shows you everything, moves it to the Trash, and lets you put it back. | Swift · SwiftUI |
| **[AutoFrame](https://github.com/macshed/autoframe)** | Screen recorder with automatic auto-zoom — raw capture plus cursor telemetry, rendered to 16:9, 4:5, 9:16 or 1:1. | Swift · Python |
| **[Passdrill](https://github.com/macshed/passdrill)** | Password trainer: generate or type a password, drill it from memory, then let it disappear. Offline and sandboxed. | Swift · AppKit |
| **[ClearMic](https://github.com/macshed/ClearMic)** | Real-time microphone enhancer — removes keyboard clicks, fan and room noise before any call app hears you. | C · Swift |
| **[FocusLock AI](https://github.com/macshed/FocusLockAI)** | A quiet fullscreen study workspace with an on-device library, Canvas deadlines and a multi-turn AI tutor. | Swift · SwiftUI |
| **[Keyflux](https://github.com/macshed/Keyflux)** | AI-coached typing trainer that takes intermediate typists past the 100 WPM barrier. | HTML · Swift |
| **[leakcheck](https://github.com/macshed/leakcheck)** | Finds leaked API keys in your files, staged changes, git history and GitHub repos before you push — masked report with revoke links, pre-commit hook, GitHub Action and MCP server. `leakcheck publish` checks whether a repo is ready to be made public. | Go · CLI |
| **[Unstick](https://github.com/macshed/unstick)** | Sees what's holding an external disk, quits those apps cleanly and ejects — never a force-quit, never Terminal. Beta. | Swift · SwiftUI |
| ~~**[Zelquen](https://macshed.github.io/zelquen/)**~~ | ~~Private hold-to-talk dictation for macOS: hold a key, speak, let go, and the words are typed at your cursor — transcribed on your Mac.~~ **Closed for now.** | macOS |

### Also in the shed

- **[topframe-detect](https://github.com/top-frame/topframe-detect)** — private, on-device AI text and image detection for macOS.
- **[devreport](https://github.com/macshed/devreport)** — what did I do today? A local daily report over your sessions and GitHub activity.
- **[ai-humanizer](https://github.com/macshed/ai-humanizer)** — local, auditable text humanizer with a clean web UI.

### Sister project

- **[Top Frame](https://github.com/top-frame/top-frame)** — the menu bar monitor and manager, in its own org: [top-frame](https://github.com/top-frame).

## Coming soon

Green-lit and on the workbench — icons and a one-line pitch for each [on the website](https://macshed.github.io/#soon), with the full vision for every app [in macshed/vision](https://github.com/macshed/vision). No repos until there is something to try.

| App | What it will do |
| --- | --- |
| **Snooze** | See what's keeping your Mac awake and what woke it — sleep assertions and wake reasons, in plain English. No admin password. |
| **Oversight** | Every privacy permission your apps have been given — camera, microphone, screen recording, accessibility, full disk access — in one list. |
| **Snapshot** | What Time Machine's local APFS snapshots are holding, how much disk they really take, and a way to clear the ones you don't need. |
| **Guestbook** | What's been plugged into your Mac, and when — a local history of the USB devices and Bluetooth gadgets that have connected. |
| **Lantern** | What your Mac is telling everyone on the Wi-Fi — file sharing, screen sharing, AirPlay, printers — and who else is on the same network. |
| **Roam** | The Wi-Fi networks your Mac still remembers, and a way to forget the ones you'll never join again. |
| **Drydock** | Sign, notarize, staple and build a DMG for a Mac app, in one window, with every step's state in front of you. |
| **Origins** | Where a downloaded file really came from — the URL, app and date macOS recorded — and a way to clear the quarantine flag. |
| **Linkrot** | Finder aliases and symbolic links that point at nothing, shown with where they used to point, fixed or removed. |
| **Lapse** | A countdown for the signing certificates, provisioning profiles and notarization credentials your projects depend on. |
| **Lately** | The Mac's unified log in plain words — what happened at 2:14 a.m., saved as a file when you need it. |

## How we build

- SwiftPM or Xcode, bundled into a real `.app`: ad-hoc signed for development, Developer ID signed and notarized for release.
- Releases are a DMG or ZIP on GitHub Releases — or a Homebrew cask where one exists.
- Nothing phones home. If an app needs the network, it says so, and it asks first.
- The process is written down as an agent skill: [macshed/skills](https://github.com/macshed/skills).

## Contributing

Issues and pull requests are welcome on any repo. Found a bug? Open an issue with your macOS version and the steps to reproduce it.

## License

Each app carries its own license (MIT or GPL-3.0) in its repository.
