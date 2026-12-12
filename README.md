# MudRunner‑Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-65a30d?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-4f46e5?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-b45309?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

**MudRunner‑Manager** is a powerful, open‑source utility that simplifies the installation, configuration, and day‑to‑day management of *MudRunner* (the off‑road simulation game) and its associated mods, DLCs, and community‑generated content. Designed for both casual players and advanced enthusiasts, the tool provides a clean, script‑driven workflow that removes the repetitive manual steps traditionally required to keep a MudRunner library up‑to‑date, while also offering a transparent and extensible architecture for developers who wish to tailor the experience to their own needs.

---

## Overview

MudRunner‑Manager was born out of the frustration of manually copying files, editing configuration files, and constantly checking for the latest mod releases. The project consolidates all of those tasks into a single, cross‑platform command‑line interface (CLI) written in Python, with optional graphical front‑ends that can be built on top of the core library.

Key goals of the project are:

* **Reliability** – Every operation is performed atomically, with automatic rollback on failure, ensuring your game installation never ends up in a corrupted state.
* **Transparency** – All actions are logged in a human‑readable format, and the underlying scripts are fully open source, so users can audit exactly what the manager does.
* **Extensibility** – The modular plugin system allows community contributors to add support for new mod repositories, custom validation rules, or alternative deployment strategies without touching the core code.
* **Cross‑Platform Compatibility** – Works on Windows 10/11, macOS 12+, and major Linux distributions (Ubuntu, Fedora, Arch, etc.) with a single code base.

By abstracting the intricacies of file paths, version constraints, and dependency graphs, MudRunner‑Manager lets you focus on what matters most: exploring treacherous terrain and mastering the art of off‑road logistics.

---

## Key Features

- **Automated Mod Discovery & Installation**
 - Scans popular mod hosting sites (e.g., NexusMods, Steam Workshop) via their public APIs.
 - Resolves dependencies between mods, ensuring required libraries are installed in the correct order.
 - Supports bulk operations: install, update, or remove multiple mods with a single command.

- **Version‑Aware Game Patch Management**
 - Detects the currently installed MudRunner version and suggests compatible patches or hot‑fixes.
 - Allows users to maintain multiple game versions side‑by‑side for testing or mod compatibility checks.

- **Configurable Profiles**
 - Create named profiles (e.g., *“Vanilla”*, *“Heavy‑Duty”*, *“Experimental”*) that store sets of enabled mods and configuration overrides.
 - Switch between profiles instantly, with the manager handling all necessary file moves and symlinks.

- **Integrity Verification**
 - Generates SHA‑256 checksums for each installed file and compares them against known-good values.
 - Alerts the user if any file has been altered outside of the manager, helping to prevent accidental corruption.

- **Backup & Restore**
 - One‑click creation of compressed backups of the entire game directory, including user saves, mods, and configuration files.
 - Restore functionality validates backup integrity before overwriting existing data.

- **Plugin Architecture**
 - Core functionality is kept minimal; additional capabilities (e.g., custom mod sources, alternative storage backends) are implemented as plugins.
 - Plugins are discovered automatically from the `plugins/` directory and can be enabled or disabled via the configuration file.

- **Extensive Logging & Diagnostics**
 - Verbose logs written to `logs/mudrunner-manager.log` with timestamps, operation IDs, and detailed error traces.
 - Diagnostic command (`mudmanager diagnose`) produces a system report useful for troubleshooting or when seeking community assistance.

- **Cross‑Platform Path Handling**
 - Uses Python’s `pathlib` to abstract away OS‑specific path separators and case‑sensitivity quirks.
 - Provides a consistent experience whether you run the manager on Windows, macOS, or Linux.

- **User‑Friendly CLI with Auto‑Completion**
 - Built on `argparse` and `argcomplete` to offer tab‑completion for commands, mod names, and profile identifiers.
 - Comprehensive `--help` output for every sub‑command, making it approachable for newcomers.

- **Documentation & Community Support**
 - Full API reference generated with Sphinx, hosted on GitHub Pages.
 - Active Discord server and GitHub Discussions for real‑time help, feature requests, and contribution guidelines.

---

## Configuration

All configuration is stored in a single YAML file located at `~/.mudrunner-manager/config.yml` (or `%APPDATA%\MudRunner-Manager\config.yml` on Windows). The file is created automatically on first run and contains sensible defaults. Below is an annotated example:

```yaml
# Global settings
game:
 # Path to the MudRunner executable. If omitted, the manager will attempt auto‑detection.
 install_path: "C:/Program Files (x86)/Steam/steamapps/common/MudRunner"

# Mod handling
mods:
 # Directory where downloaded mod archives are cached.
 cache_dir: "~/.mudrunner-manager/mod_cache"
 # Preferred source order – the manager will try these sources in sequence.
 sources:
    - name: "NexusMods"
      api_key: "<YOUR_NEXUS_API_KEY>"
    - name: "SteamWorkshop"
      steam_user: "<STEAM_ID>"
 # Automatic update check interval (in days). Set to 0 to disable.
 auto_update_interval: 7

# Profiles
profiles:
 default: "Vanilla"
 # Example of a custom profile
 custom:
    name: "Heavy-Duty"
    enabled_mods:
      - "HeavyTruckPack"
      - "RockyRoads"
    disabled_mods: []

# Backup settings
backup:
 # Where backups are stored.
 location: "~/.mudrunner-manager/backups"
 # Retention policy – keep the most recent N backups.
 retain: 5
 # Compression format (zip or tar.gz)
 format: "zip"

# Logging
logging:
 level: "INFO" # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL
 file: "~/.mudrunner-manager/logs/mudrunner-manager.log"
 rotate: true
 max_size_mb: 10
```

### Editing the Configuration

- **Manual Editing** – Open the file in any text editor. YAML syntax is strict; use spaces (not tabs) for indentation.
- **CLI Helper** – Run `mudmanager config edit` to launch the default editor with the current configuration loaded.
- **Validation** – After editing, run `mudmanager config validate` to ensure the file conforms to the schema. Errors will be reported with line numbers for quick correction.

### Environment Variables

Some settings can be overridden at runtime via environment variables, which is useful for CI pipelines or portable setups:

| Variable | Description |
|----------|-------------|
| `MUDMANAGER_GAME_PATH` | Overrides `game.install_path`. |
| `MUDMANAGER_CACHE_DIR` | Overrides `mods.cache_dir`. |
| `MUDMANAGER_LOG_LEVEL` | Overrides `logging.level`. |
| `MUDMANAGER_PROFILE` | Temporarily selects a profile for the current command. |

---
