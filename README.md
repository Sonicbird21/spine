<div align="center">

<img src=".github/spine-1024px.png" alt="Spine logo" width="120" />

# Spine

**A modern Xposed module for Spotify.**

Unlock Premium, strip attestation, and stay invisible to tamper checks, rooted or rootless.

<br />

![Platform: Android 8.1+](https://img.shields.io/badge/Platform-Android%208.1%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Frameworks: Vector, LSPosed, LSPatch](https://img.shields.io/badge/Frameworks-Vector%20%7C%20LSPosed%20%7C%20LSPatch-8B5CF6?style=for-the-badge)
![Language: Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
[![Latest release](https://img.shields.io/github/v/release/Sonicbird21/spine?style=for-the-badge&label=Version&color=F59E0B)](https://github.com/Sonicbird21/spine/releases/latest)

<br />

[![Website](https://img.shields.io/badge/Website-spine.re-0EA5E9?style=for-the-badge)](https://spine.re)
[![Download](https://img.shields.io/badge/Download-Latest%20Release-22C55E?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sonicbird21/spine/releases/latest)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/AAt2cnJqt4)

<br />

[Overview](#overview) · [Features](#features) · [Compatibility](#compatibility) · [Installation](#installation) · [FAQ](#faq) · [Community](#community) · [Credits](#credits)

</div>

---

## Overview

Spine hooks the Spotify app at runtime to unlock paid features and keep login working on
modified installs. It resolves everything through [DexKit](https://luckypray.org/DexKit/en/)
fingerprints instead of hardcoded names, so it survives Spotify updates and obfuscated builds.

<!-- Add 2-3 screenshots here:
<p align="center">
  <img src=".github/screenshot-1.png" width="240" />
  <img src=".github/screenshot-2.png" width="240" />
</p>
-->

## Features

| | Feature | Description |
| :-: | :-- | :-- |
| 🎧 | **Unlocked player** | Premium player controls |
| 🚫 | **No ads** | Ads are removed |
| ⏭️ | **Unlimited skips** | Skip as often as you like |
| ▶️ | **On-demand play** | Play any track directly |
| 🔗 | **Clean shared links** | Shared links are cleaned up |
| 📲 | **Rootless & undetected** | Works on re-signed installs without tripping tamper checks |

## Compatibility

| Requirement | Supported |
| :-- | :-- |
| **Target app** | Spotify (`com.spotify.music`) |
| **Android** | 8.1 (API 27) and newer |
| **Rooted** | [Vector](https://github.com/JingMatrix/Vector) or [LSPosed](https://github.com/LSPosed/LSPosed) (Xposed API 93+) |
| **Rootless** | Prepatched APK from [spine.re](https://spine.re), or [LSPatch](https://github.com/JingMatrix/LSPatch) in **embedded** or **integrated** mode |

## Installation

### Rooted (Vector / LSPosed)

1. Download the Spine APK from [Releases](https://github.com/Sonicbird21/spine/releases/latest) and install it.
2. Open **Vector (or LSPosed) Manager → Modules**, enable Spine, and tick **Spotify** in its scope.
3. Force-stop Spotify and reopen it.

### Rootless

> [!IMPORTANT]
> Rootless builds are re-signed, so they support **email OTP login only**. Log in with your email and the one-time code.
> Google, Facebook and other login methods won't work.

#### Option A: Prepatched APK (easiest)

1. Download the prepatched Spotify APK from [**spine.re**](https://spine.re).
2. Install it. If stock Spotify is installed, uninstall it first (this removes its local data and downloads).
3. Launch Spotify and log in with email OTP.

#### Option B: Patch it yourself with LSPatch

1. Download the Spine APK from [Releases](https://github.com/Sonicbird21/spine/releases/latest).
2. Patch your Spotify APK with [LSPatch](https://github.com/JingMatrix/LSPatch) using **embedded** or **integrated** mode, with Spine as the module.
3. Install the patched APK. If stock Spotify is installed, uninstall it first (this removes its local data and downloads).
4. Launch Spotify. Spine's detection bypass keeps the re-signed build looking stock.

## FAQ

<details>
<summary><b>Why can't I log in with Google or Facebook?</b></summary>

Re-signed installs can't use those login methods. Use email and the one-time code instead.
</details>

<details>
<summary><b>Do I need to uninstall Spotify first?</b></summary>

For rootless installs, yes: the patched APK is signed with a different key, so the stock app has to go first. This clears its local data and downloads. Rooted installs don't need this.
</details>

<details>
<summary><b>Which rootless method should I use?</b></summary>

Use the prepatched APK from [spine.re](https://spine.re) unless you need to patch a specific Spotify version yourself.
</details>

<details>
<summary><b>Something's broken. Where do I get help?</b></summary>

Ask in the [Discord server](https://discord.gg/AAt2cnJqt4) or open an issue with your Android version, framework (Vector / LSPosed / LSPatch) and Spotify version.
</details>

## Community

- 🌐 **Website:** [spine.re](https://spine.re)
- 💬 **Support, updates & discussion:** [Discord](https://discord.gg/AAt2cnJqt4)
- 🐛 **Bugs:** [GitHub Issues](https://github.com/Sonicbird21/spine/issues)

## Credits

- Based on **RevancedXposed_Spotify** by [chsbuffer](https://github.com/chsbuffer).
- [DexKit](https://luckypray.org/DexKit/en/) for high-performance dex runtime parsing.
- [LSPosed](https://github.com/LSPosed/LSPosed) and [LSPatch](https://github.com/JingMatrix/LSPatch) frameworks.

---

> [!WARNING]
> Using modified clients may violate Spotify's Terms of Service and can lead to account restrictions. Use at your own risk.

<div align="center">

**Disclaimer:** Spine is an independent project for educational study and security research only.
It is not affiliated with, endorsed by, or sponsored by Spotify AB.

</div>
