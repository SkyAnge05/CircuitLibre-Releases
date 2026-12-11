# Politique de sécurité — CircuitLibre

## Versions prises en charge

Seule la dernière version publiée sur [GitHub Releases](https://github.com/SkyAnge05/CircuitLibre-Releases/releases) reçoit les correctifs de sécurité et de fiabilité :

| Version | Statut | Plateformes |
|---|---|---|
| `0.12.0` (et suivantes) | Prise en charge | Android, Windows Desktop |
| `<= 0.11.0` | Non maintenue | Android, Windows Desktop |

---

## Modèle de sécurité et confidentialité

CircuitLibre est un outil de visualisation et de diagnostic CAO électronique **100 % local et en lecture seule sur vos fichiers KiCad sources** (`.kicad_sch`, `.kicad_pcb`, `.kicad_pro`, `.kicad_prl`) : aucune modification en place n'est effectuée sur vos projets originaux.

- **Aucune télémétrie ni compte cloud :** l'application ne contient ni analytics, ni traceur publicitaire, ni WebView, ni collecte de logs en arrière-plan.
- **Protection de la propriété intellectuelle :** vos schémas, PCB, netlists et nomenclatures (BOM) ne sont jamais transmis à un serveur tiers.
- **Appels réseau strictement manuels et encadrés :**
  1. **Modèles 3D KiCad (à la demande) :** téléchargement manuel des modèles `.wrl` / `.glb` officiels uniquement depuis `https://gitlab.com/kicad/libraries/kicad-packages3D` (HTTPS strict, liste blanche des bibliothèques officielles).
  2. **Vérification manuelle des mises à jour (Android) :** déclenchée uniquement sur clic explicite sur *« Vérifier les mises à jour »* dans les paramètres : requête HTTPS vers `https://api.github.com/repos/SkyAnge05/CircuitLibre-Releases/releases/latest` (JSON plafonné à `512 Kio`) et téléchargement optionnel de l'APK uniquement depuis `github.com` / `*.github.com` / `*.githubusercontent.com` (HTTPS strict, redirections validées, plafond `120 Mio`). Aucune vérification n'est effectuée au démarrage ni en arrière-plan.

---

## Signaler une vulnérabilité

Si vous identifiez une faille de sécurité ou un fichier causant un crash reproductible :

1. **Ne publiez pas de preuve de concept ou d'exploit publiquement** avant la mise à disposition d'un correctif.
2. Signalez le problème en privé à **Nelen Nathan** (`@SkyAnge05`) via l'onglet **Security → Advisories** de ce dépôt (ou contact privé sur [github.com/SkyAnge05](https://github.com/SkyAnge05)).
3. Joignez si possible la version concernée, la plateforme (`Android` ou `Windows`) et un fichier KiCad minimal anonymisé permettant de reproduire le comportement.
