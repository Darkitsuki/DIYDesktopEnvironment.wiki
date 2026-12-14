# Local AI and Tooling

This page documents local CUDA LLM serving via Ollama, realistic 4GB VRAM local-vs-cloud coding agent trade-offs, dual-boot NTFS storage reliability, and routine maintenance commands.

## 1. Ollama CUDA (`ollama-cuda` + `ollama.service`)

- **Package & Acceleration:** Installed from Arch `[extra]` (`ollama-cuda`, CUDA 13.5 on NVIDIA GeForce RTX 3050 Ti Mobile 4GB).
- **Systemd Drop-In (`/etc/systemd/system/ollama.service.d/override.conf`):**
  ```ini
  [Service]
  Environment="OLLAMA_FLASH_ATTENTION=1"
  Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
  Environment="OLLAMA_CONTEXT_LENGTH=16384"
  Environment="OLLAMA_KEEP_ALIVE=3m"
  Environment="OLLAMA_HOST=127.0.0.1:11434"
  ```
  `OLLAMA_CONTEXT_LENGTH=16384` paired with Flash Attention and `q8_0` KV cache keeps VRAM usage around ~3.5 GiB.
- **OpenCode Local Provider:** Configured at `$HOME/.config/opencode/opencode.json` pointing to `baseURL: "http://127.0.0.1:11434/v1"`.
- **Git & Backup Exclusions:** `opencode/service.json` and `opencode/node_modules/` are excluded in both `.gitignore` and `rclone/config-backup-exclude.txt`.

---

## 2. Local vs. Cloud AI Coding Agent Benchmarks (4GB VRAM Reality Check)

| Execution Mode | Observed Throughput | Best Fit |
| :--- | :--- | :--- |
| **Local (`qwen3:4b` / `qwen3:8b`, 16K ctx on 4GB VRAM)** | ~5.3–8.5 tok/s | Fast offline chat and single-file edits; prone to tool/workdir errors on long multi-step agent loops. |
| **Cloud / Free Models (`agy` Antigravity CLI / OpenCode)** | ~94–99 tok/s | Multi-step repository and dotfiles automation, always paired with mandatory post-edit verification (`luac -p`, `hyprctl configerrors`, `qmllint`, `lsof /dev/nvidia*`). |

---

## 3. Dual-Boot NTFS Storage (`udisks2` + Windows `powercfg`)

- **Arch Linux (`/etc/udisks2/mount_options.conf`):**
  ```ini
  [defaults]
  ntfs_drivers=ntfs-3g,ntfs3
  ```
  Restart `udisks2.service` so Nautilus prioritizes `ntfs-3g` over kernel `ntfs3`, preventing mount failures on dirty-bit or `$LogFile` NTFS volumes.
- **Windows 11 (Admin Command Prompt):**
  - Run `powercfg /h off` to disable Fast Startup / Hibernation so Windows cleanly releases NTFS partitions on shutdown.
  - Run `chkdsk /f <DRIVE>:` if an NTFS volume was previously flagged dirty.

---

## 4. Quick Maintenance Commands

- **Inspect GPU Offload & Release VRAM:**
  ```bash
  ollama ps
  ollama stop <model>
  ```
- **Safe Stale Pacman Lock Cleanup** (only after confirming `pgrep -af "pacman|yay|paru"` returns empty):
  ```bash
  pgrep -af "pacman|yay|paru" || sudo rm -f /var/lib/pacman/db.lck
  ```
