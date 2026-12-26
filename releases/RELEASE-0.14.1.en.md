# CircuitLibre v0.14.1 Release Report

🌐 **Language / Langue :** [🇬🇧 English](./RELEASE-0.14.1.en.md) | [🇫🇷 Lire en Français](./RELEASE-0.14.1.md)

**Version:** 0.14.1  
**Version Code:** 47  
**Date:** December 26, 2026  
**License:** PolyForm Noncommercial 1.0.0 (source & binaries) · CC BY-NC 4.0 (documentation & examples)

---

## 1. What's New (`v0.14.1`)

This patch release enables users already on **`v0.14.0`** to receive an automatic in-app update notification for the **anonymous opt-in community counter** and the **security/privacy hardening** improvements:

### 🛡️ Anonymous Opt-in Community Counter & Privacy
- **Disabled by default:** Zero network traffic until the user explicitly enables the toggle in Settings (Android & Windows Desktop).
- **Monthly rotating hash & 24h cap:** Sends at most **1 ping per 24 hours** containing a monthly rotating `SHA-256` hash (no cross-month correlation), platform, and app version (neutral `CircuitLibre` `User-Agent`, strict HTTPS host allowlist).
- **Zero sensitive data:** No IP address stored, no GPS location, no KiCad filenames or project contents collected.
- **Aggregated stats in *About*:** Loaded only when opt-in is enabled, protected by **k-anonymity (≥ 5 devices per country)** and automatic 35-day server-side purge.
- **Strictly local consent:** Excluded from JSON profile export/import as well as Android backups (`allowBackup="false"`, cloud/D2D rules).

### 🔒 Security & Reliability Hardening
- **Explicit `/ping` and `/stats` routes** in `HttpUrlConnectionTransport` with neutral `User-Agent: CircuitLibre` and `Accept: application/json`.
- **Restricted HTTPS allowlist** to `circuitlibre-stats.circuitlibre.workers.dev` and `*.circuitlibre.workers.dev`.
- **Hardened Cloudflare Worker:** Stream-bounded `512`-byte UTF-8 body reading (anti-chunked DoS), `Content-Type: application/json` enforcement, rejection of unknown JSON keys, and `x-content-type-options: nosniff` / `referrer-policy: no-referrer` headers.
- **Consistent atomic file writes** on Android (`Files.move` + `fd.sync()`) and Windows Desktop (`writeTextAtomic`), plus `Mutex`-serialized ping dispatch.

---

## 2. Validation & Quality Metrics

* [x] **`:core` Unit Tests:** 267 / 267 PASS
* [x] **`:app` Unit Tests:** 81 / 81 PASS
* [x] **`:desktop` JVM Tests:** 30 / 30 PASS
* [x] **Total Test Suite:** 378 / 378 PASS (0 failures, 0 regressions)
* [x] **Android Build (`:app:assembleDebug` / `:app:assembleRelease`):** PASS (`CircuitLibre-0.14.1-release.apk`)
* [x] **Windows Packaging (`:desktop:packageMsi`):** PASS (`CircuitLibre-0.14.1.msi`)

---

## 3. Deliverables & Artifacts

* Signed Android APK: `CircuitLibre-0.14.1-release.apk` (`v0.14.1`, `versionCode 47`)
* Windows Installer: `CircuitLibre-0.14.1.msi`
* Verification Checksums: `SHA256SUMS.txt`
