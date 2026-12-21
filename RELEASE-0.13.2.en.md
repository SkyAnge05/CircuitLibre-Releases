# CircuitLibre v0.13.2 Release Report

🌐 **Language / Langue :** [🇬🇧 English](./RELEASE-0.13.2.en.md) | [🇫🇷 Lire en Français](./RELEASE-0.13.2.md)

**Version:** 0.13.2  
**Version Code:** 45  
**Date:** December 21, 2026  
**License:** CC BY-NC 4.0 (Creative Commons Attribution-NonCommercial 4.0 International)  

---

## 1. What's New and Key Improvements

Version **v0.13.2** of CircuitLibre introduces the new **100% Local Global Diagnostic & Observability Center**, complete data security and privacy hardening, official CC BY-NC 4.0 licensing, as well as consolidated architecture refactoring and AGP 9.5.3 compatibility.

### 🛡️ Global Diagnostic Center & Observability (Android & Windows Desktop)
- **Local Ring Buffer & Unified Manager (`DiagnosticStore`, `DiagnosticModels`):** Circular 100-event memory storage with TTL-based smart deduplication and anti-loop circuit breaker to prevent log spamming.
- **Inspection UI & Filtering (`ViewerDiagnosticsSheets.kt`, `DesktopViewerScreen.kt`):**
  - Tailored modal interfaces for Android and Windows Desktop with severity filtering (`ALL`, `FATAL`, `ERROR`, `WARNING`, `INFO`).
  - Optimized display with `LazyColumn`, bidirectional scrolling, synthetic syntax highlighting, and text selection containers (`SelectionContainer`) allowing instant copying.
- **Automated & Secure GitHub Issue Reporting (`GitHubIssueUrlBuilder`):**
  - Semi-automatic URL generation for pre-filled GitHub Issues with title, app version, OS, device model, and anonymized error report.
  - Strict 4,000-character cap to comply with web browser URL length limits.
  - Markdown dynamic code fence isolation for report content, preventing any fence injection.
- **System & Native Crash Collection:**
  - Android API 30+/31+ `ApplicationExitInfo` integration to record NDK crashes, ANRs, and Low Memory Killer (LMK) terminations.
  - Desktop crash handler (`DesktopCrashHandler`) capped at 256 KB, OOM-resistant.
  - Enhanced error reporting for GL shaders, 3D rendering, SPICE test bench, and update module.

### 🔐 Security Hardening & Privacy
- **Automatic Personal Path Sanitization (`DiagnosticSanitizer`):**
  - Systematic detection and redaction of personal directories and storage paths (`C:\Users\...`, `/sdcard/`, `/storage/emulated/0/`, `/data/user/0/...`).
  - Substitution with anonymized tokens (`<user_path>/...`) protecting user privacy.
- **System Logcat Protection & Markdown Validation:**
  - Logcat entries in `ErrorManager.safeLog` limited to 2,048 sanitized characters without dumping raw stacktraces.
  - Systematic escaping of special characters and strict validation of outgoing links.

### 📜 Official CC BY-NC 4.0 License
- **Published under CC BY-NC 4.0:**
  - The CircuitLibre application and its entire source codebase are officially governed by the Creative Commons Attribution-NonCommercial 4.0 International license.
  - Guaranteed free usage for learning, students, makers, and personal projects. Commercial usage is strictly reserved.

### ⚙️ State-Machine Decoupling & Infrastructure Build
- **Refactored `ViewerViewModel` into 5 Delegates:**
  - Separation of concerns: `SessionStateDelegate`, `DocumentLifecycleDelegate`, `SelectionAndCrossProbeDelegate`, `SpiceSimulationDelegate`, `VisibilityAndLayersDelegate`.
  - Unified reactive state mutation through `ViewerStateMutator`.
- **Native AGP 9.5.3 Compatibility & Built-in Kotlin:**
  - Adoption of Android Gradle Plugin 9.5.3 toolchain, Hilt 2.59.2, and removal of deprecated plugins.
  - Support for Compose screenshot testing suite.
- **Windows Ngspice JNI Fixes:**
  - Preloading of C++ Redistributable DLLs (`msvcp140.dll`, etc.) and `--enable-native-access=ALL-UNNAMED` flag securing JVM native execution.

### 🎨 Adaptive Ergonomics, 2D Footprint Comparator & Multilingual Support
- **Obsidian Precision 4-Angle Interface:** Layouts optimized for Smartphone Portrait, Smartphone Landscape (dual pane), Tablet, and Desktop.
- **KiCad 2D Footprint Comparator:** Side-by-side 1:1 visual analysis and overlay (0,0) with dimensional offset calculation.
- **Instant Bilingual Internationalization (FR / EN / Auto):** 730+ translated strings and 70+ specialized EDA domain terms.

---

## 2. Validation & Quality Metrics

* [x] **`:core` Unit Tests:** 220 / 220 PASS
* [x] **`:app` UI & Instrumented Tests:** 73 / 73 PASS
* [x] **`:desktop` JVM Tests:** 30 / 30 PASS
* [x] **Total Test Suite:** 323 / 323 PASS (0 failures, 0 regressions)
* [x] **Android Build (`:app:assembleDebug` / `:app:assembleRelease`):** PASS
* [x] **Windows Packaging (`:desktop:packageMsi`):** PASS (`CircuitLibre-0.13.2.msi`)

---

## 3. Deliverables & Artifacts

* Android APK: `CircuitLibre-0.13.2-debug.apk` / `app-release.apk`
* Windows Installer: `CircuitLibre-0.13.2.msi`
* Technical documentation and verified test reports synchronized.
