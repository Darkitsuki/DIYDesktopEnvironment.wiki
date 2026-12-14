# Theming, SDDM, and Hyprlock

This page documents the dynamic wallpaper/palette pipeline (`matugen` + `awww`), the unified One UI motion system, centralized touchpad/wheel scroll calibration, the `hyprlock-mocha` SDDM theme, Hyprlock live blur, and the `hypridle` policy.

## 1. Dynamic Theming (`matugen 4.2.0` + `awww 0.12.1`)

- **Wallpaper Daemon (`swww-daemon.service`):**
  - Runs `/usr/bin/awww-daemon` pinned to the Intel Iris Xe iGPU via `MESA_VK_DEVICE_SELECT=8086:46a6!` and `__EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json`, maintaining **0 dGPU handles** on `/dev/nvidia*` and `/dev/dri/renderD129`.
  - Replaces `hyprpaper` (whose configuration remains intact as a rollback target).
- **GitOps Cache Isolation:**
  - All generated palette artifacts live under `$HOME/.cache/diy-theme/` so dynamic theme updates never dirty the Git repository:
    `state.json`, `queue.txt`, `colors.json`, `hyprland-colors.lua`, `ags-colors.css`, `gtk-colors.css`, `kitty-colors.conf`, `hyprlock-colors.conf`, `hyprtoolkit-colors.conf`, and `btop.theme`.
  - Templates live in `$HOME/.config/home-manager/dotfiles/matugen/config.toml` (non-interactive `matugen 4.2.0` requires `--source-color-index 0`).
- **Orchestrator (`$HOME/.config/home-manager/dotfiles/hypr/scripts/diy-theme-apply.sh`):**
  - Supported flags: `--wallpaper`, `--mode <dynamic|static>` (`static` restores Catppuccin Mocha + Electric Blue), `--scheme <scheme-tonal-spot|scheme-fidelity|scheme-vibrant>`, `--next`, `--auto-rotate <on|off>`, `--interval <30s|1m|15m|30m|1h|3h>`, `--transition-origin <cursor|random>`, and `--init`.
- **Live Reload Across Consumers:**
  - **Quickshell:** `Theme.qml` watches `colors.json` via `FileView`, computes WCAG-compliant `accentForeground`, and transitions smoothly with a 5-second `ColorAnimation`.
  - **Hyprland:** `pcall(dofile, ...)` paired with `hyprctl eval "hl.config(...)"`.
  - **AGS v3:** `ags request reload-css`.
  - **GTK3 / GTK4:** CSS `@import` referencing `$HOME/.cache/diy-theme/gtk-colors.css` (note: keep CSS import path pointed at the cache file).
  - **Kitty:** `include ~/.cache/diy-theme/kitty-colors.conf` reloaded via `SIGUSR1`.
  - **`btop`:** `diy-theme.theme` symlink reloaded via `SIGUSR2`.
- **Multi-Monitor Grow Sync & Auto-Rotate (`diy-wallpaper-rotate.timer`):**
  - Uses linear bezier `0,0,1,1` with arrival-delay compensation to account for `awww` negative-axis clamping across monitors.
  - Fullscreen/gaming guard (`cb61f22`) checks `gamemoded -s | grep -qi "gamemode is active"` rather than `pgrep -x gamemoded`, because `gamemoded` runs persistently as an inactive D-Bus daemon.
  - Interactive control lives in `WallpaperPicker.qml` (`SUPER + W`).

---

## 2. One UI Motion System (5-Layer Zero-Overshoot Curves)

A unified zero-overshoot deceleration curve, `oneUiGlide` (`cubic-bezier(0.22, 1.0, 0.36, 1.0)`), is applied across five UI layers:

| Layer | Implementation |
| :--- | :--- |
| **Hyprland** | `windows`, `workspaces` slide, and directional layer rules (`slide top` for AGS menus, `slide bottom` for OSD, `popin 86%` for launcher) |
| **Quickshell** | `Easing.OutQuint` in `Theme.qml`, `Anim.qml`, and `CAnim.qml` |
| **AGS v3** | `style.css` transition curves |
| **Kitty** | `cursor_trail 1`, `sync_to_monitor yes`, `momentum_scroll 0.96` |
| **Hyprlock** | Matching zero-overshoot fade/input animations |

---

## 3. Centralized Touchpad & Wheel Scroll Sync (`e5c1eef` / `cf755f7`)

- **Compositor Rules (`hypr/scroll-sync.lua`):**
  - Sets `input.scroll_factor = 1.0`, `input.touchpad.scroll_factor = 0.5`, and `input.touchpad.natural_scroll = true` so physical mouse wheels remain unaffected (`1.0`).
  - Applies per-app `scroll_touchpad` window rules for Chromium/Electron, Firefox, and terminals while GTK/Qt applications inherit `0.50`.
- **Quickshell Normalization (`quickshell/Theme.qml`):**
  - `consumeWheelStep(state, wheel)` accumulates smooth touchpad deltas up to `wheelStepThreshold: 120`.
  - Ignores horizontal swipes (`angleDelta.y === 0`), detects Wayland touchpad wheel events (`(wheel.pixelDelta.y !== 0) || (Math.abs(dy) % 120 !== 0)`), and aligns scroll direction across audio and workspace pills.

---

## 4. SDDM `hyprlock-mocha` & Hyprlock Live Blur (`03a9c7a`, `0de9f6f`)

- **SDDM Theme (`hyprlock-mocha`):**
  - Standalone Qt6 QML SDDM theme backed up in `$HOME/.config/sddm/themes/hyprlock-mocha/` and deployed via `$HOME/.config/sddm/install-theme.sh --enable` to `/usr/share/sddm/themes/hyprlock-mocha`.
  - Preserves `SilentSDDM` intact as a rollback target, keeps `DisplayServer=x11`, and retains PAM `gnome-keyring` unlock.
  - Matches `hyprlock.conf` 1:1 (fade-on-empty passphrase pill, blank cursor, and 6 Bézier animations).
- **Hyprlock Live Blurred Backdrop:**
  - Enabled with `misc.session_lock_xray = true` and `misc.session_lock_blur = true` in `hyprland.lua`, paired with `disable_screencopy = true` and an empty `path =` in `hyprlock.conf`.
- **Smart Multi-Monitor Lock Wrapper (`hypr/scripts/hyprlock-smart.sh`):**
  - Targets the active external monitor (`$primary_monitor`) for clock, date, and user labels while leaving `background` and `input-field` (`fade_on_empty = true`) monitor-agnostic so unplugging `HDMI-A-2` never causes blind passphrase entry.
  - Invoked uniformly across `SUPER + L`, `hypridle`, AGS, and Quickshell.

---

## 5. `hypridle` Policy (`48aeec9`)

- **Enabled Timers:**
  - **150s:** Dim laptop panel backlight (`brightnessctl -s set 15`, restored via `brightnessctl -r`).
  - **300s:** Lock session (`loginctl lock-session` → `hyprlock-smart.sh`).
- **Disabled Automatic Power-Off Timers:**
  - Automatic DPMS off (330s) and automatic suspend (1800s) are disabled to avoid external monitor disconnects and unintended sleeps.
  - Manual suspend hooks remain active via `before_sleep_cmd` and `after_sleep_cmd = hyprctl dispatch dpms on`.
