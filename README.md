<div align="center">

<img src=".github/spine-1024px.png" alt="Spine logo" width="120" />

# Spine

**A modern Xposed module for Spotify.**

Unlock Premium, strip attestation, and stay invisible to tamper checks, rooted or rootless.

<br />

![Platform](https://img.shields.io/badge/Platform-Android%208.1%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Frameworks](https://img.shields.io/badge/Frameworks-Vector%20%7C%20LSPosed%20%7C%20LSPatch-8B5CF6?style=for-the-badge)
![Language](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Version](https://img.shields.io/badge/Version-0.4.0-F59E0B?style=for-the-badge)

<br />

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/AAt2cnJqt4)

</div>

---

## Overview

Spine hooks the Spotify app at runtime to unlock paid features and keep login working on
modified installs. It resolves everything through [DexKit](https://luckypray.org/DexKit/en/)
fingerprints instead of hardcoded names, so it survives Spotify updates and obfuscated builds.

## Features

- 🎧 Unlocked player
- 🚫 No ads
- ⏭️ Unlimited skips
- ▶️ On-demand play
- 🔗 Clean shared links
- 📲 Works rootless &amp; undetected

## Compatibility

| Requirement | Supported |
| :-- | :-- |
| **Target app** | Spotify (`com.spotify.music`) |
| **Android** | 8.1 (API 27) and newer |
| **Rooted** | [Vector](https://github.com/JingMatrix/Vector) (formerly LSPosed) or [LSPosed](https://github.com/LSPosed/LSPosed) (Xposed API 93+) |
| **Rootless** | [LSPatch](https://github.com/JingMatrix/LSPatch), standalone and **integrated/embedded** mode |

## Installation

### Rooted (Vector / LSPosed)

1. Install the Spine APK.
2. Open the **Vector (or LSPosed) Manager → Modules**, enable Spine, and tick **Spotify** in its scope.
3. Force-stop Spotify and reopen it.

### Rootless (LSPatch)

1. Patch the Spotify APK with [LSPatch](https://github.com/JingMatrix/LSPatch), selecting the Spine APK as an embedded module.
2. Install the patched APK (uninstall stock Spotify first if present).
3. Launch Spotify. Spine's detection bypass keeps the re-signed, sideloaded build looking stock.

> **Note:** Prepatched / rootless builds only support **email OTP login**. Log in with your email and the one-time code. Other login methods like Google or Facebook will not work on a re-signed install.

> Grab a build from the [Releases](https://github.com/Sonicbird21/spine/releases) page.

## Community

Join the [**Discord server**](https://discord.gg/AAt2cnJqt4) for support, updates, and discussion.
You can also grab a **prepatched Spotify APK** there, ready to install with no patching required.

> Remember: prepatched builds log in via **email OTP only**.

## Credits

- Based on **RevancedXposed_Spotify** by [chsbuffer](https://github.com/chsbuffer).
- [DexKit](https://luckypray.org/DexKit/en/) for high-performance dex runtime parsing.
- [LSPosed](https://github.com/LSPosed/LSPosed) & [LSPatch](https://github.com/JingMatrix/LSPatch) frameworks.

---

<div align="center">

**Disclaimer:** Spine is an independent project for educational study and security research only.
It is not affiliated with, endorsed by, or sponsored by Spotify AB. Use at your own risk.

</div>
