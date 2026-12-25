# Security Policy — CircuitLibre

[![Language](https://img.shields.io/badge/language-Français-blue.svg)](../SECURITY.md)

## Supported Versions

Only the latest version published on [GitHub Releases](https://github.com/SkyAnge05/CircuitLibre-Releases/releases) receives security, reliability, and bug fixes:

| Version | Status | Platforms |
|---|---|---|
| `0.13.2` (and later) | Supported | Android, Windows Desktop |
| `<= 0.13.1` | EOL / Unsupported | Android, Windows Desktop |

---

## Security & Privacy Model

CircuitLibre is a **100% local, read-only KiCad EDA inspection and simulation tool** for source project files (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_prl`): no in-place modifications are performed on your original design files.

- **Zero Telemetry or Cloud Accounts:** The application contains no analytics, no ad trackers, no WebViews, and no background log collection.
- **Intellectual Property Protection:** Your schematics, PCBs, netlists, and bill of materials (BOM) are never transmitted to any third-party server.
- **Strictly Manual Network Requests:**
  1. **KiCad 3D Packages (On Demand):** Manual download of official `.wrl` / `.glb` 3D packages exclusively from `https://gitlab.com/kicad/libraries/kicad-packages3D` (strict HTTPS, whitelist of official KiCad repositories).
  2. **Manual Update Check (Android):** Triggered exclusively upon explicit user tap on *“Check for updates”* in preferences: HTTPS query to `https://api.github.com/repos/SkyAnge05/CircuitLibre-Releases/releases/latest` (bounded 512 KB JSON) and optional APK download strictly from `github.com` / `*.github.com` / `*.githubusercontent.com` (strict HTTPS, validated redirects, 120 MB ceiling). Zero background update checks are performed.

---

## Reporting a Vulnerability

If you identify a security flaw or a file causing a reproducible crash:

1. **Do not publish proof-of-concepts or exploits publicly** before a fix is available.
2. Report the vulnerability privately to **Nelen Nathan** (`@SkyAnge05`) via the **Security → Advisories** tab of this repository (or private contact on [github.com/SkyAnge05](https://github.com/SkyAnge05)).
3. Include the affected version, platform (`Android` or `Windows`), and a minimal anonymized KiCad file to reproduce the behavior.
