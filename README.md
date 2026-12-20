# CircuitLibre — Releases officielles (Android & Windows)

**Version publiée : `v0.13.1`** — Android (`versionCode 44`) et Windows (`CircuitLibre-0.13.1.msi`).

**CircuitLibre** est une application de visualisation, d'inspection et de simulation électronique **100 % locale** pour projets **KiCad 6+** (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_prl`) sur **Android** et **Windows Desktop**.

- **Télécharger la dernière version :** [GitHub Releases](https://github.com/SkyAnge05/CircuitLibre-Releases/releases/latest)
- **Signaler un bug ou proposer une amélioration :** [Ouvrir une issue](https://github.com/SkyAnge05/CircuitLibre-Releases/issues)
- **Politique de sécurité & confidentialité :** [SECURITY.md](./SECURITY.md)
- **Attributions & licences tierces :** [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)
- **Notes de version :** [CHANGELOG.md](./CHANGELOG.md)

---

## Fonctionnalités principales

- **Visualiseur Schéma & PCB KiCad 6+** : rendu vectoriel fluide, couches cuivre/sérigraphie/masque, vue Recto/Verso avec redressement des textes, inspection de nets et composants.
- **Vue 3D (.wrl / .glb)** : inspection 3D de la carte (OpenGL ES sur Android, Skia/Skiko sur Windows) avec téléchargement manuel à la demande des modèles 3D officiels KiCad.
- **Banc de test & Simulation électrique** : analyse d'alimentation (`FAST_MNA` + `ngspice`), carte thermique des tensions sur le PCB, badges de tension, sonde interactive et oscilloscope.
- **100 % local & sans télémétrie** : vos fichiers KiCad ne quittent jamais votre appareil et ne sont jamais modifiés en place.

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

- Ce dépôt public héberge uniquement la documentation utilisateur, le suivi des bugs et les binaires officiels de **CircuitLibre**. Le code source complet de l'application est maintenu en privé par l'auteur (**Nelen Nathan · `@SkyAnge05`**).
- Les binaires sont distribués gratuitement pour un usage personnel, étudiant et professionnel. Le nom et le logo **CircuitLibre** restent réservés à l'auteur.
- Les bibliothèques open-source embarquées (`ngspice`, `libsndfile`, `libsamplerate`, `libc++`, Kotlin, Jetpack Compose, Compose Multiplatform, etc.) restent soumises à leurs licences respectives, détaillées dans [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
- CircuitLibre n'est affilié ni à KiCad ni à aucune application commerciale tierce.



