# gdrive-sync

Bidirectional sync between a local Linux directory and Google Drive — managed by a single interactive Bash script.

This tool uses [rclone bisync](https://rclone.org/bisync/), [inotify-tools](https://github.com/inotify-tools/inotify-tools), `systemd`, and `cron` to keep a local folder and a Google Drive folder continuously in sync. Local changes are pushed within seconds; remote changes are pulled on a configurable schedule.

```text
Local file saved  ──►  inotify detects  ──►  debounce (5s)  ──►  rclone bisync  ──►  Drive updated
Cron runs (N min) ──►  rclone bisync    ──►  Local directory updated
```

---

## Features

- **Single file, zero manual dependencies** — one `.sh` script that checks and installs `rclone` and `inotify-tools` automatically.
- **Interactive menu** — add, list, edit, remove, and monitor sync profiles without memorizing CLI flags.
- **Bidirectional sync** — full local ↔ Google Drive synchronization via `rclone bisync`.
- **Instant push (Local → Drive)** — `inotifywait` monitors changes in real time with a 5-second debounce window.
- **Scheduled pull (Drive → Local)** — `cron` pulls remote changes at your chosen interval.
- **Safe conflict resolution** — newest file wins (`--conflict-resolve newer`); older versions are renamed and preserved.
- **Lock & debounce protection** — prevents overlapping runs and Google API rate-limit issues.
- **Automatic log rotation** — logs rotate automatically at 50 MB.
- **Systemd service management** — watcher services persist across reboots and are controlled via `systemctl --user`.
- **Multiple profiles** — manage multiple independent local/Drive folder pairs at once.
- **User-level security** — runs as a regular user (never as root) with isolated cache and hardened `systemd` permissions.

---

## System Requirements

| Requirement | Notes |
|---|---|
| **Operating System** | Fedora 38+, Ubuntu 20.04+, Debian 11+, or any Linux distro with `systemd` |
| **Bash** | Version 4.4+ |
| **Internet Access** | Required for Google Drive API communication |
| **Google Account** | With access to the target Drive folder |
| **Google Cloud Project** | Free tier — see the [Google API credentials setup guide](#google-api-credentials-setup) below |

Secondary dependencies (`rclone`, `inotify-tools`, `curl`) are verified and installed automatically on first run.

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/marcos-data-engineer/gdrive-sync.git
cd gdrive-sync

# Make the script executable
chmod +x gdrive-sync.sh

# Launch the interactive manager
./gdrive-sync.sh
```

Before adding your first sync profile, create your Google API credentials following the steps below.

---

## Google API Credentials Setup

You need a **Client ID** and **Client Secret** from a "Desktop App" OAuth client in Google Cloud Console so `rclone` can connect to your Google Drive account.

1. **Create a Google Cloud Project** at [Google Cloud Console](https://console.cloud.google.com/) (e.g. `gdrive-sync`).
2. **Enable Google Drive API** at **APIs & Services → Library** (`https://console.cloud.google.com/apis/library`).
3. **Configure OAuth Consent Screen** at `https://console.cloud.google.com/apis/credentials/consent`:
   - User Type: **External**
   - Add scope `.../auth/drive`
   - Add your Gmail / Google Workspace email under **Test users**.
4. **Create Client ID and Client Secret** at `https://console.cloud.google.com/apis/credentials` (**+ Create Credentials → OAuth client ID → Desktop app**).
5. **Copy the Target Drive Folder ID** from the end of the Google Drive URL after `/folders/`:
   ```text
   https://drive.google.com/drive/folders/1aBcDeFgHiJkLmNoPqRsTuVwXyZ012345
                                           └───────────── Folder ID ─────────────┘
   ```
6. **Run the script** and choose `1) Add new sync`:
   ```bash
   ./gdrive-sync.sh
   ```

---

## Usage

### Interactive Menu
```bash
./gdrive-sync.sh
```

### Non-Interactive CLI Commands
```bash
# Quick status check
./gdrive-sync.sh --status

# Test Google Drive connection for a specific profile
./gdrive-sync.sh --test-drive my-docs

# Dry-run simulation
./gdrive-sync.sh --dry-run

# Verbose diagnostics
./gdrive-sync.sh -v

# Help and version
./gdrive-sync.sh --help
./gdrive-sync.sh --version
```

### Managing Services via Systemd
```bash
systemctl --user status gdrive-sync-my-docs
systemctl --user stop gdrive-sync-my-docs
systemctl --user restart gdrive-sync-my-docs
journalctl --user -u gdrive-sync-my-docs -f
```

---

## Conflict Resolution

When the same file is modified on both sides between sync cycles:
- The most recently modified file is kept (`--conflict-resolve newer`).
- The older version is preserved with a numeric suffix (`--conflict-loser num`), e.g. `report.docx.conflict1`.
- No change is overwritten without an automatic backup.

---

## License

Licensed under the MIT License — see [LICENSE](LICENSE) for details.
