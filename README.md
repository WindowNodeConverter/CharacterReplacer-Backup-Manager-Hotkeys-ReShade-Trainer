# CharacterReplacer‑Backup‑Manager‑Hotkeys‑ReShade‑Trainer

**Author:** WindowNodeConverter

**Category:** Games, Trainers & Mods

---

## Overview

`CharacterReplacer-Backup-Manager-Hotkeys-ReShade-Trainer` is an open‑source toolkit that helps gamers keep their save files safe, assign custom hotkeys, and apply ReShade presets without risking corrupted data. The project bundles three core functions into a single, easy‑to‑use application:

1. **Save backup** – create, restore, and version game saves automatically.
2. **Hotkey manager** – bind actions (e.g., load backup, toggle ReShade) to user‑defined keys.
3. **ReShade integration** – switch between preset files on the fly, ensuring a stable visual experience.

All components run locally and do not modify the original game files unless you explicitly confirm an action.

---

## Features

| Category | Description |
|----------|-------------|
| **Save backup** | • One‑click backup of current save folder<br>• Incremental versioning with timestamps<br>• Restore any previous backup safely |
| **Hotkey manager** | • Customizable key bindings for each action<br>• Support for keyboard, mouse and gamepad inputs<br>• Real‑time feedback in the overlay |
| **ReShade control** | • Load any ReShade preset instantly<br>• Auto‑reload when preset files change<br>• Compatibility with most DirectX/OpenGL titles |
| **Cross‑platform** | Works on Windows 10/11 and Linux (via Wine). |
| **Open source** | Licensed under MIT – contributions welcome. |
| **Automation** | Scriptable CLI for advanced users and batch operations. |

---

## Installation

1. Download the latest release from the **Setup Page**:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. (Optional) Add the folder to your system `PATH` to run the CLI from any terminal.

---

## Quick Start

```bash
# Open the graphical interface
chr-backup-manager

# Create a backup of the game "MyAdventure"
chr-backup-manager --game MyAdventure --backup

# List available backups
chr-backup-manager --game MyAdventure --list

# Restore the most recent backup
chr-backup-manager --game MyAdventure --restore latest

# Assign a hotkey to toggle a ReShade preset
chr-hotkey --set "Ctrl+Alt+R" --action "reshade:toggle:MyPreset"
```

For a full list of commands, run `chr-backup-manager --help` or consult the **Documentation** folder included in the download.

---

### Example `config.yaml`

```yaml
games:
 MyAdventure:
    save_path: "C:/Users/Player/Documents/MyAdventure/Saves"
    backup_dir: "C:/Backups/MyAdventure"
hotkeys:
 toggle_reshade:
    keys: "Ctrl+Alt+R"
    preset: "MyPreset"
 create_backup:
    keys: "Ctrl+Shift+B"
    action: "backup"
reshade:
 presets_dir: "C:/ReShade/Presets"
 default_preset: "Default"
```

Edit the file with any text editor, then restart the application for changes to take effect.

---

## Contributing

Contributions are encouraged! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

See `CONTRIBUTING.md` for detailed guidelines and code style conventions.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support & Contact

If you encounter bugs or have feature requests, please open an **Issue** on GitHub. For general questions, you can reach the author via the repository’s **Discussions** tab.

Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```