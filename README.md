# Backfirewall‑SaveManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0369a1?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0f766e?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-ea580c?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-16a34a?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-7c3aed?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

Backfirewall‑SaveManager is a robust, cross‑platform tool designed to streamline the management of game save files. Whether you’re a casual player looking to keep your progress safe or a developer wanting to automate save‑file handling for multiple titles, this repository provides a clean, well‑documented solution that integrates seamlessly with modern CI/CD pipelines, cloud storage services, and local backup strategies.

> **Why Backfirewall‑SaveManager?**
> Many games lack a unified mechanism to export, import, or version‑control save data. Manual copying is error‑prone, and accidental deletion can erase months of progress. Backfirewall‑SaveManager offers a consistent interface, automated versioning, and secure storage options so that you never lose a checkpoint again.

---

## Overview

At its core, Backfirewall‑SaveManager is a lightweight, Python‑based command‑line utility that:

1. **Detects** the installation directory of supported games by inspecting common paths or custom user input.
2. **Identifies** all save‑file formats used by those games, including JSON, XML, binary, and encrypted containers.
3. **Backs up** each save file to a local archive, a network share, or a cloud bucket (AWS S3, Google Cloud Storage, Azure Blob).
4. **Version‑controls** backups using Git‑like commit semantics, enabling easy roll‑back to previous states.
5. **Synchronizes** between multiple machines, ensuring that the same progress is available across your PC, laptop, or cloud‑hosted instance.

The project is intentionally modular: each component (file discovery, archiving, storage, versioning) can be swapped or extended without touching the rest of the codebase. The documentation below walks through installation, configuration, and typical usage scenarios, as well as troubleshooting tips and frequently asked questions.

---

## Key Features

- **Cross‑Platform Compatibility**
 Works on Windows, macOS, and Linux with minimal dependencies.

- **Extensible Save‑File Discovery**
 Built‑in support for over 30 popular titles; add new games by editing a JSON manifest.

- **Secure Storage Options**
 Local encrypted archives (`zip` with AES‑256), network shares via SMB or NFS, and cloud buckets with optional server‑side encryption.

- **Automatic Versioning**
 Every backup is tagged with a timestamp and optional commit message. History can be inspected with `bm status` and rolled back with `bm rollback`.

- **CLI & API**
 A friendly command‑line interface for manual operations and a Python API for integration into scripts or game‑modding tools.

- **Health‑Check & Validation**
 After each backup, the tool verifies file integrity using SHA‑256 checksums and logs any discrepancies.

- **Configuration‑Driven**
 All settings are stored in a single, human‑readable `bmconfig.yaml` file, including paths, cloud credentials, and custom hooks.

- **Automated Scheduling**
 Use `cron`, `systemd timers`, or Windows Task Scheduler to run periodic backups without manual intervention.

- **Minimal Footprint**
 The package installs under 5 MiB and has no heavy runtime dependencies beyond the standard library and `pyyaml`.

- **Open Source & Community‑Driven**
 Contributions are welcome; the repository follows a clear contribution guide, code of conduct, and semantic versioning.

---

## Configuration

Backfirewall‑SaveManager uses a YAML configuration file located at `$HOME/.backfirewall/bmconfig.yaml` (Linux/macOS) or `C:\Users\<User>\.backfirewall\bmconfig.yaml` (Windows). The file is created automatically on first run. Below is a full example with comments:

```yaml
# bmconfig.yaml – Backfirewall‑SaveManager configuration

# ------------------------------------------------------------------
# General Settings
# ------------------------------------------------------------------
logging:
 level: INFO # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL
 file: /var/log/bm.log # Optional: leave empty to log only to console

# ------------------------------------------------------------------
# Game Discovery
# ------------------------------------------------------------------
games:
 - name: "The Witcher 3"
    search_paths:
      - C:\Program Files\GOG Galaxy\Games\The Witcher 3\profile
      - /home/user/.local/share/Steam/steamapps/common/The Witcher 3
    file_patterns:
      - "*.save"
      - "*.wlmp"
 - name: "Stardew Valley"
    search_paths:
      - C:\Users\%USERNAME%\AppData\Roaming\StardewValley
    file_patterns:
      - "*.sav"
      - "*.backup"

# ------------------------------------------------------------------
# Storage Backends
# ------------------------------------------------------------------
storage:
 local:
    enabled: true
    path: /home/user/backups
    encryption:
      enabled: true
      method: AES-256
      key_env: BM_LOCAL_KEY   # Environment variable containing the key
 s3:
    enabled: true
    bucket: bm-backups
    region: us-east-1
    access_key: ${AWS_ACCESS_KEY_ID}
    secret_key: ${AWS_SECRET_ACCESS_KEY}
    encryption:
      enabled: true
      server_side: true

# ------------------------------------------------------------------
# Scheduling
# ------------------------------------------------------------------
schedule:
 enabled: true
 frequency: "0 3 * * *" # Cron expression: every day at 03:00 UTC

# ------------------------------------------------------------------
# Hooks
# ------------------------------------------------------------------
hooks:
 pre_backup:
    - /usr/local/bin/cleanup_saves.sh
 post_backup:
    - echo "Backup finished for ${GAME_NAME}"
```

### Environment Variables

- `BM_LOCAL_KEY`: 32‑byte hex string used for local AES‑256 encryption.
- `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`: Credentials for S3.
- `GOOGLE_APPLICATION_CREDENTIALS`: Path to a GCP JSON key file for Google Cloud Storage.

### Customizing the Manifest

If your game is not listed, create a new entry under `games`. Specify all possible paths where the game stores its saves, and use glob patterns to match file names. The tool will recursively search each path and include every match in the backup set.

---

## Usage

Backfirewall‑SaveManager is invoked via the `bm` command. Below is a full walkthrough of typical operations.

### 1. Installation

```bash
# Using pip
pip install backfirewall-save-manager
```

Alternatively, clone the repository and run:

```bash
git clone https://github.com/Backfirewall/Backfirewall-SaveManager.git
cd Backfirewall-SaveManager
pip install .
```

### 2. Initial Setup

On first run, the configuration file is generated. Inspect it and adjust paths or credentials as needed.

```bash
bm init
```

### 3. Manual Backup

```bash
bm backup --game "The Witcher 3"
```

This command will:

1. Discover all save files in the defined paths.
2. Create a timestamped archive (e.g., `witcher3_20240609T030000.zip`).
3. Store the archive locally and upload it to S3.
4. Commit the backup entry to the local versioning store.

### 4. List Backups

```bash
bm list
```

Displays a table of all backups, including game name, timestamp, size, and storage location.

### 5. Rollback

```bash
bm rollback --game "Stardew Valley" --to "20240608T150000"
```

Restores the save files from the specified backup timestamp. The tool will overwrite the existing files and log the operation.

### 6. Status & Health

```bash
bm status
```

Shows the latest backup status, checksum verification results, and any pending errors.

### 7. Scheduling

If you enabled scheduling in the config, the tool will automatically run according to the cron expression. For manual scheduling, you can also use:

```bash
bm schedule --add "0 2 * * *"
```

### 8. API Usage

```python
from backfirewall import manager

mgr = manager.BackupManager()
mgr.backup(game_name="The Witcher 3")
```

The API mirrors the CLI commands and can be integrated into scripts or CI pipelines.

---
