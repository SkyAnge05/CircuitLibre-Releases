# Rapport de Release CircuitLibre v0.13.2

🌐 **Langue / Language :** [🇫🇷 Français](./RELEASE-0.13.2.md) | [🇬🇧 Read in English](./RELEASE-0.13.2.en.md)

**Version :** 0.13.2  
**Code Version :** 45  
**Date :** 21 Décembre 2026  
**Licence :** CC BY-NC 4.0 (Creative Commons Attribution - Pas d'Utilisation Commerciale 4.0 International)  

---

## 1. Nouveautés et Améliorations Majeures

La version **v0.13.2** de CircuitLibre introduit le nouveau **Centre de Diagnostic Global et d'Observabilité 100 % Local**, un durcissement complet de la confidentialité et de la sécurité des données, l'officialisation de la licence CC BY-NC 4.0, ainsi que la consolidation de la refactorisation d'architecture et de la compatibilité AGP 9.5.3.

### 🛡️ Centre de Diagnostic Global & Observabilité (Android & Windows Desktop)
- **Ring Buffer Local et Gestionnaire Unifié (`DiagnosticStore`, `DiagnosticModels`) :** Stockage circulaire de 100 événements en mémoire avec déduplication intelligente basée sur le TTL et disjoncteur anti-boucle pour prévenir le spammage de logs.
- **IHM de Consultation et Filtrage (`ViewerDiagnosticsSheets.kt`, `DesktopViewerScreen.kt`) :**
  - Interfaces modales adaptées pour Android et Windows Desktop avec filtrage par sévérité (`ALL`, `FATAL`, `ERROR`, `WARNING`, `INFO`).
  - Affichage optimisé avec `LazyColumn`, défilement bidirectionnel, coloration synthétique et conteneurs de sélection de texte (`SelectionContainer`) autorisant la copie instantanée.
- **Signalement d'Issues GitHub Automatisé et Sécurisé (`GitHubIssueUrlBuilder`) :**
  - Génération semi-automatique d'URL vers GitHub Issues pré-remplissant le titre, la version applicative, l'OS, le modèle d'appareil et le rapport d'erreur anonymisé.
  - Plafonnement strict à 4 000 caractères pour respecter les limites des navigateurs Web.
  - Isolation du contenu du rapport par des balises de code fences Markdown dynamiques (évitant toute injection de balise).
- **Collecte des Crashs Système et Natifs :**
  - Intégration d'API 30+/31+ `ApplicationExitInfo` sur Android pour consigner les crashs NDK, ANR et fermetures par Low Memory Killer (LMK).
  - Gestionnaire de crash Desktop (`DesktopCrashHandler`) plafonné à 256 Ko, résistant aux OOM.
  - Remontée d'erreurs enrichie pour les shaders GL, le rendu 3D, le banc SPICE et le module de mise à jour.

### 🔐 Durcissement de Sécurité & Confidentialité
- **Censure Automatique des Chemins Personnels (`DiagnosticSanitizer`) :**
  - Détection et redaction systématique des répertoires personnels et des chemins de stockage (`C:\Users\...`, `/sdcard/`, `/storage/emulated/0/`, `/data/user/0/...`).
  - Substitution par des jetons anonymisés (`<user_path>/...`) protégeant la vie privée de l'utilisateur.
- **Protection du Logcat Système & Validation Markdown :**
  - Limitation des entrées Logcat dans `ErrorManager.safeLog` à 2 048 caractères assainis sans déversement de stacktraces brutes.
  - Échappement systématique des caractères spéciaux et contrôle des liens sortants.

### 📜 Licence Officielle CC BY-NC 4.0
- **Publication sous licence CC BY-NC 4.0 :**
  - L'application CircuitLibre et l'ensemble de son code source sont officiellement régis par la licence Creative Commons Attribution - Pas d'Utilisation Commerciale 4.0 International.
  - Usage gratuit garanti pour l'apprentissage, les étudiants, les makers et l'usage personnel. Usage commercial strictly réservé.

### ⚙️ Découplage State-Machine & Infrastructure Build
- **Refactorisation `ViewerViewModel` en 5 Délégués :**
  - Séparation des responsabilités : `SessionStateDelegate`, `DocumentLifecycleDelegate`, `SelectionAndCrossProbeDelegate`, `SpiceSimulationDelegate`, `VisibilityAndLayersDelegate`.
  - Mutation réactive d'état unifiée par `ViewerStateMutator`.
- **Compatibilité Native AGP 9.5.3 & Built-in Kotlin :**
  - Adoption de la chaîne d'outils Android Gradle Plugin 9.5.3, Hilt 2.59.2 et suppression des plugins dépréciés.
  - Support de la suite de tests de capture d'écran Compose.
- **Correctifs JNI Ngspice sur Windows :**
  - Préchargement des DLL C++ Redistributable (`msvcp140.dll`, etc.) et drapeau `--enable-native-access=ALL-UNNAMED` sécurisant les exécutions natifs JVM.

### 🎨 Ergonomie Adaptative, Comparateur d'Empreintes 2D & Multilingue
- **Interface Obsidian Precision 4 Angles :** Layouts optimisés Smartphone Portrait, Smartphone Paysage (2 panneaux), Tablette et Desktop.
- **Comparateur 2D d'Empreintes KiCad :** Analyse visuelle côte à côte 1:1 et superposition (0,0) avec calcul des écarts dimensionnels.
- **Internationalisation Bilingue Instantanée (FR / EN / Auto) :** 730+ chaînes traduites et 70+ termes EDA spécialisés.

---

## 2. Validation & Métriques de Qualité

* [x] **Tests Unitaires `:core` :** 220 / 220 PASS
* [x] **Tests UI & Instrumentés `:app` :** 73 / 73 PASS
* [x] **Tests JVM `:desktop` :** 30 / 30 PASS
* [x] **Total suite de tests :** 323 / 323 PASS (0 échec, 0 régression)
* [x] **Compilation Android (`:app:assembleDebug` / `:app:assembleRelease`) :** PASS
* [x] **Packaging Windows (`:desktop:packageMsi`) :** PASS (`CircuitLibre-0.13.2.msi`)

---

## 3. Livrables et Artefacts

* APK Android : `CircuitLibre-0.13.2-debug.apk` / `app-release.apk`
* Installateur Windows : `CircuitLibre-0.13.2.msi`
* Documentation technique et rapports de vérification synchronisés.
