# Notes de version — CircuitLibre v0.14.2

Langue / Language : [Français](./RELEASE-0.14.2.md) | [English](./RELEASE-0.14.2.en.md)

**Version :** 0.14.2  
**Code version :** 48  
**Date :** 26 décembre 2026  
**Licence :** PolyForm Noncommercial 1.0.0 (code et binaires) · CC BY-NC 4.0 (documentation et exemples)

## 1. Changements de la v0.14.2

### Rendu PCB 2D (Android et Windows)
- Les pistes trop fines (`trackDp < 2.0`) et les pastilles trop petites (`padMinDimDp < 18.0`) sont désormais ignorées avant le calcul de placement des labels de nets. Cela supprime les allocations inutiles à chaque image sur les cartes denses (comme HackRF One).
- `BoardCanvas` et `DesktopBoardCanvas` réutilisent leurs tampons temporaires (`netLabelInputsBuffer` et `gridPointsHolder`) au lieu de les réallouer à chaque redessin.

### Stabilité Android
- `analyzePower()` et `simulateTransientForNet()` tournent maintenant sur `Dispatchers.Default` dans `ViewerViewModel.recomputePower()`, comme sur Windows Desktop, pour ne plus bloquer le thread UI.
- Les relances rapides annulent le calcul précédent (`powerJob`), vérifient `powerGeneration` et `projectEpoch` avant d'appliquer un résultat, et relancent `CancellationException`.

### Parseur KiCad
- `KiCadParser` dans `:core` est découpé en quatre modules internes (`KiCadParserContext`, `KiCadSchematicConnectivity`, `KiCadBoardParser`, `KiCadSchematicParser`) sans changement sur l'API publique.
- La connectivité des fils schématiques utilise une grille spatiale de `4 mm` plafonnée à `256` cellules par segment (`overflowWireSegments`) pour éviter les pics mémoire et CPU sur des fichiers forgés, tout en gardant le même ordre déterministe des nets (`N1`, `N2`…).
- Les chemins absolus locaux présents dans d'anciens documents Markdown du dépôt ont été remplacés par des chemins relatifs.

## 2. Vérifications

- [x] Tests unitaires `:core` : 278 / 278 PASS
- [x] Tests unitaires `:app` : 82 / 82 PASS
- [x] Tests JVM `:desktop` : 30 / 30 PASS
- [x] Total : 390 / 390 PASS (0 échec)
- [x] Compilation Android (`:app:assembleDebug` et `:app:assembleRelease`) : PASS (`CircuitLibre-0.14.2-release.apk`)
- [x] Packaging Windows (`:desktop:packageMsi`) : PASS (`CircuitLibre-0.14.2.msi`)

## 3. Fichiers publiés

- APK Android signé : `CircuitLibre-0.14.2-release.apk` (`v0.14.2`, `versionCode 48`)
- Installateur Windows : `CircuitLibre-0.14.2.msi`
- Empreintes SHA-256 : `SHA256SUMS.txt`
