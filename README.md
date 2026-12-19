<div align="center">

<img src=".github/spine-1024px.png" alt="Spine logo" width="120" />

# Spine

**A minimal Xposed module for Spotify.**

Premium features, no ads, works rooted or rootless.

<br />

[![Version](https://img.shields.io/github/v/release/Sonicbird21/spine?style=for-the-badge&label=Version&color=F59E0B)](https://github.com/Sonicbird21/spine/releases/latest)
[![Website](https://img.shields.io/badge/Website-spine.re-0EA5E9?style=for-the-badge)](https://spine.re)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/AAt2cnJqt4)

</div>

---

## About

Unlock Premium, strip attestation, and stay invisible to tamper checks, rooted or rootless.

- 🎧 Unlocked player, on-demand play and unlimited skips
- 🚫 No ads
- 🔗 Clean shared links
- 📲 Works rootless and stays undetected

Requires Android 8.1+ and the official Spotify app (`com.spotify.music`).

## Install

### Rootless (no root needed)

> [!IMPORTANT]
> Rootless builds only support **email OTP login** (email + one-time code). Google and Facebook login won't work.

**Easiest:** download the prepatched Spotify APK from [spine.re](https://spine.re) and install it. If you already have Spotify installed, uninstall it first (this removes its local data and downloads).

**Patch it yourself:** patch your Spotify APK with [LSPatch](https://github.com/JingMatrix/LSPatch) in **embedded** or **integrated** mode, using the Spine APK from [Releases](https://github.com/Sonicbird21/spine/releases/latest) as the module. Then install the patched APK.

### Rooted

Needs [Vector](https://github.com/JingMatrix/Vector) or [LSPosed](https://github.com/LSPosed/LSPosed).

1. Install the Spine APK from [Releases](https://github.com/Sonicbird21/spine/releases/latest).
2. In your manager, enable Spine and tick **Spotify** in its scope.
3. Force-stop Spotify and reopen it.

## Help

Questions or problems? Join the [Discord](https://discord.gg/AAt2cnJqt4) or open an [issue](https://github.com/Sonicbird21/spine/issues).

## Credits

Based on [RevancedXposed_Spotify](https://github.com/chsbuffer) by chsbuffer. Built with [DexKit](https://luckypray.org/DexKit/en/), [LSPosed](https://github.com/LSPosed/LSPosed) and [LSPatch](https://github.com/JingMatrix/LSPatch).

---

<sub>Spine is an independent project for educational and security research purposes. It is not affiliated with, endorsed by, or sponsored by Spotify AB. Using modified clients may violate Spotify's Terms of Service and can lead to account restrictions. Use at your own risk.</sub>
