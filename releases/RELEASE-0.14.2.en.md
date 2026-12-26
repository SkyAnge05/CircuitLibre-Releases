# CircuitLibre v0.14.2 Release Report

🌐 **Language / Langue :** [🇬🇧 English](./RELEASE-0.14.2.en.md) | [🇫🇷 Lire en Français](./RELEASE-0.14.2.md)

**Version:** 0.14.2  
**Version Code:** 48  
**Date:** December 26, 2026  
**License:** PolyForm Noncommercial 1.0.0 (source & binaries) · CC BY-NC 4.0 (documentation & examples)

---

## 1. What's New & Improvements (`v0.14.2`)

This stabilization release improves 2D PCB rendering fluidity, Android UI responsiveness, and KiCad parser robustness:

### ⚡ 2D PCB Fluidity (Android & Windows Desktop)
- **Zero-allocation net-label pre-filtering:** Sub-threshold tracks (`trackDp < 2.0`) and pads (`padMinDimDp < 18.0`) are skipped before label layout, removing per-frame allocation churn on dense boards (e.g. HackRF One).
- **Reusable draw buffers:** Cached scratch buffers (`netLabelInputsBuffer`, `gridPointsHolder`) across `BoardCanvas` and `DesktopBoardCanvas`.

### 🧵 Android Stability & Anti-ANR
- **Off-UI-thread power analysis:** Moved `analyzePower()` and `simulateTransientForNet()` onto `Dispatchers.Default` in `ViewerViewModel.recomputePower()` (matching Windows Desktop behavior).
- **Race-condition protection:** Added `powerJob` cancellation, `powerGeneration` + `projectEpoch` guards, and explicit `CancellationException` rethrow.

### 🧩 KiCad Parser Refactor & Hardening (F6)
- **Modular `:core` architecture:** Split `KiCadParser` into cohesive modules (`KiCadParserContext`, `KiCadSchematicConnectivity`, `KiCadBoardParser`, `KiCadSchematicParser`) while keeping full public API compatibility.
- **Anti-DoS / anti-OOM `4 mm` spatial grid:** Accelerated schematic wire connectivity with a hard `256`-cell cap per segment (`overflowWireSegments`) and deterministic net ID assignment (`N1`, `N2`…).
- **Repository hygiene:** Cleaned local absolute paths from historical Markdown documentation.

---

## 2. Validation & Quality Metrics

* [x] **`:core` Unit Tests:** 278 / 278 PASS
* [x] **`:app` Unit Tests:** 82 / 82 PASS
* [x] **`:desktop` JVM Tests:** 30 / 30 PASS
* [x] **Total Test Suite:** 390 / 390 PASS (0 failures, 0 regressions)
* [x] **Android Build (`:app:assembleDebug` / `:app:assembleRelease`):** PASS (`CircuitLibre-0.14.2-release.apk`)
* [x] **Windows Packaging (`:desktop:packageMsi`):** PASS (`CircuitLibre-0.14.2.msi`)

---

## 3. Deliverables & Artifacts

* Signed Android APK: `CircuitLibre-0.14.2-release.apk` (`v0.14.2`, `versionCode 48`)
* Windows Installer: `CircuitLibre-0.14.2.msi`
* Verification Checksums: `SHA256SUMS.txt`
