# Rapport de Release CircuitLibre v0.14.0

🌐 **Langue / Language :** [🇫🇷 Français](./RELEASE-0.14.0.md) | [🇬🇧 Read in English](./RELEASE-0.14.0.en.md)

**Version :** 0.14.0  
**Code Version :** 46  
**Date :** 25 Décembre 2026  
**Licence :** PolyForm Noncommercial 1.0.0 (code & binaires) · CC BY-NC 4.0 (documentation & exemples)

---

## 1. Nouveautés et Améliorations Majeures

La version **v0.14.0** de CircuitLibre apporte un **moteur de labels PCB HiDPI** avec densité configurable, un **mode Hybride** (interface/PCB sombres + schéma papier clair), un **inspecteur de brochage partagé** Android & Windows Desktop, une **connectivité schématique KiCad** renforcée, ainsi que la migration officielle du code et des binaires sous licence **PolyForm Noncommercial 1.0.0**.

### 🏷️ Labels PCB HiDPI & Densité Configurable (Android & Windows Desktop)
- **Rendu en unités écran (`dp`) :** remplacement des tailles en pixels bruts par un moteur déterministe partagé (`NetLabelLayout`) garantissant une lisibilité constante sur écrans HiDPI (2× / 3×) et Desktop.
- **Halo continu & priorité intelligente :** transition douce du halo (`smoothstep`) entre pistes fines et pistes larges, priorité aux nets sélectionnés, rails d'alimentation, paires différentielles, horloges et bus, grille anti-chevauchement (`56 dp`) stable pendant le pan, et troncature centrale préservant les suffixes `_P` / `_N`.
- **Sélecteur de densité (`Discrète` / `Standard` / `Complète`) :** disponible dans les Paramètres sur Android (FR/EN) et Windows Desktop, avec persistance rétrocompatible (le mode `Standard` masque `GND` et les nets `Net-(...)` hors sélection ; le mode `Complète` réintroduit `GND` avec espacement doublé).

### 🌗 Mode Hybride, Contrastes & Ergonomie Mobile
- **Mode d'affichage Hybride (`Clair` / `Sombre` / `Hybride`) :** interface et PCB en thème sombre tout en conservant le schéma sur fond papier clair, synchronisé entre Android et Windows Desktop.
- **Lisibilité du schéma sombre & de la BOM :** épaisseur minimale portée à `1,5 px` physique pour les fils/symboles/broches en schéma sombre, contours Cobalt rehaussés (`#D1D9E5`), aperçus BOM adaptés au thème sombre, et contrastes Cobalt & Artiste corrigés.
- **Pilule de conflits ciblée & panneaux téléphone :** la pilule de notification de conflits reste limitée aux vues de travail (Schéma, PCB, 3D, Split) ; ajout d'une poignée latérale pour le panneau Schéma et d'onglets `[Couches | Signaux]` dans le tiroir PCB sur smartphone compact.

### 🔍 Inspecteur de Brochage Partagé & Connectivité Schématique KiCad
- **Inspecteur de brochage partagé (`shared-ui`) :** panneau non recouvrant sur Android et Windows Desktop pour parcourir, filtrer, rechercher et localiser chaque anomalie de brochage sur le PCB ou le schéma, avec contrastes alignés sur les thèmes clair et sombre (`PinInspector` et `ComponentPinoutSheet`, décodage des séquences `{slash}`).
- **Connectivité schématique améliorée (`KiCadParser`) :**
  - Association fiable des `label`, `global_label`, `hierarchical_label` et symboles d'alimentation `#PWR` posés au milieu d'un fil continu ou directement sur une broche (tolérance `0,15 mm`).
  - Fusion des jonctions en T (`junction`) posées sur un fil continu.
  - Enregistrement des broches empilées/cachées (`hide`, ex. broches `GND`/`+5V` empilées sur connecteurs Raspberry Pi) dans `schematicPins` sans bruit visuel, éliminant les faux positifs « Pastille sans broche ».
  - Propagation des marqueurs `no_connect` (`X`) dans la classification de brochage (`PinRole.NO_CONNECT`) même en mode schéma seul (sans `.kicad_pcb`).

### ⚡ Performances, Stabilité & Internationalisation
- **LOD 2D & overlay vectoriel net :** classification par primitive (`LANDMARK` / `NORMAL` / `DETAIL`), conservation de `User.Comments` et des plans A3/A4, et rendu vectoriel net de la sélection sans régénération du cache raster.
- **Persistance non bloquante & garde-fou de chargement :** écritures de réglages déportées (`ViewerPersistenceHolder`, debounce `300 ms`, flush `NonCancellable`) et protection `projectEpoch` contre les chargements concurrents.
- **i18n pur JVM dans `:core` (`CoreLocale`) :** localisation FR/EN des rôles et catégories de broches partagée entre Android et Desktop.

### 🛡️ Télémétrie Anonyme (Opt-in) & Confidentialité
- **Désactivée par défaut :** zéro trafic réseau tant que l'utilisateur n'active pas explicitement l'interrupteur dans les Paramètres (Android & Windows Desktop).
- **Hash mensuel rotatif & plafond 24 h :** envoie au maximum **1 ping toutes les 24 h** contenant un hash `SHA-256` rotatif chaque mois (aucune corrélation possible d'un mois à l'autre), la plateforme et la version (`User-Agent` neutre `CircuitLibre`, allowlist HTTPS stricte).
- **Zéro donnée sensible :** aucune adresse IP stockée, aucune donnée GPS, aucun nom de fichier ni contenu KiCad collecté.
- **Statistiques agrégées dans *À propos* :** chargées uniquement si l'opt-in est actif, avec seuil de **k-anonymité (≥ 5 appareils par pays)** et purge automatique côté serveur après 35 jours.
- **Consentement strictement local :** exclu de l'export/import de profil JSON ainsi que des sauvegardes Android (`allowBackup="false"`, règles cloud/D2D).

### 📜 Licence Officielle PolyForm Noncommercial 1.0.0
- Le code source et les binaires de CircuitLibre passent sous licence **PolyForm Noncommercial 1.0.0** (usage gratuit personnel, étudiant, éducatif et non commercial) ; la documentation et les exemples restent sous **CC BY-NC 4.0**.

---

## 2. Validation & Métriques de Qualité

* [x] **Tests Unitaires `:core` :** 267 / 267 PASS
* [x] **Tests Unitaires `:app` :** 81 / 81 PASS
* [x] **Tests JVM `:desktop` :** 30 / 30 PASS
* [x] **Total suite de tests :** 378 / 378 PASS (0 échec, 0 régression)
* [x] **Compilation Android (`:app:assembleDebug` / `:app:assembleRelease`) :** PASS (`CircuitLibre-0.14.0-release.apk`)
* [x] **Packaging Windows (`:desktop:packageMsi`) :** PASS (`CircuitLibre-0.14.0.msi`)

---

## 3. Livrables et Artefacts

* APK Android signé : `CircuitLibre-0.14.0-release.apk` (`v0.14.0`, `versionCode 46`)
* Installateur Windows : `CircuitLibre-0.14.0.msi`
* Empreintes de vérification : `SHA256SUMS.txt`
