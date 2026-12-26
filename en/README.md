# CircuitLibre — Official Releases (Android & Windows)

[![Language](https://img.shields.io/badge/language-Français-blue.svg)](../fr/README.md)

Published version: `v0.14.2` — Android (`versionCode 48`) and Windows (`CircuitLibre-0.14.2.msi`).

CircuitLibre is a local viewer, inspector, and circuit simulator for KiCad 6+ projects (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_prl`) on Android and Windows Desktop.

- Download latest release: [GitHub Releases](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest)
- Report a bug or request a feature: [Open an Issue](https://github.com/SkyAnge05/CircuitLibre-Releases/issues)
- Security and privacy policy: [SECURITY.md](./SECURITY.md)
- Third-party notices and licenses: [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)
- Release history: [CHANGELOG.md](../CHANGELOG.md)

## Key features

- **KiCad 6+ schematic and PCB viewer**: Vector rendering for copper, silkscreen, and mask layers, HiDPI screen-dp PCB net labels with configurable density (`Discrete`, `Standard`, `Complete`), front/back flip with readable text orientation, 90° rotation steps, pinout conflict inspector, and net/component inspection.
- **Component library and 2D footprint comparator**: Unified view of symbols, footprints, and 3D models, side-by-side and overlay 2D footprint comparison, and automatic 3D component family matching.
- **3D board view (`.wrl` / `.glb`)**: 3D inspection with real drill holes and cutouts (OpenGL ES on Android, Skia/Skiko on Windows) and a procedural generator for 16+ component families.
- **Electrical simulation**: Power supply analysis (`FAST_MNA` and native `ngspice`), voltage heatmaps, inline voltage badges, interactive probe, and oscilloscope.
- **Local diagnostics**: Local diagnostic console on Android and Windows with a 100-event circular buffer, severity filters, automatic scrubbing of personal paths (`/sdcard/`, `C:\Users\...`), quick copy, and pre-filled GitHub issue reporting.
- **Interface and profiles**: English and French UI, Light, Dark, and Hybrid themes, layouts for phone portrait, phone landscape, tablet, and desktop, plus JSON profile export/import.
- **Local-first and opt-in community counter**: Your KiCad files stay on your device and are never modified in place. An anonymous community counter is opt-in and off by default, with zero network traffic unless you turn it on. When enabled, it sends at most one ping per 24 hours with a monthly rotating `SHA-256` hash, no stored IP address, no GPS, and no KiCad filenames or contents. Country totals require at least 5 devices (k-anonymity), and your consent stays local (excluded from JSON profile export/import and Android backups).

## Installation

### Android (`.apk`)
1. Download the `.apk` file from the [latest release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Open the file on your Android device and allow installation from this source if prompted.
3. For future updates, use **Settings → Check for Updates** inside the app (manual check only).

### Windows Desktop (`.msi`)
1. Download the `.msi` installer from the [latest release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Run the installer and follow the on-screen steps.

## Licensing

- This public repository hosts user documentation, issue tracking, and official binaries for CircuitLibre. Source code and binaries use the PolyForm Noncommercial 1.0.0 license; documentation and examples use CC BY-NC 4.0.
- Binaries are free for personal, student, educational, and non-commercial use. Commercial use requires prior authorization from the author (Nelen Nathan · `@SkyAnge05`).
- Embedded open-source libraries (`ngspice`, `libsndfile`, `libsamplerate`, `libc++`, Kotlin, Jetpack Compose, Compose Multiplatform, etc.) remain under their own licenses, listed in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).
- CircuitLibre is not affiliated with KiCad or any third-party commercial application.
