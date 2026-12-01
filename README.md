# Split-Fiction-Companion

**Author:** futurewolfline
**Domain:** Gaming‑Utilities (session & profile manager)

---

## Overview

Split‑Fiction‑Companion is a lightweight, open‑source tool that helps you organize split‑screen gaming sessions. It lets you create and switch between player profiles, manage shared resources, and automate common tasks, making local multiplayer smoother and more enjoyable.

---

## Features

- **Session handling** – Start, pause, and end split‑screen sessions with a single click.
- **Profile management** – Keep separate save files, settings, and preferences for each player.
- **Resource sharing** – Define which files or folders are shared across profiles (e.g., common mods).
- **Cross‑platform** – Works on Windows, macOS, and Linux.
- **Automation scripts** – Simple scripting support to automate repetitive steps (loading saves, applying patches, etc.).
- **Open source** – Fully transparent code under the MIT license; contributions are welcome.

---

## Getting Started

### Prerequisites

- A recent version of **.NET 6.0** (or later) runtime installed on your system.
- Access to the game’s installation folder.

### Installation

1. Download the latest release from the link below.
2. Extract the archive to a folder of your choice.
3. Run `SplitFictionCompanion.exe` (or the appropriate binary for your OS).

### Basic Usage

| Step | Action |
|------|--------|
| 1 | Click **New Session** and select the game executable. |
| 2 | Add player profiles – assign save directories and custom settings. |
| 3 | Choose shared resources (e.g., common mods) if needed. |
| 4 | Press **Start** to launch the game with the configured environment. |
| 5 | Use **Switch Profile** during gameplay to change active player data without restarting. |
| 6 | When finished, click **End Session** to cleanly close everything. |

## Contributing

Contributions are encouraged! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Submit a pull request with a clear description of the changes.

Make sure to follow the existing code style and include tests for new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Try It Now

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Now-blue?style=for-the-badge" alt="Download"></a>
</div>

---

## Support

If you encounter any issues or have feature requests, please open an **Issue** on GitHub.

Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```