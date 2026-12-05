<h1 align="center">Dominoes for Android</h1>

<p align="center">
  <img src="docs/banner.png" alt="Dominoes" width="100%">
</p>
<p align="center">
Offline, ad-free dominoes with five game modes, smart AI and a high-contrast theme.
</p>

<p align="center">
  <a href="https://github.com/Fouez-Mahrouk/Dominoes/releases/latest"><img src="https://img.shields.io/github/v/release/Fouez-Mahrouk/Dominoes?style=for-the-badge" alt="Release"></a>
  <a href="https://github.com/Fouez-Mahrouk/Dominoes/releases"><img src="https://img.shields.io/github/downloads/Fouez-Mahrouk/Dominoes/total?style=for-the-badge" alt="Downloads"></a>
  <a href="https://github.com/Fouez-Mahrouk/Dominoes/stargazers"><img src="https://img.shields.io/github/stars/Fouez-Mahrouk/Dominoes?style=for-the-badge" alt="Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Fouez-Mahrouk/Dominoes?style=for-the-badge" alt="License"></a>
</p>

<h2 align="center">Download</h2>

<p align="center">
  <a href="https://github.com/Fouez-Mahrouk/Dominoes/releases/latest"><img src="https://img.shields.io/badge/Get_it_on-GitHub-black?style=for-the-badge&logo=github" alt="Get it on GitHub"></a>
</p>

<h2 align="center">Screenshots</h2>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/Start-screen.jpg" alt="Start Screen" width="280"></td>
    <td align="center"><img src="docs/screenshots/Scoring.jpg" alt="Scoring" width="280"></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/Game-light.jpg" alt="Light Mode" width="280"></td>
    <td align="center"><img src="docs/screenshots/Game-dark.jpg" alt="Dark Mode" width="280"></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/Settings.jpg" alt="Settings" width="280"></td>
  </tr>
</table>    


## Features

- **5 game modes:** Free Game, Block, All Fives, All Threes, Fives & Threes
- **2, 3, or 4 players** (human + AI)
- **3 AI difficulty levels:** Easy, Medium, Hard
- **Modern Material 3 UI** with automatic light/dark mode
- **Colored-friendly measured not guessed** for normal vision, deuteranopia (red-blind), and protanopia (green-blind).
- **Haptic feedback** — vibration on tile pickup, placement, scoring, and win
- **Sound effects** — subtle, offline, no bloat
- **Auto-pan camera** — follows the action, no zooming out
- **Score hint badges** — shows points per placement while a tile is selected
- **Compact board layout** — tiles cluster around the spinner
- **Save & resume** — close the app, come back, pick up where you left off
- **100% offline** — no internet, no ads, no tracking, no data collection

## Install

**Requires:** Android 8.0+ (API 26)

1. Download [Dominoes.apk](https://github.com/Fouez-Mahrouk/Dominoes/releases) from the latest release
2. Enable **"Install unknown apps"** for your browser (Settings → Security)
3. Open the APK → **Install**

## Game Modes

| Mode | Rules |
|------|-------|
| **Free Game** | Draw from boneyard. First to empty hand wins. Lowest pip count if blocked. |
| **Block** | No drawing. If you can't play, you pass. Lowest pip count wins when blocked. |
| **All Fives** | Score when open ends total a multiple of 5. First to target score wins. |
| **All Threes** | Score when open ends total a multiple of 3. First to target score wins. |
| **Fives & Threes** | Score on multiples of 5 OR 3. First to target score wins. |

## Build from Source

Requires JDK 17 + Android SDK 35.


cd android
./gradlew assembleRelease   

## License

[GPL v3](LICENSE)

## Credits

Fonts: Fraunces and Figtree, SIL Open Font License 1.1


Built by [Fouez Mahrouk](https://github.com/Fouez-Mahrouk)   