# CircuitLibre v0.14.0 Release Report

🌐 **Language / Langue :** [🇬🇧 English](./RELEASE-0.14.0.en.md) | [🇫🇷 Lire en Français](./RELEASE-0.14.0.md)

**Version:** 0.14.0  
**Version Code:** 46  
**Date:** December 25, 2026  
**License:** PolyForm Noncommercial 1.0.0 (source & binaries) · CC BY-NC 4.0 (documentation & examples)

---

## 1. What's New and Key Improvements

Version **v0.14.0** of CircuitLibre introduces a **HiDPI PCB net label engine** with configurable density, a **Hybrid display mode** (dark UI & PCB + light paper schematic), a **shared Pin Inspector** across Android and Windows Desktop, enhanced **KiCad schematic connectivity**, and the transition of source code and binaries to the **PolyForm Noncommercial 1.0.0** license.

### 🏷️ HiDPI PCB Net Labels & Configurable Density (Android & Windows Desktop)
- **Screen-dp layout engine (`NetLabelLayout`):** Replaces raw-pixel label sizing with a deterministic, platform-shared dp layout engine delivering crisp legibility on 2×/3× mobile displays and desktop monitors.
- **Continuous halo & smart priority:** Smooth `smoothstep` halo fade between thin and wide tracks, priority scoring for selected nets, power rails, differential pairs, clocks, and buses, pan-stable `56 dp` occupancy grid, and middle truncation preserving `_P` / `_N` suffixes.
- **Density preset (`Discrete` / `Standard` / `Complete`):** Exposed in Settings on both Android (FR/EN) and Windows Desktop with backwards-compatible persistence (`Standard` suppresses ambient `GND` and auto-generated `Net-(...)` unless selected; `Complete` enables ambient `GND` with 2× spacing).

### 🌗 Hybrid Mode, Theme Contrasts & Compact Phone Ergonomics
- **Hybrid display mode (`Light` / `Dark` / `Hybrid`):** Keeps the interface and PCB canvas dark while rendering schematics on light paper across Android and Windows Desktop.
- **Dark schematic & BOM legibility:** Minimum `1.5 px` stroke for wires, symbols, and pins in dark schematic mode, brighter Cobalt outlines (`#D1D9E5`), theme-aware dark BOM symbol previews, and refined Cobalt & Artist accent contrasts.
- **Scoped conflict pill & phone panels:** Restricts the floating pin-conflict pill to active work views (Schematic, PCB, 3D, Split); adds a floating Schematic side-panel handle and `[Layers | Signals]` tabs inside the compact phone PCB drawer.

### 🔍 Shared Pin Inspector & KiCad Schematic Connectivity
- **Shared Pinout Conflict Inspector (`shared-ui`):** Non-occluding side/bottom inspector on Android and Windows Desktop to filter, search, and locate pin/pad mismatches on PCB or schematic, with full light/dark theme contrast alignment (`PinInspector` & `ComponentPinoutSheet`, plus `{slash}` rich-text decoding).
- **Improved KiCad schematic connectivity (`KiCadParser`):**
  - Connects `label`, `global_label`, `hierarchical_label`, and `#PWR` power symbols placed along the middle of continuous wires or directly on pins (`0.15 mm` tolerance).
  - Unions T-junctions (`junction`) placed on unsplit continuous wires.
  - Records hidden/stacked symbol pins (`hide`, such as stacked `GND`/`+5V` pins on Raspberry Pi headers) in `schematicPins` without adding visual clutter, eliminating false-positive "Pad without pin" warnings.
  - Propagates `no_connect` (`X`) markers into pin classification (`PinRole.NO_CONNECT`) even in schematic-only mode without a `.kicad_pcb`.

### ⚡ Performance, Stability & Core i18n
- **2D Primitive LOD & Crisp Vector Overlay:** `LANDMARK` / `NORMAL` / `DETAIL` primitive culling preserving `User.Comments` and A3/A4 title blocks, with crisp vector selection overlays avoiding raster cache rebuilds.
- **Non-blocking persistence & load race protection:** Extracted `ViewerPersistenceHolder` (`300 ms` debounce + `NonCancellable` flush) and `projectEpoch` guard against stale async loads.
- **Pure JVM `:core` i18n (`CoreLocale`):** Shared FR/EN pin role and category localization across Android and Desktop.

### 🛡️ Anonymous Opt-in Telemetry & Privacy
- **Disabled by default:** Zero network traffic until the user explicitly enables the toggle in Settings (Android & Windows Desktop).
- **Monthly rotating hash & 24h cap:** Sends at most **1 ping per 24 hours** containing a monthly rotating `SHA-256` hash (no cross-month correlation), platform, and app version (neutral `CircuitLibre` `User-Agent`, strict HTTPS host allowlist).
- **Zero sensitive data:** No IP address stored, no GPS location, no KiCad filenames or project contents collected.
- **Aggregated stats in *About*:** Loaded only when opt-in is enabled, protected by **k-anonymity (≥ 5 devices per country)** and automatic 35-day server-side purge.
- **Strictly local consent:** Excluded from JSON profile export/import as well as Android backups (`allowBackup="false"`, cloud/D2D rules).

### 📜 PolyForm Noncommercial 1.0.0 License
- Source code and binaries are now licensed under **PolyForm Noncommercial 1.0.0** (free for personal, student, educational, and non-commercial use); documentation and examples remain under **CC BY-NC 4.0**.

---

## 2. Validation & Quality Metrics

* [x] **`:core` Unit Tests:** 267 / 267 PASS
* [x] **`:app` Unit Tests:** 81 / 81 PASS
* [x] **`:desktop` JVM Tests:** 30 / 30 PASS
* [x] **Total Test Suite:** 378 / 378 PASS (0 failures, 0 regressions)
* [x] **Android Build (`:app:assembleDebug` / `:app:assembleRelease`):** PASS (`CircuitLibre-0.14.0-release.apk`)
* [x] **Windows Packaging (`:desktop:packageMsi`):** PASS (`CircuitLibre-0.14.0.msi`)

---

## 3. Deliverables & Artifacts

* Signed Android APK: `CircuitLibre-0.14.0-release.apk` (`v0.14.0`, `versionCode 46`)
* Windows Installer: `CircuitLibre-0.14.0.msi`
* Verification Checksums: `SHA256SUMS.txt`
