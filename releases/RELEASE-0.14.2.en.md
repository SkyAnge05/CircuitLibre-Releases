# Release Notes — CircuitLibre v0.14.2

Language / Langue: [English](./RELEASE-0.14.2.en.md) | [Français](./RELEASE-0.14.2.md)

**Version:** 0.14.2  
**Version code:** 48  
**Date:** December 26, 2026  
**License:** PolyForm Noncommercial 1.0.0 (source and binaries) · CC BY-NC 4.0 (documentation and examples)

## 1. Changes in v0.14.2

### 2D PCB rendering (Android and Windows)
- Tracks narrower than `2.0 dp` (`trackDp < 2.0`) and pads smaller than `18.0 dp` (`padMinDimDp < 18.0`) are now skipped before net-label layout, cutting per-frame allocations on dense boards such as HackRF One.
- `BoardCanvas` and `DesktopBoardCanvas` now reuse scratch buffers (`netLabelInputsBuffer` and `gridPointsHolder`) across redraws.

### Android stability
- `analyzePower()` and `simulateTransientForNet()` now run on `Dispatchers.Default` inside `ViewerViewModel.recomputePower()`, matching Windows Desktop and keeping heavy work off the UI thread.
- Rapid updates cancel the in-flight job (`powerJob`), check `powerGeneration` and `projectEpoch` before applying results, and rethrow `CancellationException`.

### KiCad parser
- `KiCadParser` in `:core` is split into four internal modules (`KiCadParserContext`, `KiCadSchematicConnectivity`, `KiCadBoardParser`, `KiCadSchematicParser`) with no change to the public API.
- Schematic wire connectivity now uses a `4 mm` spatial grid capped at `256` cells per segment (`overflowWireSegments`) to prevent CPU and memory spikes on crafted inputs while keeping deterministic net IDs (`N1`, `N2`…).
- Local absolute paths left in older Markdown docs were replaced with relative paths.

## 2. Verification

- [x] `:core` unit tests: 278 / 278 PASS
- [x] `:app` unit tests: 82 / 82 PASS
- [x] `:desktop` JVM tests: 30 / 30 PASS
- [x] Total: 390 / 390 PASS (0 failures)
- [x] Android build (`:app:assembleDebug` and `:app:assembleRelease`): PASS (`CircuitLibre-0.14.2-release.apk`)
- [x] Windows packaging (`:desktop:packageMsi`): PASS (`CircuitLibre-0.14.2.msi`)

## 3. Published files

- Signed Android APK: `CircuitLibre-0.14.2-release.apk` (`v0.14.2`, `versionCode 48`)
- Windows installer: `CircuitLibre-0.14.2.msi`
- SHA-256 checksums: `SHA256SUMS.txt`
