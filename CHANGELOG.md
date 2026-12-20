# Changelog

All notable changes to **MSI Afterburner & RTSS Automated Suite** are documented in this file.

## [1.2.2] - 2026-12-20

### Fixed & Improved
- **Repaired `tools/NV-Esports-Ultimate.nip`:** Fixed corrupted mixed UTF-8/UTF-16 XML encoding and upgraded to the 63-setting low-latency NVIDIA profile (`Texture filtering - Quality = High performance (20)`, `Anisotropic filtering mode = Application-controlled (0)`, `Vertical Sync = Force off (138504007)`, `G-SYNC = Off`).
- **CS2 Benchmark Record (`1920x1440`, RTX 5080 + Ryzen 7 9850X3D):** **`Avg = 1122.2 FPS` / `P1 (1% Low) = 425.0 FPS`** (`FrameTotal Avg = 0.89 ms`, `P99 = 2.35 ms`).
- **Synced `MSI-Afterburner-Moi.ps1` (13.12 Standard):**
  - Added UTF-8 console encoding (`chcp 65001`) for PowerShell 5.1.
  - Added 120-second timeouts for silent MSI Afterburner and RTSS installers so setup never hangs.
  - Safer redist blocker (`cmd.exe /c exit 0` instead of `rundll32.exe`).
  - Full RTSS hook exclusions list (`CS2.exe.cfg`, `csgo.exe.cfg`, `hl2.exe.cfg`, `AyuGram.exe.cfg`, `Discord.exe.cfg`, `Deadlock.exe.cfg`, `cod.exe.cfg`, etc.).
- **Updated `tools/nvidiaProfileInspector.exe` & `Reference.xml`:** Upgraded from 2.4.0.4 and updated `MSI-Afterburner-Moi.ps1` / `MSI-Afterburner-NextGen.ps1` downloader to fetch the latest GitHub release (TLS 1.2 + fallback).
- **Verified:** `tests/Syntax.Tests.ps1` **26 / 26 PASS**.