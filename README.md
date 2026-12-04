# SF30 Collection Trainer

**A standalone Windows trainer for Street Fighter 30th Anniversary Collection.**

![Version](https://img.shields.io/badge/Version-1.0_Beta-blue)
![Platform](https://img.shields.io/badge/Platform-Windows_x64-0078D6)
![Games](https://img.shields.io/badge/Games-12-red)
![License](https://img.shields.io/badge/License-Freeware-green)
![Mode](https://img.shields.io/badge/Mode-Offline-orange)

---

## Download

[![Download Trainer](https://img.shields.io/badge/DOWNLOAD-TRAINER-2ea44f?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Ardit2002/SF30-Collection-Trainer/releases/download/v1.0-beta/SF30-Trainer-Setup.exe)

**Version 1.0 Beta | Windows x64 | Free**

[Release Notes](https://github.com/Ardit2002/SF30-Collection-Trainer/releases/tag/v1.0-beta) • [VirusTotal Report](https://www.virustotal.com/gui/file/1ebbb278d68d67c04169a24e5a8c0ea61165fe775fd1ef2f68cffd0c9cb0568c) • [Report a Bug](https://github.com/Ardit2002/SF30-Collection-Trainer/issues) • [Community](https://github.com/Ardit2002/SF30-Collection-Trainer/discussions)

![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F64_Detections-brightgreen)
![Downloads](https://img.shields.io/github/downloads/Ardit2002/SF30-Collection-Trainer/total?label=Downloads&color=blue)

---

## Overview

SF30 Collection Trainer is an unofficial standalone application designed to enhance the offline arcade experience of Street Fighter 30th Anniversary Collection.

Featuring dedicated profiles for all 12 arcade titles, customizable gameplay options, real-time combat information and an integrated HUD, the trainer provides a modern and accessible experience for both casual and experienced players.

- Standalone Windows application
- Dedicated profiles for all 12 games
- Real-time gameplay controls
- Customizable in-game HUD
- Multiple themes and display modes
- No Cheat Engine required
- Free for personal use

![Fight Dashboard](screenshots/dashboard.png)

---

## Gameplay Features

### Player Controls

- Infinite player health
- Refill player health
- Custom player health values
- Infinite super meter
- Refill super meter

### Opponent Controls

- Custom opponent health
- Infinite opponent health
- Freeze opponent
- Set opponent health to 1 HP
- One-hit CPU preset

### Round Controls

- Custom round timer
- Freeze round timer
- Win on time
- Automatically apply win-on-time every round

Feature availability may vary depending on the selected game.

---

## Supported Games

The trainer includes dedicated profiles for all 12 titles included in Street Fighter 30th Anniversary Collection.

| Year | Game | Profile |
|---|---|---|
| 1987 | Street Fighter | Included |
| 1991 | Street Fighter II: The World Warrior | Included |
| 1992 | Street Fighter II: Champion Edition | Included |
| 1992 | Street Fighter II: Hyper Fighting | Included |
| 1993 | Super Street Fighter II: The New Challengers | Included |
| 1994 | Super Street Fighter II Turbo | Included |
| 1995 | Street Fighter Alpha | Included |
| 1996 | Street Fighter Alpha 2 | Included |
| 1998 | Street Fighter Alpha 3 | Included |
| 1997 | Street Fighter III: New Generation | Included |
| 1997 | Street Fighter III: 2nd Impact | Included |
| 1999 | Street Fighter III: 3rd Strike | Included |

![Game Library](screenshots/game-library.png)

---

## In-Game HUD

The integrated HUD displays real-time combat information directly during gameplay.

### HUD Features

- Live player health
- Live opponent health
- Round timer
- Super meter information
- Active trainer effects
- Gameplay notifications
- Optional hotkey hints

![In-Game HUD](screenshots/in-game-hud.png)

### HUD Studio

Customize the appearance and positioning of your in-game HUD through a dedicated configuration interface.

- Adjustable opacity
- Adjustable scale
- Configurable screen positioning
- Safe margins
- Multiple HUD layouts
- Custom accent colors
- Game-specific HUD preferences
- Simulated live preview

![HUD Studio](screenshots/hud-studio.png)

---

## Mini Trainer

A compact trainer interface provides quick access to essential gameplay features without requiring the full dashboard.

- Live player and opponent health
- Infinite player health
- Infinite super meter
- Round timer controls
- Quick access to the full dashboard

![Mini Trainer](screenshots/mini-trainer.png)

---

## Game Presets

Access predefined gameplay configurations for individual Street Fighter titles.

- Long rounds
- Opponent starts at 1 HP
- Game-specific presets

![Game Presets](screenshots/presets.png)

---

## Additional Features

### Display Modes

Choose from four different presentation modes:

- Classic Window
- Smart Fullscreen
- Arcade Canvas
- Native Fullscreen

Additional display options include monitor selection, canvas sizing and fullscreen compatibility settings.

### Visual Themes

Personalize the trainer with six visual themes:

- Midnight
- Arcade Gold
- Emerald
- Crimson
- Monochrome
- Obsidian

### Hotkeys and Accessibility

- Configurable keyboard hotkeys
- Controller navigation
- Handheld-friendly layout
- Larger interface controls
- Reduced-motion options
- Sound feedback
- Minimize to notification area
- Game-generation accent colors

### Diagnostics

Built-in diagnostic tools help troubleshoot game detection, trainer connectivity and HUD-related issues.

- Game connection status
- Game profile detection
- Technical information
- Exportable local diagnostic reports

---

## System Requirements

| Requirement | Details |
|---|---|
| Operating system | Windows 64-bit |
| Game | Street Fighter 30th Anniversary Collection |
| Platform | Steam |
| Runtime | .NET runtime included |
| Cheat Engine | Not required |
| Internet connection | Not required for trainer gameplay |
| Price | Free |

---

## Installation

1. Download the official [SF30-Trainer-Setup.exe](https://github.com/Ardit2002/SF30-Collection-Trainer/releases/download/v1.0-beta/SF30-Trainer-Setup.exe).
2. Run the installer and follow the installation instructions.
3. Launch SF30 Collection Trainer.
4. Launch Street Fighter 30th Anniversary Collection.
5. Enter offline Arcade mode.
6. Select the corresponding game from the trainer's Game Library.
7. Enable the trainer using the checkbox at the bottom of the application.
8. Activate your desired gameplay features.

---

## Security and Transparency

SF30 Collection Trainer interacts with the game's memory to provide its gameplay features.

The official v1.0 Beta installer has been scanned using VirusTotal.

| Verification | Result |
|---|---|
| VirusTotal detections | 0/64 |
| Scan date | December 4, 2026 |
| Code signing | Unsigned |
| File integrity verification | SHA-256 |

[View the full VirusTotal report](https://www.virustotal.com/gui/file/1ebbb278d68d67c04169a24e5a8c0ea61165fe775fd1ef2f68cffd0c9cb0568c)

### SHA-256 Checksum

Official v1.0 Beta installer:

`1ebbb278d68d67c04169a24e5a8c0ea61165fe775fd1ef2f68cffd0c9cb0568c`

A separate checksum file is available on the official Releases page.

To verify the installer using Windows PowerShell, open PowerShell in the folder containing the downloaded installer and run:

```powershell
Get-FileHash .\SF30-Trainer-Setup.exe -Algorithm SHA256
```

Compare the displayed hash with the official checksum above.

### Important Security Information

- Always download the trainer from this official GitHub repository.
- The application is currently unsigned.
- Windows SmartScreen or antivirus software may display warnings.
- A clean antivirus scan does not guarantee software safety.
- Independent security analysis and feedback are welcome.
- Do not download unofficial, modified or repackaged copies of the trainer.

---

## Known Limitations

- The application is currently in beta.
- Gameplay features vary between individual games.
- Future game updates may affect compatibility.
- Certain HUD configurations may require a compatible display mode.
- The trainer is intended exclusively for offline Arcade mode.

---

## Frequently Asked Questions

### Is the trainer free?

Yes. SF30 Collection Trainer is provided free of charge for personal, non-commercial use.

### Do I need Cheat Engine?

No. The trainer is a standalone application.

### Does it include all 12 games?

Yes. Dedicated game profiles are included for all 12 titles. Individual gameplay features may vary between games.

### Does it work online?

The trainer is intended exclusively for offline gameplay. Online multiplayer and competitive use are prohibited.

### Is the trainer safe?

The official v1.0 Beta installer received 0/64 detections on VirusTotal on December 4, 2026.

However, no antivirus scan can guarantee that software is completely safe. Users are encouraged to verify the installer checksum and review the published security report.

Independent security feedback is welcome through GitHub Discussions.

### Can I redistribute the trainer?

No. Unauthorized redistribution, reuploading, modification, rebranding and commercial distribution are prohibited under the project's freeware license, subject to applicable law.

You are welcome to share the official GitHub repository or release links.

### Is the source code available?

No. SF30 Collection Trainer is distributed as proprietary freeware. Its original application source code is not publicly available.

The automatically generated source code archives on GitHub contain the public repository documentation and screenshots, not the trainer's original source code.

---

## Community and Feedback

Join the official [GitHub Discussions](https://github.com/Ardit2002/SF30-Collection-Trainer/discussions) community.

| Category | Purpose |
|---|---|
| Announcements | Official releases and updates |
| General | General trainer discussions |
| User Feedback | Reviews and testing experiences |
| Security & Verification | Independent security analysis and antivirus feedback |
| Ideas | Suggestions for new features |
| Q&A | Questions and assistance |
| Polls | Community voting |
| Show and tell | Gameplay screenshots and demonstrations |

If you have tested the trainer, feel free to share your experience, including which games and gameplay features you have tried.

Constructive feedback, independent testing and suggestions are always welcome.

[Join the Community](https://github.com/Ardit2002/SF30-Collection-Trainer/discussions)

---

## Bug Reports

Encountered a bug or compatibility problem?

Please report it through the official [GitHub Issues](https://github.com/Ardit2002/SF30-Collection-Trainer/issues) page.

When reporting a problem, please include:

- Trainer version
- Windows version
- Selected Street Fighter game
- Affected gameplay feature
- Description of the issue
- Steps to reproduce the issue
- Screenshots or diagnostic information, if available

Please remove any personal information from diagnostic reports before sharing them publicly.

[Report a Bug](https://github.com/Ardit2002/SF30-Collection-Trainer/issues/new)

---

## License

Copyright (c) 2026 Ardit2002.

**All rights reserved.**

SF30 Collection Trainer is distributed as proprietary freeware for personal, non-commercial and offline use.

Unauthorized redistribution, modification, rebranding and commercial exploitation are prohibited, subject to applicable law.

See the [LICENSE](LICENSE) file for the complete licensing terms.

Third-party components remain subject to their respective licenses.

---

## Disclaimer

SF30 Collection Trainer is an independent, unofficial application.

It is not affiliated with, endorsed by or sponsored by Capcom.

Street Fighter, Street Fighter 30th Anniversary Collection and all related names, characters, trademarks and intellectual property belong to their respective owners.

The trainer is provided without warranties, subject to applicable law and the terms of the project's license.

---

## Support the Project

If you enjoy using SF30 Collection Trainer, consider giving this repository a star.

You can support the project by:

- Starring the repository
- Sharing the official download link
- Providing constructive feedback
- Reporting bugs
- Suggesting improvements
- Sharing your gameplay experiences

[![GitHub Stars](https://img.shields.io/github/stars/Ardit2002/SF30-Collection-Trainer?style=social)](https://github.com/Ardit2002/SF30-Collection-Trainer/stargazers)

---

**Developed by Ardit2002**

SF30 Collection Trainer | Est. 2026
