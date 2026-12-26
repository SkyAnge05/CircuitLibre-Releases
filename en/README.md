# CircuitLibre — Official Releases (Android & Windows)

[![Language](https://img.shields.io/badge/language-Français-blue.svg)](../README.md)

**Published Version: `v0.14.2`** — Android (`versionCode 48`) and Windows (`CircuitLibre-0.14.2.msi`).

**CircuitLibre** is a **100% local** electronic inspection, schematic visualization, 2D/3D PCB viewing, SPICE simulation, and BOM tool for **KiCad 6+** projects (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_prl`) on **Android** and **Windows Desktop**.

- **Download latest release:** [GitHub Releases](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest)
- **Report a bug or feature request:** [Open an Issue](https://github.com/SkyAnge05/CircuitLibre-Releases/issues)
- **Security & Privacy Policy:** [SECURITY.md](./SECURITY.md)
- **Third-Party Notices & Licenses:** [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)
- **Release Notes:** [CHANGELOG.md](../CHANGELOG.md)

---

## Key Features

- **KiCad 6+ Schematic & PCB Viewer**: Smooth vector rendering, copper/silkscreen/mask layers, HiDPI screen-dp PCB net labels with configurable density (`Discrete` / `Standard` / `Complete`), Front/Back view with text flipping, 90° rotation step, shared pinout conflict inspector, and net & component inspection.
- **Component Library & 2D Footprint Comparator**: Unified view (Symbols • Footprints • 3D Models) with side-by-side & overlay 2D footprint comparator, and smart 3D component family resolver.
- **3D Board View (.wrl / .glb)**: 3D board inspection with real drill holes and cutouts (OpenGL ES on Android, Skia/Skiko on Windows), featuring a procedural 3D model generator for 16+ component families.
- **Test Bench & Electrical Simulation**: Power supply analysis (FAST_MNA + native ngspice), voltage heatmaps, inline voltage badges, interactive probe & oscilloscope.
- **Global Diagnostic Center & Privacy**: 100% local diagnostic console (Android & Windows) with a 100-event circular buffer, severity filtering, automatic sanitization of personal paths (`/sdcard/`, `C:\Users\...`), fast copy, and automated pre-filled, secure GitHub Issue reporting.
- **Customization & Export**: Bilingual support (French/English), dynamic themes (Light / Dark / **Hybrid**), 4 adaptive layouts (Phone Portrait, Phone Landscape, Tablet, Desktop), and JSON profile backup/restore.
- **100% Local & Opt-in Anonymous Telemetry**: Your KiCad files never leave your device and are never modified in place. An anonymous community counter is strictly **opt-in** (disabled by default — zero network traffic unless enabled): at most 1 ping/24h using a monthly rotating `SHA-256` hash, no IP address stored, no GPS, no KiCad filename or content, k-anonymity ≥ 5 devices per country, and strictly local consent excluded from JSON profile export/import and Android backups.

---

## Installation

### Android (`.apk`)
1. Download the `.apk` file from the [latest release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Open the file on your Android device and allow installation from this source if prompted.
3. For future updates, use **Settings → Check for Updates** directly inside the app (manual check only).

### Windows Desktop (`.msi`)
1. Download the `.msi` installer from the [latest release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Launch the installer and follow the on-screen instructions.

---

## Rights & Licensing

- This public repository hosts user documentation, bug tracking, and official binaries for **CircuitLibre**. Source code and binaries are distributed under the **PolyForm Noncommercial 1.0.0** license; documentation and examples remain under **CC BY-NC 4.0**.
- Binaries are distributed free of charge for personal, student, educational, and non-commercial use. Any commercial use is strictly prohibited without prior authorization from the author (**Nelen Nathan · `@SkyAnge05`**).
- Embedded open-source libraries (`ngspice`, `libsndfile`, `libsamplerate`, `libc++`, Kotlin, Jetpack Compose, Compose Multiplatform, etc.) remain subject to their respective licenses detailed in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).
- CircuitLibre is not affiliated with KiCad or any third-party commercial application.
