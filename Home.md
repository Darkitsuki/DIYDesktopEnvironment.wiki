# DIYDesktopEnvironment Wiki

Documentation, troubleshooting records, and hardware invariants for **DIYDesktopEnvironment** — an Arch Linux + UWSM + Hyprland (`0.57.2`, Lua configuration) Wayland desktop managed via Home Manager (`$HOME/.config`).

## Stack Overview

| Component | Details |
| :--- | :--- |
| **OS & Session** | Arch Linux + UWSM + Hyprland `0.57.2` (`home-manager/dotfiles/hypr/hyprland.lua`) |
| **Configuration Management** | Nix Home Manager flake (`$HOME/.config/home-manager`) with out-of-store symlinks |
| **Desktop Shell** | Quickshell (Qt6/QML bar, launcher, snipping overlay) + AGS v3 / Astal GTK4 (quick settings, OSD, menus) |
| **Visual Theme** | Catppuccin Mocha + Electric Blue, `Colloid-Catppuccin-Dark` icons |
| **Graphics Architecture** | Dual-GPU Intel Iris Xe (iGPU) + NVIDIA GeForce RTX 3050 Ti Mobile (dGPU, `D3cold` on battery) |

## Wiki Pages

- [[Architecture and Dotfiles|Architecture-and-Dotfiles]] — Repository layout, Home Manager flake wiring, progressive-disclosure AI agent rules, 3-layer GitOps/rclone sync, and kernel/GRUB configuration.
- [[Desktop Shell: Quickshell and AGS|Desktop-Shell-Quickshell-and-AGS]] — Quickshell + AGS v3 architecture split, status bar, Dynamic Island, unified launcher, snipping overlay, control panels, and verification commands.
- [[Theming, SDDM, and Hyprlock|Theming-SDDM-and-Hyprlock]] — Dynamic theming (`matugen` + `awww`), One UI motion system, centralized touchpad/wheel scroll sync, `hyprlock-mocha` SDDM theme, Hyprlock live blur, and `hypridle` policy.
- [[Power, Thermal, and Hardware|Power-Thermal-and-Hardware]] — HP Victus `8A26` 75W GPU TGP unlock, CPU RAPL thermal curve, Max Fan toggle, concurrent 5 GHz `diy-hotspot`, and Intel SOF/PipeWire/BlueZ audio stack.
- [[Gaming and Hybrid GPU Troubleshooting|Gaming-and-Hybrid-GPU-Troubleshooting]] — Diagnosing and fixing cross-GPU PRIME tearing stutter in XWayland dGPU games (`6afa21e`), plus hybrid-GPU Hyprland invariants.
