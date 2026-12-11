# CircuitLibre v0.12.0 — Rapport de validation

## 1. Version

- Android : `versionName = 0.12.0`, `versionCode = 42`.
- Windows Desktop : `packageVersion = 0.12.0`.
- Tag Git publié : `v0.12.0` dans `CircuitLibre-Android`.

La version aligne les identifiants Android/Desktop, les User-Agent réseau, la documentation de sécurité et les artefacts de publication. Elle inclut aussi le fallback sécurisé de résolution des modèles 3D KiCad lorsqu’une empreinte ne contient pas de bloc `(model ...)` explicite.

## 2. Validation Gradle

Commandes exécutées avec succès :

```powershell
.\gradlew.bat :core:test :app:testDebugUnitTest :desktop:test :app:assembleRelease :desktop:packageMsi --console=plain
.\gradlew.bat :app:compileDebugAndroidTestKotlin --console=plain
.\gradlew.bat :app:updateDebugScreenshotTestDefaultTestSuite --console=plain
.\gradlew.bat :app:testDebugScreenshotTestDefaultTestSuite --console=plain
```

| Module / tâche | Résultat |
| --- | ---: |
| `:core:test` | 190 tests, 0 échec |
| `:app:testDebugUnitTest` | 46 tests, 0 échec |
| `:desktop:test` | 24 tests, 0 échec |
| Captures Compose | 14/14 validées |
| Tests instrumentés Android | Compilation réussie |
| `:app:assembleRelease` | Réussi |
| `:desktop:packageMsi` | Réussi |

## 3. Artefacts

- APK Android release local : `app/build/outputs/apk/release/app-release-unsigned.apk` (`8 999 018` octets). Aucun keystore de publication n’était configuré dans l’environnement ; l’APK doit être signé avec les variables `CIRCUITLIBRE_KEYSTORE_*` avant distribution utilisateur.
- Installateur Windows : `desktop/build/compose/binaries/main/msi/CircuitLibre-0.12.0.msi` (`70 987 936` octets).

## 4. Documentation externe consultée

Les documents projet du dossier `E:\HP Nathan Nelen\HP Nathan Nelen\Me\Projets\CircuitLibre` ont été consultés : fiche projet, audit complet du 2026-12-07 et portfolio d’amélioration continue.
