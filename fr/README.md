# CircuitLibre — Releases officielles (Android & Windows)

[![Language](https://img.shields.io/badge/language-English-blue.svg)](../README.md)

Version publiée : `v0.14.2` — Android (`versionCode 48`) et Windows (`CircuitLibre-0.14.2.msi`).

CircuitLibre est une application locale de visualisation, d'inspection et de simulation électronique pour les projets KiCad 6+ (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_prl`) sur Android et Windows Desktop.

- Télécharger la dernière version : [GitHub Releases](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest)
- Signaler un bug ou proposer une amélioration : [Ouvrir une issue](https://github.com/SkyAnge05/CircuitLibre-Releases/issues)
- Politique de sécurité et confidentialité : [SECURITY.md](../SECURITY.md)
- Attributions et licences tierces : [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)
- Historique des versions : [CHANGELOG.md](../CHANGELOG.md)

## Fonctionnalités

- **Schéma et PCB KiCad 6+** : rendu vectoriel des couches cuivre, sérigraphie et masque, labels de nets PCB HiDPI en `dp` à densité réglable (`Discrète`, `Standard`, `Complète`), vue recto/verso avec redressement des textes, rotation par pas de 90°, inspecteur de brochage et inspection des nets et composants.
- **Bibliothèque et empreintes** : vue regroupant symboles, empreintes et modèles 3D, comparateur d'empreintes 2D (superposé ou côte à côte) et association automatique des familles de composants 3D.
- **Vue 3D (`.wrl` / `.glb`)** : affichage de la carte avec perçages et découpes réelles (OpenGL ES sur Android, Skia/Skiko sur Windows) et génération procédurale pour plus de 16 familles de composants.
- **Simulation électrique** : analyse d'alimentation (`FAST_MNA` et `ngspice` natif), carte thermique et badges de tension, sonde interactive et oscilloscope.
- **Diagnostic local** : console de diagnostic locale (Android et Windows) avec tampon circulaire de 100 événements, filtre par sévérité, masquage automatique des chemins personnels (`/sdcard/`, `C:\Users\...`), copie rapide et ouverture d'issues GitHub pré-remplies.
- **Interface et profils** : français et anglais, thèmes Clair, Sombre et Hybride, mise en page adaptée aux téléphones, tablettes et PC, et import/export de profils en JSON.
- **Confidentialité et compteur communautaire (opt-in)** : vos fichiers KiCad restent sur votre appareil et ne sont jamais modifiés en place. Un compteur communautaire anonyme est proposé en opt-in, désactivé par défaut et sans trafic réseau tant que vous ne l'activez pas. S'il est activé, l'app envoie au plus un ping par 24 h avec un hash `SHA-256` renouvelé chaque mois, sans adresse IP stockée, sans GPS et sans nom de fichier KiCad. Les statistiques par pays ne s'affichent qu'à partir de 5 appareils (k-anonymité), et le consentement reste local (exclu des imports/exports JSON et des sauvegardes Android).

## Installation

### Android (`.apk`)
1. Téléchargez le fichier `.apk` depuis la [dernière release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Ouvrez le fichier sur votre appareil Android et autorisez l'installation depuis cette source si demandé.
3. Pour les mises à jour suivantes, passez par **Paramètres → Vérifier les mises à jour** dans l'application (vérification manuelle uniquement).

### Windows Desktop (`.msi`)
1. Téléchargez l'installateur `.msi` depuis la [dernière release](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest).
2. Lancez l'installateur et suivez les étapes à l'écran.

## Licences

- Ce dépôt public héberge la documentation utilisateur, le suivi des bugs et les binaires officiels de CircuitLibre. Le code source et les binaires sont sous licence PolyForm Noncommercial 1.0.0 ; la documentation et les exemples sont sous CC BY-NC 4.0.
- Les binaires sont gratuits pour un usage personnel, étudiant, éducatif ou non commercial. Tout usage commercial nécessite l'autorisation préalable de l'auteur (Nelen Nathan · `@SkyAnge05`).
- Les bibliothèques open-source embarquées (`ngspice`, `libsndfile`, `libsamplerate`, `libc++`, Kotlin, Jetpack Compose, Compose Multiplatform, etc.) restent soumises à leurs licences respectives, détaillées dans [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).
- CircuitLibre n'est affilié ni à KiCad ni à aucune application commerciale tierce.
