# Changelog — CircuitLibre

## v0.12.0 — 2026-12-11

- Ajout du changement de thème depuis l'accueil, avec thème personnalisé et thème clair.
- Mise à jour Android (`versionCode 42`) et Windows (`CircuitLibre-0.12.0.msi`).
- Publication des binaires testés Android et Windows.

## v0.10.0 — 2026-12-06

### Nouveautés & Améliorations
- **Mises à jour manuelles Android (GitHub Releases)** : ajout d'un bouton *« Vérifier les mises à jour »* dans les paramètres avec téléchargement sécurisé et lancement de l'installeur système Android (zéro appel réseau automatique).
- **Refonte visuelle du banc de test & PCB en mode simulation** :
  - Séparation nette des modes **Thermique** et **Couches+V**, suppression des halos flous, palette de tensions lisible (`GND`, rails positifs gradués, nets flottants) et légende HUD.
  - Masquage automatique des couches mécaniques (`Courtyard`, `Fab`) et atténuation de la sérigraphie en simulation.
  - Badges de tension inline sur les pistes/pads et surbrillance propre du net sondé.
- **Redressement des textes en vue Verso (`B.Cu`)** : les désignateurs, valeurs, sérigraphies verso et numéros de broches restent lisibles à l'endroit lors du retournement du PCB.
- **Schéma** : correction de la mise à l'échelle des indicateurs et labels (screen-space clamping + LOD progressif).
- **Sécurité & fiabilité** : durcissement des parseurs KiCad / VRML / glTF, validation stricte des netlists `ngspice`, 181 tests unitaires automatisés (`:core`, `:app`, `:desktop`).
