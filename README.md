# CircuitLibre — Releases officielles (Android & Windows)

[![Language](https://img.shields.io/badge/language-English-blue.svg)](./en/README.md)

**Version publiée : `v0.14.2`** — Android (`versionCode 48`) et Windows (`CircuitLibre-0.14.2.msi`).

**CircuitLibre** est une application de visualisation, d'inspection et de simulation électronique **100 % locale** pour projets **KiCad 6+** (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_prl`) sur **Android** et **Windows Desktop**.

- **Télécharger la dernière version :** [GitHub Releases](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest)
- **Signaler un bug ou proposer une amélioration :** [Ouvrir une issue](https://github.com/SkyAnge05/CircuitLibre-Releases/issues)
- **Politique de sécurité & confidentialité :** [SECURITY.md](./SECURITY.md)
- **Attributions & licences tierces :** [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)
- **Notes de version :** [CHANGELOG.md](./CHANGELOG.md)

---

## Fonctionnalités principales

- **Visualiseur Schéma & PCB KiCad 6+** : rendu vectoriel fluide, couches cuivre/sérigraphie/masque, labels PCB HiDPI en `dp` à densité configurable (`Discrète` / `Standard` / `Complète`), vue Recto/Verso avec redressement des textes, rotation par pas de 90°, inspecteur de brochage partagé et inspection de nets/composants.
- **Bibliothèque & Composants** : vue unifiée (Symboles • Empreintes • Modèles 3D) avec comparateur d'empreintes 2D superposées/côte à côte et résolveur intelligent des familles de composants 3D.
- **Vue 3D (.wrl / .glb)** : inspection 3D de la carte avec perçages et découpes réelles (OpenGL ES sur Android, Skia/Skiko sur Windows), et génération procédurale de +16 familles de composants.
- **Banc de test & Simulation électrique** : analyse d'alimentation (FAST_MNA + ngspice natif), carte thermique des tensions, badges de tension, sonde interactive et oscilloscope.
- **Centre de Diagnostic Global & Observabilité** : console de diagnostic 100 % locale (Android & Windows) avec tampon circulaire de 100 événements, filtrage par sévérité, censure automatique des chemins personnels (`/sdcard/`, `C:\Users\...`), copie rapide et signalement automatisé d'Issues GitHub pré-remplies et sécurisées.
- **Personnalisation & Export** : support bilingue (Français/Anglais), thèmes dynamiques (Clair / Sombre / **Hybride**), UI adaptative multi-formats (Mobiles, Tablettes, PC), et sauvegarde/restauration de profils (JSON).
- **100 % local & compteur communautaire anonyme (opt-in)** : vos fichiers KiCad ne quittent jamais votre appareil et ne sont jamais modifiés en place. Un compteur communautaire anonyme est proposé en **opt-in** (désactivé par défaut — zéro trafic réseau tant qu'il n'est pas activé) : au maximum 1 ping/24 h via hash `SHA-256` mensuel rotatif, aucune adresse IP stockée, aucun GPS, aucun nom de fichier KiCad, k-anonymité ≥ 5 appareils par pays, et consentement strictement local exclu des imports/exports de profil et sauvegardes Android.

---

## Installation

### Android (`.apk`)
1. Téléchargez le fichier `.apk` depuis la [dernière release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Ouvrez le fichier sur votre appareil Android et autorisez l'installation depuis cette source si demandé.
3. Pour les mises à jour suivantes, utilisez directement **Paramètres → Vérifier les mises à jour** dans l'application (vérification manuelle uniquement).

### Windows Desktop (`.msi`)
1. Téléchargez l'installateur `.msi` depuis la [dernière release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Lancez l'installateur et suivez les étapes à l'écran.

---

## Droits & licences

- Ce dépôt public héberge la documentation utilisateur, le suivi des bugs et les binaires officiels de **CircuitLibre**. Le code source et les binaires sont distribués sous licence **PolyForm Noncommercial 1.0.0** ; la documentation et les exemples restent sous **CC BY-NC 4.0**.
- Les binaires sont distribués gratuitement pour un usage personnel, étudiant, éducatif et non commercial. Tout usage commercial est interdit sans autorisation préalable de l'auteur (**Nelen Nathan · `@SkyAnge05`**).
- Les bibliothèques open-source embarquées (`ngspice`, `libsndfile`, `libsamplerate`, `libc++`, Kotlin, Jetpack Compose, Compose Multiplatform, etc.) restent soumises à leurs licences respectives, détaillées dans [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
- CircuitLibre n'est affilié ni à KiCad ni à aucune application commerciale tierce.




