# Gaming and Hybrid GPU Troubleshooting

This page documents verified troubleshooting findings and runtime invariants for gaming on a hybrid Intel iGPU + NVIDIA dGPU laptop running Hyprland.

## Environment & Hardware Stack

| Item | Value |
| :--- | :--- |
| **System** | HP Victus `8A26` (Intel Core i7-12700H + Intel Iris Xe iGPU + NVIDIA GeForce RTX 3050 Ti Mobile 4GB) |
| **OS & Compositor** | Arch Linux, Hyprland `0.57.2` (Lua config at `$HOME/.config/home-manager/dotfiles/hypr/hyprland.lua`) |
| **DRM Routing** | Dynamic via `$HOME/.config/uwsm/env` (`igpu:dgpu` undocked, `dgpu:igpu` docked on `HDMI-A-2`) |
| **Displays** | Internal `eDP-1` (`1920x1080@144Hz`, `vrrCapable: no`, iGPU-wired) + External `HDMI-A-2` (`1920x1080@180Hz`, dGPU-wired) |

---

## Dynamic Dual-GPU Routing (`1eba1f6`) & PCIe Gen 4 x8 Unlock

- **Hardware Topology:** The HP Victus `8A26` has no hardware MUX switch: `eDP-1` (`144Hz`) is wired to the Intel Iris Xe iGPU, while `HDMI-A-2` (`180Hz`) is wired to the NVIDIA RTX 3050 Ti Mobile dGPU.
- **Session-Start DRM Selection (`$HOME/.config/uwsm/env`):** Inspects `/sys/class/drm/<dgpu_card>-*/status` at login:
  - **Docked (`HDMI-A-2` connected):** Exports `AQ_DRM_DEVICES="/dev/dri/dgpu:/dev/dri/igpu"` for direct 180Hz output without cross-GPU PCIe copies (requires relogin after hotplug/unplug).
  - **Undocked (laptop-only):** Falls back to `AQ_DRM_DEVICES="/dev/dri/igpu:/dev/dri/dgpu"` with Intel Mesa isolation to preserve NVIDIA `D3cold`.
- **PCIe Gen 4 x8 (`16.0 GT/s`, ~15.75 GB/s) & Layer-Shell Fix:**
  - Removed `pcie_aspm=off` from GRUB; `GRUB_CMDLINE_LINUX_DEFAULT` retains `nvidia_drm.modeset=1 nvidia_drm.fbdev=1` (which also eliminates black layer-shell/popup surfaces under `dgpu:igpu`).
  - `/etc/modprobe.d/99-nvidia-rtd3.conf`: sets `NVreg_DynamicPowerManagement=0x02`, `NVreg_EnablePCIeGen3=1`, `PowerMizerDefaultAC=0x1`, and `PowerMizerDefault=0x3`.
  - `/etc/udev/rules.d/80-nvidia-ac-pcie.rules`: sets `/sys/bus/pci/devices/0000:01:00.0/power/control` to `on` on AC (`Mains` `online=1`) and `auto` on battery (`online=0`) so `D3cold` stays intact.

---

## `HDMI-A-2` Auto-HDR & Fullscreen Black-Flicker Fix (`659c22f`)

- **Symptom:** On Hyprland `0.57.2`, default `render:cm_auto_hdr = 1` triggers unintended HDR mode switches during fullscreen video playback in Brave, while `vrr = 2` / `direct_scanout = 2` renegotiate the HDMI link and cause 1–2s black flickers.
- **Fix:** Lock `HDMI-A-2` to `bitdepth = 8`, `cm = "srgb"`, `misc.vrr = 0`, and `render.cm_auto_hdr = 0` on the desktop; toggle HDR explicitly on demand via `$HOME/.local/bin/hypr-hdr-toggle`.

---

## 4GB VRAM Exhaustion & `NVIDIA/open-gpu-kernel-modules#1540` (*Wuthering Waves* on `HDMI-A-2`)

- **Symptom & Upstream Bug:** Under `dgpu:igpu`, desktop processes (Hyprland, Brave, Steam, Quickshell, Kitty) occupy ~484–492 MiB / 4096 MiB before game launch. Heavy DX12 titles (~3.7–3.8 GiB) hit the 4096 MiB ceiling, triggering `Failed to allocate NVKMS memory for GEM object` and kernel-space VA-space B-tree corruption (`NV_ERR_INSERT_DUPLICATE_NAME`, unpatched in `nvidia-open 620.73.04` and `620.85.02`).
- **Per-App iGPU Routing (`$HOME/.local/bin/igpu-run`):** Exporting `DRI_PRIME="pci-0000_00_02_0"` alongside `50_mesa.json`, `MESA_VK_DEVICE_SELECT="8086:46a6!"`, `__GLX_VENDOR_LIBRARY_NAME="mesa"`, and `LIBVA_DRIVER_NAME="iHD"` cleanly offloads Brave to Intel Iris Xe (reducing idle dGPU VRAM from `492 MiB` to `382 MiB`), but produces black windows in `kitty` under `dgpu:igpu` due to cross-GPU DMA-BUF incompatibility.
- **Current Policy:** Use Arch Linux for desktop work and games comfortably under ~3.5 GiB VRAM; use Windows 11 dual-boot (WDDM Shared GPU Memory) for heavy ~4GB DX12 titles on `HDMI-A-2` until `#1540` is resolved upstream.

---

## CurseForge / *RLCraft* (Minecraft 1.12.2) Wrapper (`$HOME/.local/bin/curseforge-nvidia`)

- Removed `__GL_YIELD="USLEEP"` (caused ~200ms PRIME mouse/frame-pacing lag) and `__GL_MaxFramesAllowed=1` (caused camera stutter).
- Enabled P-core pinning (`taskset -cp 0-11 $$` on i7-12700H P-cores), Mesa `Zink` (`10de:25a0!`), `__GL_THREADED_OPTIMIZATIONS=1`, `vblank_mode=0`, `MESA_GLTHREAD=true`, and `5120 MB` G1GC JVM flags.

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
