# Gaming and Hybrid GPU Troubleshooting

This page documents verified troubleshooting findings and runtime invariants for gaming on a hybrid Intel iGPU + NVIDIA dGPU laptop running Hyprland.

## Environment & Hardware Stack

| Item | Value |
| :--- | :--- |
| **System** | HP Victus `8A26` (Intel Core i7-12700H + Intel Iris Xe iGPU + NVIDIA GeForce RTX 3050 Ti Mobile 4GB) |
| **OS & Compositor** | Arch Linux, Hyprland `0.57.2` (Lua config at `$HOME/.config/home-manager/dotfiles/hypr/hyprland.lua`) |
| **DRM Routing** | `AQ_DRM_DEVICES=/dev/dri/igpu:/dev/dri/dgpu` |
| **Internal Panel** | `eDP-1` (`1920x1080@144Hz`, `vrrCapable: no`) |

---

## Hybrid PRIME Tearing Stutter in XWayland dGPU Games (`6afa21e`)

### Symptom

- Severe camera and cursor stutter in XWayland dGPU games (verified on *Wuthering Waves*, `steam_app_3513350`).
- MangoHud reported flat `60 FPS / 16.7 ms` frametimes alongside normal dGPU clocks and power (`P0`, PCIe Gen 4 x8, ~62W).
- The desktop cursor remained smooth and `Xwayland` stayed clean (~63 MB RSS, `0` `/dev/nvidia` mappings).
- Hyprland's main thread spiked to ~48% average CPU over 1 hour.

### Diagnostics & Ruled-Out Causes

The following were tested and ruled out as the primary cause:

- Desktop shell and background daemons (`quickshell`, `ags`, `awww-daemon`)
- Compositor effects and scanout/cursor toggles (`blur`, `render:direct_scanout`, `cursor:no_hardware_cursors`)
- In-game VSync and FPS cap settings
- Switching `eDP-1` to `60Hz` mode (worsened stutter to `58 FPS / 17.2 ms`)
- Kernel/driver regression (`linux 7.3.7`, `nvidia-open-dkms 620.85.02`)

### Root Cause

Enabling `general.allow_tearing = true` together with `immediate = true` on the Steam games window rule caused Hyprland/Aquamarine to attempt cross-GPU asynchronous tearing page flips across the `NVIDIA dGPU -> Intel iGPU` PRIME copy boundary on the non-VRR `eDP-1` panel. This disrupted frame presentation pacing and saturated Hyprland's main thread even while game-side frametimes stayed flat.

### Fix (`6afa21e`)

Applied in `$HOME/.config/home-manager/dotfiles/hypr/hyprland.lua`:

1. Disabled global tearing in `general` (`allow_tearing = false`).
2. Renamed the `steam-games-immediate-tearing` window rule to `steam-games-smooth` and removed `immediate = true`, while keeping `no_blur = true`, `no_anim = true`, and `no_shadow = true`.

```diff
--- a/home-manager/dotfiles/hypr/hyprland.lua
+++ b/home-manager/dotfiles/hypr/hyprland.lua
@@ -188,7 +188,7 @@ hl.config({
         resize_on_border = true,
 
         -- Please see https://wiki.hypr.land/Configuring/Advanced-and-Cool/Tearing/ before you turn this on
-        allow_tearing = true,
+        allow_tearing = false,
 
         layout = "dwindle",
     },
@@ -629,9 +629,8 @@ hl.window_rule({
 })
 
 hl.window_rule({
-    name = "steam-games-immediate-tearing",
+    name = "steam-games-smooth",
     match = { class = "^(steam_app_.*|gamescope|\\.gamescope-wrapped|.*\\.exe)$" },
-    immediate = true,
     no_blur = true,
     no_anim = true,
     no_shadow = true,
```

### Verification

- **Live toggle:** Running `hyprctl eval 'hl.config({ ["general.allow_tearing"] = false })'` resolved the camera/cursor stutter immediately.
- **Post-reload checks:**
  - `luac -p` exited `0` (valid Lua syntax).
  - `hyprctl getoption general:allow_tearing` returned `bool: false` (`set: true`).
  - `hyprctl configerrors` returned empty output.

---

## Hybrid-GPU & Hyprland Invariants

| Invariant | Requirement | Reason |
| :--- | :--- | :--- |
| **iGPU-first DRM routing & `D3cold`** | Keep `AQ_DRM_DEVICES=/dev/dri/igpu:/dev/dri/dgpu` and `0` background process handles on `/dev/nvidia*`. | Allows the RTX 3050 Ti dGPU to enter `D3cold` when idle / undocked. |
| **Proton Wayland driver** | Keep `PROTON_ENABLE_WAYLAND=1` **OFF** for dGPU games on Hyprland. | Triggers `SIGABRT` in `libgallium` on this hybrid setup. |
| **DLSS Wine DLL overrides** | Keep `nvngx=n,b` **OUT** of `WINEDLLOVERRIDES`; only use `nvngx_dlss=n,b`. | Avoids breaking NVIDIA NGX initialization under Proton. |
