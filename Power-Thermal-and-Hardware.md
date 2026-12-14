# Power, Thermal, and Hardware

This page documents hardware-specific power delivery, CPU thermal regulation, fan control, concurrent 5 GHz Wi-Fi hotspot networking, and audio stack configuration for the **HP Victus `8A26`** (Intel Core i7-12700H + Intel Iris Xe + NVIDIA GeForce RTX 3050 Ti Mobile + Intel AX211).

## 1. HP Victus `8A26` 75W GPU TGP Unlock (`victus-8a26-perf-sync.service`)

### Root Cause

On Linux `< 7.4`, `hp-wmi` exposes `platform_profile=performance` but does not include board `8A26` in its WMI performance command table (the upstream fix, commit `42ae226dee4e`, lands in Linux `7.4`). Without it, the RTX 3050 Ti Mobile remains capped at `60W` instead of unlocking its `75W` AC Dynamic Boost budget.

### Temporary Bridge

- `/usr/local/bin/victus-8a26-perf-sync` paired with `acpi_call-dkms` listens to:
  - `power-profiles-daemon` D-Bus `PropertiesChanged`
  - `systemd-logind` `PrepareForSleep`
  - `udev` AC plug/unplug events
- Sends the verified WMI payload: `0x01` (performance, `75W` AC-only), `0x00` (balanced, `60W`), and `0x03` (power-saver, `60W`).
- Uses `WantedBy=graphical.target` (avoiding a `multi-user.target` ordering cycle), maintains **0 dGPU handles**, and auto-exits cleanly (`exit 0`) once running on Linux `>= 7.4`.

### 10-Minute Benchmark Verification (`util >= 50%`)

| Metric | Arch Linux (`75W` Unlock) | Windows 11 |
| :--- | :--- | :--- |
| **Average GPU Power** | `67.97W` (median `71.33W`, peak `74.63W`) | `55.53W` |
| **Samples `>= 60W`** | `87.1%` | — |
| **Median GPU Clock** | `1882 MHz` | — |
| **Thermal Behavior** | `79.0°C` avg GPU, `0%` `sw_thermal_slowdown` | `86.5%` thermal-limited at `80°C` |

### Cleanup on Linux `>= 7.4`

Once upgraded to Linux `>= 7.4`, disable and remove `victus-8a26-perf-sync.service`, `/etc/modules-load.d/acpi_call.conf`, `/usr/local/bin/victus-8a26-perf-sync`, and `acpi_call-dkms`.

---

## 2. CPU Thermal Curve (`victus-thermal-curve.service`)

- **Controller:** `/usr/local/bin/victus-thermal-curve.sh` regulating `intel-rapl:0` using `x86_pkg_temp` as the primary sensor with EMA smoothing (`alpha = 0.15`), `POLL_INTERVAL = 3s`, and `4°C` hysteresis. `thermald.service` is kept **masked**.
- **Flat Gaming Sweet Spot (`0` RAPL writes during normal gaming):**

| Package Temp Band | Hysteresis Drop Threshold | Power Limits | Purpose |
| :--- | :--- | :--- | :--- |
| **`< 91°C`** | `<= 87°C` | **35W PL1 / 45W PL2** | Avoids both `3100 MHz` CPU throttling and `100°C` hardware throttle while leaving thermal headroom for the GPU (~73W). |
| **`>= 91°C`** | `<= 92°C` (from Critical) | **28W PL1 / 38W PL2** | Controlled step-down under sustained combined load. |
| **`>= 96°C`** | — | **22W PL1 / 32W PL2** | Critical thermal protection band. |

- On battery (`ADP1/online == 0`), the daemon yields to low-power limits; on service stop, it restores default RAPL limits cleanly.

---

## 3. Max Fan Toggle (`diy-fan-boost`, `866562b`)

- `/usr/local/bin/diy-fan-boost` (Python 3) dynamically discovers `/sys/devices/platform/hp-wmi/hwmon/hwmon*` and writes `pwm1_enable` (`0` = Max, `2` = Auto).
- Authorized via strict `/etc/sudoers.d/diy-fan-boost` whitelisting only `status`, `on`, `off`, and `toggle` (no wildcard `*`).
- Integrated into AGS v3 (`services/fan.ts`, full-width Row 5 card in `QuickToggles.tsx`), polling every `3s` only while `quick-settings` is visible (**0 dGPU handles**).
- **Verified RPM jump:** ~2200/2400 RPM → ~2860/3175 RPM.

---

## 4. Concurrent 5 GHz Wi-Fi Hotspot (`diy-hotspot`, `4860794` → `046fb39`)

- **Hardware Capability:** Intel Wi-Fi 6E AX211 (`iwlwifi`) supports `#channels <= 2` in `managed + P2P-GO` mode (versus `<= 1` in `managed + AP` mode).
- **Implementation (`/usr/local/bin/diy-hotspot`):**
  - Creates virtual interface `p2p-go0` (marked unmanaged in `/etc/NetworkManager/conf.d/99-diy-hotspot.conf`).
  - Launches standalone non-D-Bus `wpa_supplicant` (`mode=3`, `p2p_no_group_iface=1`) on UNII-3 5 GHz channels (`149`, `153`, `157`, `161`).
  - Runs an isolated `dnsmasq` instance (`192.168.137.1/24`) and dedicated `iptables` chains (`DIY_HOTSPOT_NAT`, `DIY_HOTSPOT_FWD`), with `linux-wifi-hotspot` (`create_ap`) retained as a 2.4 GHz fallback.
  - Achieves **0 ms drop** on the primary Wi-Fi connection.
- **Credentials & UI:**
  - Hotspot SSID and passphrase are stored outside Git in `/etc/diy-hotspot.conf` (`chmod 600`, `root:root`).
  - Managed via AGS `HotspotMenu.tsx` (SSID, passphrase, and band editor, QR code generation via `qrencode`, and live connected client list).

---

## 5. Audio Stack (Intel SOF Firmware, PipeWire & BlueZ)

- **Required Arch Packages** (Intel Alder Lake `00:1f.3` + AX211 Bluetooth):
  - `sof-firmware`, `bluez`, `bluez-utils`, `alsa-utils`, `pipewire-alsa`, `pipewire-jack`
  - Enable Bluetooth: `sudo rfkill unblock bluetooth && sudo systemctl enable --now bluetooth.service`
- **Recovery for `EnumProfile: []` (Dummy Output / Steam `libaudio.so` SIGSEGV):**
  - If `skl_hda_dsp_generic` initializes with `EnumProfile: []` on boot, restart the user audio stack to restore the `HiFi` profile:
    ```bash
    systemctl --user restart wireplumber pipewire pipewire-pulse
    ```
