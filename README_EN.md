<div align="center">

![MSI Afterburner & RTSS Suite](assets/hero-banner.png)

# MSI Afterburner & RTSS Suite

**Automated MSI Afterburner, RivaTuner Statistics Server (RTSS), RTX 5080 Undervolting & Low-Latency NVIDIA Profile (`NV-Global-Gaming.nip`) Toolkit for Maximum FPS & `1% Low` Stability on Windows 10 / 11 (x64)**

[![Release](https://img.shields.io/github/v/release/Vektor010/msi-afterburner-rtss?color=00D9FF&label=Release&logo=github&style=for-the-badge)](https://github.com/Vektor010/msi-afterburner-rtss/releases/latest)
[![Telegram](https://img.shields.io/badge/Telegram-NexCore_PC-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/nexcorepc)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-397BFF?logo=powershell&logoColor=white&style=for-the-badge)](https://learn.microsoft.com/powershell/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-9B5CFF?logo=windows&logoColor=white&style=for-the-badge)](https://www.microsoft.com/windows)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

<br>

[🇷🇺 Русский](README.md) &nbsp;•&nbsp; **🇬🇧 English**
<br><br>
[Quick Start](#-quick-start) &nbsp;•&nbsp; [CS2 FPS Benchmark](#-cs2-benchmark-11222-fps--4250-p1) &nbsp;•&nbsp; [Presets Comparison](#-presets-comparison) &nbsp;•&nbsp; [Hotkeys](#-hotkeys) &nbsp;•&nbsp; [FAQ](#-faq) &nbsp;•&nbsp; [Telegram Channel](https://t.me/nexcorepc)

</div>

---

> [!TIP]
> **Telegram Channel: [t.me/nexcorepc](https://t.me/nexcorepc)** — Windows latency tweaks, hardware guides, undervolting, gaming optimizations, and script releases.

---

## What This Suite Does

Setting up **MSI Afterburner** and **RivaTuner Statistics Server (RTSS)** manually after a clean Windows install takes time: web-redist installers, dozens of sensor layouts, frame-time graphs, and anti-cheat exceptions.

This suite configures everything with **one run of `Setup.ps1`**:

* **Decoupled RTSS (`EnableServer=0`, `SingleTrayIconMode=0`)**: MSI Afterburner starts with Windows on its own and **does not force RTSS** (`RTSS.exe`, `EncoderServer64`, `RTSSHooksLoader64`) into the background. Launch RTSS from the Start Menu whenever you want an FPS cap or OSD, and its tray icon shows up normally.
* **Clean Screen by Default (`EnableOSD=0`)**: No overlay clutter at boot or match start — toggle it on/off in-game with <kbd>Alt</kbd> + <kbd>1</kbd>.
* **Bloat-Free Silent Install**: Blocks redundant DirectX / VCRedist web downloads via IFEO during install and cleans up `%TEMP%` automatically without leaving `Logs\` or backup folders.
* **Ready-to-Use Profiles 1 & 2**: Profile 1 is applied automatically at MSI Afterburner startup while Profile 2 stays ready via hotkey.
* **Idempotent Execution**: If Afterburner and RTSS are already installed, scripts apply configs in seconds without re-downloading anything.

```mermaid
flowchart LR
    A["Setup.ps1 (Run as Administrator)"] --> B{"Choose Preset"}
    B -->|"[1] NextGen"| C["Minimal Esports HUD"]
    B -->|"[2] Moi"| D["Full Per-Core CPU0..15 Telemetry"]
    B -->|"[3] Standalone"| E["Stock Setup Without Overclock / NPI"]
    C & D --> F["Hardware Safety Check: RTX 5080 (DEV_2C02)?"]
    F -->|"Yes"| G["Apply VFCurve + NVIDIA Profile"]
    F -->|"Other NVIDIA / AMD / Intel"| H["Stock Clocks + Safe OSD"]
    E & G & H --> I["Afterburner Autostart • Independent RTSS Launch & Tray Icon"]
```

---

## Quick Start

1. Download [**v1.2.2**](https://github.com/Vektor010/msi-afterburner-rtss/releases/latest) (or clone the repository).
2. Open **PowerShell as Administrator** inside the folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\Setup.ps1
```

3. Choose `1`, `2`, `3`, or `T` to run the automated test suite.

> [!IMPORTANT]
> **GPU Safety Guard:** Voltage/frequency curves (`VFCurve`) and memory offsets in `NextGen` and `Moi` are applied **only** when an **RTX 5080 (`DEV_2C02`)** is detected. All other NVIDIA, AMD, and Intel GPUs remain strictly at stock clocks and voltages.

---

---

## 🏆 CS2 Benchmark: `1122.2 FPS` / `425.0 P1`

Tested on **RTX 5080 + Ryzen 7 9850X3D** at **`1920x1440`** (`fpsheaven` / `BY ANGEL`, 120s, 134,285 frames) with the updated `NV-Global-Gaming.nip` profile:

![CS2 Benchmark 1122.2 FPS Avg / 425.0 P1](assets/cs2_vprof_1122fps.png)

<br/>

| Stage | Avg FPS | 1% Low (`P1`) | `FrameTotal` (`Avg / P99`) |
| :--- | :---: | :---: | :---: |
| Baseline (Old `.nip` + Reflex Boost + Borderless) | `1018.3` | `394.2` | `0.98 / 2.54 ms` |
| Exclusive Fullscreen + Reflex Off (`r_low_latency 0`) | `1096.0` | `389.5` | `0.91 / 2.57 ms` |
| **Final: Updated NVIDIA Profile + App-Controlled AF** | **`1122.2`** | **`425.0`** | **`0.89 / 2.35 ms`** |

> [!NOTE]
> **Test Bench Specs:** Windows 11 Pro 26H2 (Build 26300) · AMD Ryzen 7 9850X3D · NVIDIA RTX 5080 (PCIe 5.0 x16, `NV-Global-Gaming.nip`) · 64 GB DDR5 6000 MHz EXPO.
>
> **Full 3-Layer Stack Behind This Score:**
> 1. **Windows 11 26H2 Tweaks ([`windows-11-gaming-optimizer`](https://github.com/Vektor010/windows-11-gaming-optimizer)):** MSI Mode interrupts for GPU/PCIe/NVMe, `MMCSS Games` priorities, `NetworkThrottlingIndex` & USB/NVMe/PCIe power-saving off, telemetry cleanup, firewall preserved for CS2 servers.
> 2. **NVIDIA Driver (`NV-Global-Gaming.nip`) + RTX 5080 Undervolt:** Texture filtering High Performance, Application-controlled AF, VSync/G-SYNC Force Off, RTSS hook disabled for CS2 (`EnableHooking=0`).
> 3. **CS2 Config ([`cs2-autoexec`](https://github.com/Vektor010/cs2-autoexec)):** Exclusive Fullscreen, Reflex Off (`r_low_latency 0`), `engine_low_latency_sleep_after_client_tick false`, ragdolls & extra particles off.
> 4. **BIOS, RAM & PBO (`ZenTimings + Ryzen SDT`):** MSI MPG X870E EDGE TI WIFI (`1.A93`), FMax `5650 MHz`, per-core PBO CO (`-12/-4/-14/-7/-13/-13/-18/-16`), 64 GB DDR5 `6000 MT/s` 1:1 (`MCLK=UCLK=3000`, `FCLK=2000`), `CL28-36-36-40-76` `1T`, `GDM Off`, `PwrDwn Off`, `tRFC 360`, `tREFI 65535`, `Nitro 1/2/1`.

![BIOS, RAM & PBO Timings (ZenTimings + Ryzen SDT)](assets/bios_ram_pbo_timings.png)

---

## Presets Comparison

<div align="center">
  <img src="assets/rtss-overlay-preview.png" alt="NextGen vs Moi Comparison" width="900">
</div>

| Feature | 🟢 NextGen | 🟣 Moi | 🔵 Standalone |
|---|:---:|:---:|:---:|
| **Target Use Case** | Competitive FPS (CS2, Valorant, Apex) | Benchmarks & thermal testing | Clean baseline setup |
| **Screen Footprint** | Minimal compact HUD | Detailed per-core grid | Standard |
| **FPS, Frametime (ms), 1% & 0.1% Low** | ✅ Included | ✅ Included | ✅ Included |
| **Per-Core `CPU0..15` Metrics** | ❌ Aggregate CPU | ✅ Clock / °C / Load per core | ✅ Per-core enabled |
| **RTSS Decoupled from Afterburner** | ✅ `EnableServer=0` | ✅ `EnableServer=0` | ✅ `EnableServer=0` |
| **RTSS Tray Icon When Launched** | ✅ Visible | ✅ Visible | ✅ Visible |
| **NVIDIA Driver Profile (`.nip`)** | ✅ NVIDIA GPUs only | ✅ NVIDIA GPUs only | 🛡️ Untouched |
| **AMD & Intel Compatibility** | ✅ Full | ✅ Full | ✅ Full |

---

## Hotkeys

| Shortcut | Action |
|---|---|
| <kbd>Alt</kbd> + <kbd>1</kbd> | Toggle on-screen display (OSD) in-game |
| <kbd>Alt</kbd> + <kbd>F1</kbd> | Afterburner Profile 1 |
| <kbd>Alt</kbd> + <kbd>F2</kbd> | Afterburner Profile 2 |

> [!NOTE]
> **Independent RTSS Behavior:** Because `EnableServer=0` is configured, RTSS stays closed after boot and uses zero background RAM/hooks until you open **RivaTuner Statistics Server** from the Start Menu. If you want Afterburner sensor telemetry pushed into RTSS constantly, set `EnableServer=1` in Afterburner settings.

---

## Repository Layout

```text
msi-afterburner-rtss/
├── Setup.ps1                        # Interactive master launcher
├── MSI-Afterburner-NextGen.ps1      # Preset 1: compact competitive HUD
├── MSI-Afterburner-Moi.ps1          # Preset 2: full per-core CPU/GPU telemetry
├── MSI-Afterburner-Standalone.ps1   # Preset 3: clean baseline without OC/driver mods
├── README.md                        # Documentation (Russian)
├── README_EN.md                     # Documentation (English)
├── LICENSE                          # MIT License
├── assets/                          # Crisp banners and overlay comparison preview
├── tools/                           # Portable nvidiaProfileInspector + NV-Global-Gaming.nip
└── tests/
    └── Syntax.Tests.ps1             # AST syntax, UTF-8 BOM, and config verification
```

---

## FAQ

<details>
<summary><b>1. Why isn't RTSS running in Task Manager after Windows boot?</b></summary>
<br>
Starting with <b>v1.2.0</b> (<code>EnableServer=0</code>), RTSS is decoupled from Afterburner so it doesn't sit silently in the background. Launch <b>RivaTuner Statistics Server</b> from the Start Menu whenever you want an FPS cap or OSD — its tray icon will appear as expected.
</details>

<details>
<summary><b>2. What FPS limit should I set for 144Hz / 240Hz / 360Hz G-Sync/FreeSync monitors?</b></summary>
<br>
Open <b>RivaTuner Statistics Server</b> from the Start Menu and set <b>Framerate limit</b> 3–4 FPS below your refresh rate (e.g., <code>141</code> for 144Hz, <code>237</code> for 240Hz) for smooth frame pacing without V-Sync input lag.
</details>

<details>
<summary><b>3. Is it safe for CS2, Valorant, FACEIT, EAC, and BattlEye?</b></summary>
<br>
Yes. Anti-cheat sensitive titles receive explicit <code>EnableHooking=0</code> exception profiles inside RTSS <code>Profiles\</code> (CS2, Valorant, Rust, Apex, BF2042, EFT, R6, etc.).
</details>

<details>
<summary><b>4. How do I validate the scripts after editing?</b></summary>
<br>
Run the automated verification script:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Syntax.Tests.ps1
```
</details>

---

## Telegram Channel & Search Tags

<div align="center">

### ⚡ Join **[NexCore PC on Telegram](https://t.me/nexcorepc)**
Windows optimization, low-latency gaming tweaks, PC builds, hardware guides & new releases

[![Join Telegram](https://img.shields.io/badge/Join_Channel-t.me/nexcorepc-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/nexcorepc)

<br>

<sub><b>Tags:</b> msi afterburner, rtss, rivatuner statistics server, osd overlay, fps counter, frametime graph, 1% low fps, frame pacing, undervolt, rtx 5080, nvidia profile inspector, powershell automation, windows 11 optimization, gaming tweaks, nexcorepc</sub>

</div>

---

<sub>Licensed under [MIT](LICENSE). Independent community automation suite, not affiliated with MSI or RivaTuner.</sub>
