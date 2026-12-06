# TGNative

**A native, unofficial Telegram client for iPhone and iPad, written in SwiftUI.**

TGNative talks to Telegram directly over MTProto. It is not a web wrapper and does not use TDLib. The interface is built entirely with SwiftUI, and it can be extended with JavaScript plugins.

![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20iPadOS-blue)
![Min iOS](https://img.shields.io/badge/iOS-16.0%2B-brightgreen)
![Version](https://img.shields.io/badge/version-2.0.17.1-orange)
![Distribution](https://img.shields.io/badge/distribution-IPA%20only-lightgrey)

> **Disclaimer.** TGNative is an independent project. It is not affiliated with, endorsed by, or sponsored by Telegram FZ-LLC. "Telegram" is a trademark of its respective owner. Use the app at your own risk.

> **Not open source.** This repository only hosts compiled releases. The source code is not published.

---

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Plugins and language packs](#plugins-and-language-packs)
- [Requirements](#requirements)
- [Download](#download)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Permissions](#permissions)
- [Privacy and security](#privacy-and-security)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Known limitations](#known-limitations)
- [Reporting bugs](#reporting-bugs)
- [License](#license)

---

## Overview

| | |
|---|---|
| **App name** | TGNative (internal target name `TGClient`) |
| **Current version** | 2.0.17.1 |
| **Bundle identifier** | `dev.ratko.tgclient` |
| **Devices** | iPhone and iPad |
| **Minimum iOS** | 16.0 |
| **Architecture** | arm64 |
| **Built with** | Swift, SwiftUI, Swift Playgrounds |
| **Protocol** | MTProto (own implementation) |
| **Distribution** | Unsigned `.ipa` via GitHub Releases |

See [CHANGELOG.md](CHANGELOG.md) for the full list of changes.

## Features

### Account and security
- Sign in with a phone number and the code sent by Telegram
- Two-step verification (cloud password, SRP) support
- Optional **own API ID / API hash** (from my.telegram.org) on the login screen, useful when the built-in key is rate-limited (`API_ID_PUBLISHED_FLOOD`)
- Active sessions list (Devices screen)
- Blocked users list
- Privacy settings
- Session keys stored in the iOS Keychain

### Chats
- Chat list with search, cached to disk so it appears instantly on launch
- Pinned chats with the server-side order
- Chat folders, create and edit them, synced with your Telegram account
- Archive
- Message replies and forwarding, search inside a chat, drafts, chat export
- Reactions
- Bot reply keyboards and inline buttons
- Rich text formatting and links
- **Channel comments**: read and reply in the discussion thread under a post; the discussion group is shown in channel info
- "Delete for me" in channels and supergroups (hidden on this device)
- Create new chats, manage existing ones
- Profile and peer info screens, profile editing
- Shared media browser (photos, videos, files)

### Media
- Full-screen photo and video viewer with zoom
- Quick Look preview for documents and other files
- Voice messages: record and play back (OGG Opus)
- Round video messages
- Stickers: static, animated (`.tgs`) and video (`.webm`), with a pack picker
- Stories: watch and compose

### Customization and tools
- Appearance settings: accent color, bubble shape, fonts, spacing, gradients, custom chat background
- Interface language selection and installable language packs (the bundled pack has 16 languages)
- Data and storage settings
- Built-in log panel for diagnostics
- In-app IPA export
- JavaScript plugins (see below)

> Features are listed as implemented in the current build. Some of them may still be rough around the edges. See [Known limitations](#known-limitations).

## Plugins and language packs

TGNative can be extended without rebuilding the app.

- **Plugins** are `.js` files that run in a JavaScriptCore sandbox (no file access). They can hook outgoing and incoming messages, add commands, menu items, screens and tabs, change the appearance, and send messages.
- **Network access is off by default.** A plugin can use the network only if it declares `// @permissions network` **and** you turn on its switch in Settings → Plugins. Requests are rate-limited.
- **Limits:** message sending and deletion are rate-limited, at most 20 timers per plugin, and a plugin that hangs for more than 1.5 seconds on a hook is disabled automatically.
- **Keyboard layouts:** a plugin can add on-screen keyboard layouts with `keyboard.addLayout`. The bundled **Keyboard Languages** plugin (`KeyboardLanguages.js`) adds Ukrainian, Belarusian, Kazakh, German, French, Spanish, Italian, Polish, Turkish, Arabic, Hebrew and Greek. Tap the language key to cycle.
- **Packs (`.nativepack`)** bundle several plugins (`plugins/`) and language packs (`languages/`). Installing a pack groups its plugins in the list with a master switch.
- **Language packs (`.nativelang`)** are JSON files. Missing phrases fall back to the base language (English by default).

Install from **Settings → Plugins → +**. Only install plugins from sources you trust: a plugin with network access can read what it is allowed to read and send it to a server.

## Requirements

- iPhone or iPad running **iOS / iPadOS 16.0 or later**
- A Telegram account
- A way to install an unsigned IPA (see [Installation](#installation))
- An internet connection

## Download

Get the latest build from the **[Releases](../../releases)** page.

Each release contains a single file:

```
TGClient_2_0_17_1.ipa
```

**SHA-256 (v2.0.17.1):**

```
<PASTE SHA-256 HERE>
```

Verify your download before installing:

```bash
# macOS / Linux
shasum -a 256 TGClient_2_0_17_1.ipa

# Windows (PowerShell)
Get-FileHash .\TGClient_2_0_17_1.ipa -Algorithm SHA256
```

If the hash does not match, do not install the file.

## Installation

The IPA is **not signed** for the App Store, so it cannot be installed by simply tapping it. You need to sign it with your own Apple ID or developer certificate. Pick any of the methods below.

### Option 1: AltStore

1. Install [AltStore](https://altstore.io) on your iPhone following its official guide.
2. Download `TGClient_2_0_17_1.ipa` to your device.
3. Open the file in AltStore (Share → AltStore, or My Apps → **+**).
4. Wait for signing and installation to finish.

### Option 2: SideStore

1. Install [SideStore](https://sidestore.io) following its official guide.
2. Download the IPA to your device.
3. In SideStore open My Apps → **+** and select the IPA.

### Option 3: Sideloadly

1. Install [Sideloadly](https://sideloadly.io) on your Windows or macOS computer.
2. Connect your iPhone with a cable and trust the computer.
3. Drag the IPA into Sideloadly, enter your Apple ID, and press **Start**.

### Option 4: Xcode or your own signing tool

If you have an Apple Developer account, you can re-sign the IPA with your own certificate and provisioning profile using any standard re-signing tool, then install it through Xcode (Window → Devices and Simulators) or Apple Configurator.

### Trusting the developer profile

After installation, iOS may ask you to trust the profile:

**Settings → General → VPN & Device Management → your Apple ID → Trust**

If the app refuses to launch, also check that **Developer Mode** is enabled: **Settings → Privacy & Security → Developer Mode**.

### Signing validity

| Apple account | Signature lifetime |
|---|---|
| Free Apple ID | 7 days, then the app must be refreshed or reinstalled |
| Paid Apple Developer Program | 1 year |

AltStore and SideStore can refresh the signature automatically while your device is able to reach them.

## Getting started

1. Launch **TGNative**.
2. Enter your phone number in international format, for example `+1 555 123 4567`.
3. Enter the login code you receive in Telegram or by SMS.
4. If your account has two-step verification, enter your cloud password.
5. Your chats, folders and archive will load.

If you see the `API_ID_PUBLISHED_FLOOD` error, open **Own API ID** on the login screen and enter your own API ID and API hash from [my.telegram.org](https://my.telegram.org/apps). The key is stored on your device, and **Reset** returns the built-in one.

To log out or check where your account is signed in, open **Settings → Devices**. You can also terminate any session from the official Telegram app.

## Permissions

The app asks only for what its features need:

| Permission | Used for |
|---|---|
| Camera | Recording round video messages, composing stories |
| Microphone | Voice messages and video recording |
| Outgoing network connections | Talking to Telegram's servers |

iOS asks for each permission only when a feature needs it. Everything else can be left denied.

## Privacy and security

- You sign in with your own Telegram account. The app communicates with Telegram's servers using the MTProto protocol. The built-in connection endpoints are Telegram's own data centers, and the app checks Diffie-Hellman parameters as Telegram requires.
- Your session key (`auth_key`) and salt are stored in the iOS Keychain.
- The only hard-coded external web addresses are `t.me`, `telegram.org`, `my.telegram.org` links and the `lottie-web` library from `cdnjs.cloudflare.com`, which is used to render animated stickers. No analytics or advertising endpoints are used.
- Plugins are sandboxed. Network access for a plugin is off until you enable it, and a plugin cannot grant itself that permission.
- As with any unofficial client, you are trusting its developer with your session. Do not log in with an account you cannot afford to lose, and review your active sessions regularly.
- Because the source code is not published, the build cannot be audited by third parties. Verify the SHA-256 of what you download and only use releases from this repository.

## Troubleshooting

**The app installs but crashes on launch**
Enable Developer Mode, trust the profile, and reinstall. Make sure your device runs iOS 16.0 or later.

**The app stopped opening after about a week**
Your free Apple ID signature expired. Refresh it in AltStore or SideStore, or reinstall with Sideloadly.

**Login code does not arrive**
Check the Telegram app on another device. The code is usually delivered there first. Make sure the phone number format is correct and try again after a few minutes.

**Login error `API_ID_PUBLISHED_FLOOD`**
The built-in API ID is shared and Telegram sometimes limits it. Enter your own API ID and hash on the login screen (see [Getting started](#getting-started)).

**"Comments" button leads nowhere / `MSG_ID_INVALID`**
Fixed in 2.0.17: the button is shown only when a discussion group is currently linked to the channel.

**A `.nativepack` file will not install**
Since 2.0.16 text (UTF-8/UTF-16), ZIP and gzip files are supported. If the format is unknown, the app shows the file signature, which you can include in a bug report.

**Animated stickers do not play**
They rely on the lottie-web script loaded from a CDN, so they need a working internet connection and access to `cdnjs.cloudflare.com`.

**Voice messages do not record**
Check Settings → TGNative → Microphone and allow access.

**"Unable to verify app" or "Untrusted developer"**
Open Settings → General → VPN & Device Management and trust your Apple ID profile.

## FAQ

**Is this an official Telegram app?**
No. It is an independent third-party client.

**Why is it not on the App Store?**
It is distributed only as an IPA from this repository.

**Is the source code available?**
No. This is a closed-source project. Only compiled releases are published here.

**Can I use it together with the official Telegram app?**
Yes. TGNative appears as a separate session in your account's active devices list.

**Does it support secret chats?**
No.

**Does it support voice and video calls?**
No. The Calls screen shows your recent call history only. Making and receiving calls is not supported.

**Are plugins safe?**
Plugins run in a sandbox and have no network access until you allow it, but they can still send messages (rate-limited) and read your chat list. Install only plugins you trust.

**Will my account be banned?**
Third-party clients are generally allowed by Telegram when they follow the API terms, but there is no guarantee. Use the app responsibly.

## Known limitations

- Calls are not supported (history only).
- Secret chats are not supported.
- Animated stickers need access to `cdnjs.cloudflare.com`.
- The app icon is currently a placeholder.
- The IPA is unsigned and must be re-signed by the user. Free Apple ID signatures expire after 7 days.

## Reporting bugs

Open an [Issue](../../issues) and include:

- TGNative version (for example 2.0.17.1)
- Device model and iOS version
- How you installed the app (AltStore, SideStore, Sideloadly, other)
- Steps to reproduce the problem
- Screenshots or logs, if possible (the app has a built-in log panel)

Do **not** post phone numbers, login codes, passwords or session data in issues.

## License

Copyright © TGNative authors. All rights reserved.

The compiled application is provided "as is", without warranty of any kind. You may download and install it for personal use. Redistribution of modified builds, decompilation, or reverse engineering is not permitted without written permission from the authors.

Telegram and the Telegram logo are trademarks of Telegram FZ-LLC. This project is not affiliated with Telegram.
