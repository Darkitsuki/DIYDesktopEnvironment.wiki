# Desktop Shell: Quickshell and AGS

This page documents the dual-shell architecture combining **Quickshell** (Qt6/QML) and **AGS v3** (Astal GTK4 / TypeScript), along with motion design, interactive panels, and verification commands.

## 1. Architecture Split & Dual-GPU Invariant

| Layer | Runtime & Service | Responsibilities |
| :--- | :--- | :--- |
| **Quickshell** | Quickshell `0.3.2` / Qt `6.12.1` (`quickshell.service`) | Multi-monitor status bar (`BarWindow.qml`), unified app/clipboard launcher (`LauncherPopup.qml`), Snipping Tool overlay, Dynamic Island media visualizer (`MprisWidget.qml`), shared morphing popout (`BarPopoutHost.qml`), and edge hover drawers (`RightEdgeRail.qml`, `BottomEdgeDock.qml`). |
| **AGS v3** | Astal GTK4 / TypeScript (`ags.service`) | IPC-toggled interactive control panels (`quick-settings`, `audio-menu`, `power-menu`, `osd`, `perf-overlay`) paired with a full-screen `Backdrop.tsx` (`Astal.Layer.TOP`) that dismisses open popups on outside click or scroll. |
| **Rollback Target** | `waybar.service` (disabled) | Legacy status bar dotfiles remain intact for instant rollback if needed. |

### Dual-GPU `D3cold` Invariant

- `quickshell.service` pins rendering to the Intel Iris Xe iGPU via:
  - `MESA_VK_DEVICE_SELECT=8086:46a6!`
  - `__EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json`
  - `QT_QPA_PLATFORMTHEME=gtk3` and Nix `XDG_DATA_DIRS` (for `Colloid-Catppuccin-Dark` icon resolution).
- Both `quickshell` and `ags` must maintain **0 open handles** on `/dev/nvidia*` and `/dev/dri/renderD129` so the NVIDIA RTX 3050 Ti can enter `D3cold`.

---

## 2. Quickshell Status Bar, Motion & Popouts

- **Render & Motion Pipeline:**
  - Runs with `QSG_RENDER_LOOP=threaded` and `QS_DROP_EXPENSIVE_FONTS=1`.
  - `LazyTransitionLoader.qml` mounts popup QML trees on open and destroys them after fade-out to keep idle memory minimal.
  - Uses pure-QML Spatial vs. Effects Bezier curves (`Theme.qml`, `Anim.qml`, `CAnim.qml`).
- **Top Bar (`BarWindow.qml`, namespace `quickshell-bar`):**
  - Transparent outer bar (`barHeight: 30`, `pillHeight: 28`, `barMargin: 8`, `reserved: [0, 38, 0, 0]`) hosting floating Catppuccin Mocha + Electric Blue pills matching Hyprland's `decoration.rounding = 14`.
- **Workspaces (`WorkspacesWidget.qml`, `WorkspacePopout.qml`, `ws-glide.sh`):**
  - Event-driven window inventory showing up to 3 Nerd Font app icons plus a `+N` overflow counter.
  - Dedicated `special:magic` scratchpad pill, hover window preview popout, and cancellation-safe stepped workspace glide (`SUPER + [0-9]`).
- **Dynamic Island Media (`MprisWidget.qml`):**
  - 32-bar mono bottom-aligned `cava` visualizer (`60fps`, `35Hz–16kHz`) that automatically stops when paused or idle.
  - Morphs in place on hover into a full media card with album art, seek bar, `-10s / +10s` seek fallback for Chromium/Brave, active players switcher, and recent tracks.
- **Status Cluster & Shared Popout (`StatusCluster.qml`, `BarPopoutHost.qml`):**
  - Displays ENG/VIE `fcitx5` input badge, vector `WifiSignalIcon` with live network throughput, Drive Sync status (`waybar-gdrive-sync`), PipeWire audio, UPower battery, and SystemTray with Nerd Font fallback glyphs.
  - `BarPopoutHost.qml` provides a shared morphing popout container that transitions smoothly between Drive Sync and Calendar views.
- **Edge Drawers (`RightEdgeRail.qml`, `BottomEdgeDock.qml`):**
  - 4px edge hover sensors (automatically disabled during fullscreen windows) exposing quick volume, settings, lock, power, and utility controls.

---

## 3. Unified `LauncherPopup.qml` & Snipping Tool

### Unified Launcher (`quickshell-launcher`)

- **Keybinds:**
  - `SUPER + R` — Applications mode.
  - `SUPER + SHIFT + V` — Clipboard history mode via `cliphist` (or prefix search with `cb `). Keeps `SUPER + V` dedicated to toggling window floating.
- **Capabilities:**
  - List and Grid views (`Ctrl + G`), inline safe calculator, pin/drag window mode, full-bleed image preview grid for clipboard images, and right-click context menus.
  - Persistent launch-workspace tracking using `hl.dsp.exec_cmd(..., { workspace = "<wsId> silent" })` so launched apps land on the originating workspace.

### Snipping Tool (`SUPER + SHIFT + S`)

- 4-mode floating capture bar (`region`, `window`, `screen`, `full`) powered by `hypr-screenshot`, `grim`, and `wl-clipboard`.
- Persists the last selected capture mode across invocations.
- Cleanly cancels drags smaller than `8px`, `Esc`, or right-click without writing to the clipboard.

---

## 4. AGS v3 Panels (`home-manager/dotfiles/ags/`)

- **`quick-settings` (380px):**
  - **Header:** System uptime, battery readout, and quick actions (snip, reload, power).
  - **Quick Toggles:** Wi-Fi, Bluetooth, Power Profile, HDR (`HDMI-A-2`), Do Not Disturb (DND), Max Fan (`diy-fan-boost`), and Hotspot (`diy-hotspot`).
  - **Sliders (4):** Speaker volume, Microphone volume, `eDP-1` backlight (`brightnessctl`), and external `HDMI-A-2` brightness (`ddcutil` with 150ms debounce).
  - **Media Card:** Embedded MPRIS playback controls.
- **`power-menu`:**
  - Native AGS popup (replaced Wofi due to GTK3 `GtkFlowBox` hover limitations).
  - Actions: UWSM-aware `Logout` (`uwsm stop` with `hl.dsp.exit()` fallback), `Lock`, `Suspend`, `Hibernate`, `Reboot`, and `Shutdown`.
- **`perf-overlay`:**
  - Click-through performance overlay toggled via `ALT + R`.

---

## 5. Verification Commands

### QML Lint Check
```bash
/usr/lib/qt6/bin/qmllint -I /usr/lib/qt6/qml \
  "$HOME/.config/home-manager/dotfiles/quickshell/shell.qml" \
  "$HOME/.config/home-manager/dotfiles/quickshell/Theme.qml" \
  "$HOME/.config/home-manager/dotfiles/quickshell/widgets/"*.qml
```

### Dual-GPU `D3cold` Handle Check (Must Report `CLEAN`)
```bash
lsof /dev/nvidia* /dev/dri/renderD129 2>/dev/null | grep -iE "quickshell|ags|gjs" || echo "CLEAN"
```

### User Service Health Check
```bash
systemctl --user status quickshell.service ags.service --no-pager
```
