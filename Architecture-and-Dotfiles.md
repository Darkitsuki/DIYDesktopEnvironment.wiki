# Architecture and Dotfiles

This page documents the repository structure, Nix Home Manager wiring, AI agent rule layout, 3-layer GitOps and cloud sync pipeline, and kernel/GRUB boot configuration for **DIYDesktopEnvironment**.

## 1. Repository & Home Manager Layout

- **Repository Root:** `$HOME/.config` (`branch: main`), managing an Arch Linux Wayland desktop (`UWSM` + `Hyprland 0.57.2` Lua configuration).
- **Home Manager Flake:** `$HOME/.config/home-manager/flake.nix` and `home.nix` wire dotfiles using `mkOutOfStoreSymlink` (without `recursive = true`) so edits inside `$HOME/.config/home-manager/dotfiles/` take effect immediately without rebuilding the Nix store.
- **Machine-Local / Untracked Overrides:**
  - `machine-config.env` — per-host monitor layout, GPU vendor, battery device, and SD card UUID (`<SD_CARD_UUID>`).
  - Local username override in `home-manager/flake.nix` (kept unstaged; never committed to `main`).
  - Runtime state files such as `pavucontrol.ini`.
- **`.gitignore` Boundaries:**
  - Excludes credential and key material (`rclone/rclone.conf`, `gh/`, `antigravity/*`, `*.pem`, `*.key`).
  - Excludes heavy browser and IDE caches (`BraveSoftware/`, `Antigravity/`, `Code/`, `CurseForge/`, `microsoft-edge/`).

---

## 2. Progressive-Disclosure AI Agent Rules

Agent instructions are organized for minimal context overhead and strict single-source-of-truth maintenance:

| Path | Role | Size Budget |
| :--- | :--- | :--- |
| `.antigravity/rules.md` | Core desktop architecture, hardware invariants, and post-task GitOps contract | `<= 120` lines |
| `.antigravity/rules/hyprland-lua.md` | Hyprland Lua config, keybinds, window/layer rules | `<= 90` lines |
| `.antigravity/rules/quickshell-qml.md` | Quickshell Qt6/QML bar, launcher, snipping overlay | `<= 90` lines |
| `.antigravity/rules/ags-gtk4.md` | AGS v3 / Astal GTK4 panels and TypeScript widgets | `<= 90` lines |
| `.antigravity/rules/nix-systemd-gitops.md` | Home Manager flake, user systemd units, and rclone GitOps | `<= 90` lines |

- **Portable Relative Symlinks:** `AGENTS.md -> .antigravity/rules.md` and `.agents/rules -> ../.antigravity/rules`.
- **Rule Drift Prevention:** Any intentional change to repository layout, keybinds, systemd service topology, or hardware invariants must update the affected rule file(s) in the same scoped Git commit.

---

## 3. 3-Layer GitOps & Cloud Sync (Rclone + Systemd)

### Layer 1: GitHub Version Control

- **Scoped Staging Only:** Stage explicit paths with `git -C "$HOME/.config" add <files>` (never blind `git add -A` or `git add .` so local overrides stay unstaged).
- **Commits & Non-Interactive Push:** Conventional Commits using the repo-local GitHub noreply email, pushed via `GIT_TERMINAL_PROMPT=0 git -C "$HOME/.config" push origin main` (authenticated through `gh auth setup-git`).

### Layer 2: 1-Way Config Backup (`rclone`)

- `rclone-config-sync.service` and `rclone-config-sync.timer` (every 6 hours, plus triggered post-commit) run `$HOME/.local/bin/sync-config-gdrive.sh` to perform a 1-way sync of `$HOME/.config` to `"Google Drive:.config"`.

### Layer 3: 2-Way Google Drive ↔ SD Card Sync (`rclone bisync` + `inotifywait`)

- **Mount & Bisync:** `sd-card-automount.service` mounts the NTFS SD card (`<SD_CARD_UUID>`) via `ntfs-3g`, and `$HOME/.local/bin/mirror-gdrive-sd.sh` runs `rclone bisync` with:
  ```text
  --drive-skip-gdocs --drive-acknowledge-abuse --modify-window 2s --resilient --recover --conflict-resolve newer --conflict-loser num --max-delete 50 --stats 2s
  ```
- **Scheduled Pull & Instant Push:**
  - `rclone-gdrive-sd.timer` periodically pulls remote changes from Google Drive.
  - `rclone-gdrive-sd-watch.service` (`watch-gdrive-sd.sh`) uses `inotifywait` with a 10-second debounce (excluding `/.Trash` and `/Shared Modpack`) to trigger immediate upload on local file changes.
- **Nautilus Integration:**
  - Live GVfs status emblems (`gio set ... metadata::emblems` using `emblem-synchronizing` and `emblem-default`) display sync state directly in Nautilus.
  - A `python-nautilus` context menu extension adds **Sync Google Drive Now** for on-demand manual sync.

### OAuth & System Clock Invariants

- **Google Cloud OAuth Production Mode:** Publish the Google Cloud OAuth app to **In production** (under **Google Auth Platform → Audience**) and run `rclone config reconnect "Google Drive:"` to avoid 7-day `invalid_grant` OAuth expiry.
- **NTP Time Synchronization:** Keep NTP enabled (`timedatectl set-ntp true`) to prevent `rclone` sync failures and build timestamp drift.

---

## 4. Kernel & GRUB Configuration

- **Kernels:** Primary kernel is Arch `linux` (latest) paired with `nvidia-open-dkms`; `linux-lts` is kept installed as a fallback.
- **`/etc/default/grub`:**
  - `GRUB_DISABLE_SUBMENU=y`
  - `GRUB_DEFAULT="Shutdown"`
  - `GRUB_TIMEOUT=30`
- **Custom Boot Entries (`/etc/grub.d/10_arch_custom`):**
  - Defines explicit entries for `Arch Linux (Latest)` and `Arch Linux (LTS)` with `nvidia_drm.modeset=1 nvidia_drm.fbdev=1`.
  - Default generators `10_linux`, `30_os-prober`, and `31_efi_bootnext` are disabled (`chmod -x`) to keep the boot menu clean and deterministic.
