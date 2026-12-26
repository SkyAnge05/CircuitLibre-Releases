# Rapport de Release CircuitLibre v0.14.2

🌐 **Langue / Language :** [🇫🇷 Français](./RELEASE-0.14.2.md) | [🇬🇧 Read in English](./RELEASE-0.14.2.en.md)

**Version :** 0.14.2  
**Code Version :** 48  
**Date :** 26 Décembre 2026  
**Licence :** PolyForm Noncommercial 1.0.0 (code & binaires) · CC BY-NC 4.0 (documentation & exemples)

---

## 1. Nouveautés & Améliorations (`v0.14.2`)

Cette version de stabilisation renforce la fluidité du rendu PCB 2D, la réactivité Android et la robustesse du parseur KiCad :

### ⚡ Fluidité PCB 2D (Android & Windows Desktop)
- **Pré-filtrage zéro-allocation des labels de nets :** les pistes trop fines (`trackDp < 2.0`) et pastilles trop petites (`padMinDimDp < 18.0`) sont filtrées avant le layout des labels, éliminant les allocations inutiles sur les grandes cartes denses (ex. HackRF One).
- **Réutilisation des tampons de dessin :** mise en cache des buffers temporaires (`netLabelInputsBuffer`, `gridPointsHolder`) dans `BoardCanvas` et `DesktopBoardCanvas`.

### 🧵 Stabilité & Anti-ANR Android
- **Calcul d'alimentation hors thread UI :** déport de `analyzePower()` et `simulateTransientForNet()` sur `Dispatchers.Default` dans `ViewerViewModel.recomputePower()` (aligné sur Windows Desktop).
- **Protection anti-race condition :** sérialisation via `powerJob`, garde `powerGeneration` + `projectEpoch` et relance explicite de `CancellationException`.

### 🧩 Refactor & Durcissement du Parseur KiCad (F6)
- **Découpage modulaire de `:core` :** séparation de `KiCadParser` en modules cohésifs (`KiCadParserContext`, `KiCadSchematicConnectivity`, `KiCadBoardParser`, `KiCadSchematicParser`) tout en préservant la compatibilité de l'API publique.
- **Grille spatiale `4 mm` anti-DoS / anti-OOM :** accélération de la résolution de connectivité schématique avec plafond strict de `256` cellules par segment (`overflowWireSegments`) et déterminisme garanti des identifiants de nets (`N1`, `N2`…).
- **Hygiène dépôt :** nettoyage des chemins absolus locaux dans les anciens documents Markdown.

---

## 2. Validation & Métriques de Qualité

* [x] **Tests Unitaires `:core` :** 278 / 278 PASS
* [x] **Tests Unitaires `:app` :** 82 / 82 PASS
* [x] **Tests JVM `:desktop` :** 30 / 30 PASS
* [x] **Total suite de tests :** 390 / 390 PASS (0 échec, 0 régression)
* [x] **Compilation Android (`:app:assembleDebug` / `:app:assembleRelease`) :** PASS (`CircuitLibre-0.14.2-release.apk`)
* [x] **Packaging Windows (`:desktop:packageMsi`) :** PASS (`CircuitLibre-0.14.2.msi`)

---

## 3. Livrables et Artefacts

* APK Android signé : `CircuitLibre-0.14.2-release.apk` (`v0.14.2`, `versionCode 48`)
* Installateur Windows : `CircuitLibre-0.14.2.msi`
* Empreintes de vérification : `SHA256SUMS.txt`
