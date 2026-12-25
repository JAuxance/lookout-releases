<div align="center">

<img src="assets/lookout-icon.svg" width="112" height="112" alt="Lookout" />

# Lookout

**Your games, already recorded.**

Lightweight game recorder for Windows — automatic recording, instant clips and a library that stays on your PC.

[![Latest release](https://img.shields.io/github/v/release/JAuxance/lookout-releases?style=for-the-badge&label=latest&color=7C5CFF)](https://github.com/JAuxance/lookout-releases/releases/latest)
![Windows 10 and 11, 64-bit](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
[![Website](https://img.shields.io/badge/website-lookout.oberth.fr-7C5CFF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://lookout.oberth.fr)

### [Download Lookout for Windows](https://github.com/JAuxance/lookout-releases/releases/latest/download/Lookout-Setup.exe)

<sub>Windows 10 / 11 · 64-bit · free · no account required</sub>

</div>

---

<p align="center">
  <img src="assets/library.webp" alt="Lookout video library" width="100%" />
</p>

## What is Lookout?

Lookout is a lightweight game recorder built for Windows. Start a game and it records on its own; press a key after a good play and the last seconds are saved as a clip. Everything is encoded on your PC, stored on your PC and played in the app's own player.

- **Automatic recording** — starts when a supported game launches and stops when it ends. League of Legends, VALORANT, Counter-Strike 2, Fortnite, Rocket League and Apex Legends, or any game with the manual shortcut.
- **Instant clips** — <kbd>F9</kbd> starts or stops a recording, <kbd>F8</kbd> keeps the last 30 seconds while recording continues, <kbd>F7</kbd> opens Mini Lookout. Shortcuts can be changed.
- **Made for speed** — GPU capture with NVIDIA NVENC, AMD AMF or Intel Quick Sync, with a CPU fallback. System sound and microphone are recorded together; RNNoise noise reduction is built in.
- **A real library** — search, filters, favorites, trash, automatic titles, trimming without re-encoding, annotations, Discord export, a YouTube upload option and a built-in player with frame-by-frame controls.
- **League of Legends companion** (optional) — ongoing game, match history, champion select tools, runes and summoner spells.
- **Coach mode** (optional, off by default) — an authorised coach can review your videos peer-to-peer, with live watch-together sessions and annotations.
- Interface in English and French.

<p align="center">
  <img src="assets/player-trim.webp" alt="Lookout built-in player and clip trimmer" width="100%" />
</p>

## Download and install

1. Download **[Lookout-Setup.exe](https://github.com/JAuxance/lookout-releases/releases/latest/download/Lookout-Setup.exe)**.
2. Run it. Installation is per-user, without administrator rights, in `%LOCALAPPDATA%\Programs\Lookout`. FFmpeg is included.
3. Launch Lookout from the Start menu.

**Requirements:** 64-bit Windows 10 or 11. An NVIDIA, AMD or Intel GPU is recommended for hardware encoding; CPU encoding is the fallback.

> [!NOTE]
> The classic `.exe` installer is not Authenticode-signed yet. Windows SmartScreen may show “Windows protected your PC”: click **More info**, then **Run anyway**. A Microsoft Store (MSIX) release is planned and will be signed by Microsoft.

## What is in a release?

| Asset | Purpose |
| --- | --- |
| `Lookout-Setup.exe` | Installer: Lookout, FFmpeg and licence notices |
| `Lookout-Setup.exe.sha256` | SHA-256 hash of the installer |
| `Lookout-Setup.exe.sig` | Detached Ed25519 signature of the installer hash |
| `lookout-update.json` and `.sig` | Signed manifest used by automatic updates |
| `Lookout.exe.z`, `ffmpeg.exe.z` | Compressed payloads used by automatic updates |
| `CaptureLite-Setup.exe` | Legacy copy of the same installer, kept for older clients |

Automatic updates only accept assets from this repository. The app verifies the Ed25519 signature of the update manifest and the SHA-256 hash of every downloaded file before applying a new version.

### Verify a download

```powershell
$expected = (Get-Content .\Lookout-Setup.exe.sha256) -split '\s+' | Select-Object -First 1
$actual = (Get-FileHash .\Lookout-Setup.exe -Algorithm SHA256).Hash.ToLower()
$actual -eq $expected   # True when the download is intact
```

## Updates

Lookout checks the [latest release](https://github.com/JAuxance/lookout-releases/releases/latest) of this repository at startup and then every six hours. Updates are silent and take effect on the next start. The Microsoft Store build, when released, will be updated by the Store instead.

## Links

- **Website:** [lookout.oberth.fr](https://lookout.oberth.fr)
- **All releases:** [github.com/JAuxance/lookout-releases/releases](https://github.com/JAuxance/lookout-releases/releases)
- **Contact:** [contact@oberth.fr](mailto:contact@oberth.fr)

## About this repository

This repository distributes release builds and update files only. The Lookout source code is private.

Lookout bundles FFmpeg as a separate, unmodified executable under the GNU GPL v3; licence notices are included with the installer. Game names and trademarks belong to their respective owners. Lookout is an independent project, not affiliated with or endorsed by them.
