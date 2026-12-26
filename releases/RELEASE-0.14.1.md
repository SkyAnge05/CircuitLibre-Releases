# Rapport de Release CircuitLibre v0.14.1

🌐 **Langue / Language :** [🇫🇷 Français](./RELEASE-0.14.1.md) | [🇬🇧 Read in English](./RELEASE-0.14.1.en.md)

**Version :** 0.14.1  
**Code Version :** 47  
**Date :** 26 Décembre 2026  
**Licence :** PolyForm Noncommercial 1.0.0 (code & binaires) · CC BY-NC 4.0 (documentation & exemples)

---

## 1. Nouveautés (`v0.14.1`)

Cette version corrective permet aux utilisateurs déjà en **`v0.14.0`** de recevoir automatiquement la notification de mise à jour et d'obtenir le **compteur communautaire anonyme (opt-in)** ainsi que le **durcissement sécurité/confidentialité** :

### 🛡️ Compteur Communautaire Anonyme (Opt-in) & Confidentialité
- **Désactivé par défaut :** zéro trafic réseau tant que l'utilisateur n'active pas explicitement l'interrupteur dans les Paramètres (Android & Windows Desktop).
- **Hash mensuel rotatif & plafond 24 h :** envoie au maximum **1 ping toutes les 24 h** contenant un hash `SHA-256` rotatif chaque mois (aucune corrélation possible d'un mois à l'autre), la plateforme et la version (`User-Agent` neutre `CircuitLibre`, allowlist HTTPS stricte).
- **Zéro donnée sensible :** aucune adresse IP stockée, aucune donnée GPS, aucun nom de fichier ni contenu KiCad collecté.
- **Statistiques agrégées dans *À propos* :** chargées uniquement si l'opt-in est actif, avec seuil de **k-anonymité (≥ 5 appareils par pays)** et purge automatique côté serveur après 35 jours.
- **Consentement strictement local :** exclu de l'export/import de profil JSON ainsi que des sauvegardes Android (`allowBackup="false"`, règles cloud/D2D).

### 🔒 Durcissement Sécurité & Fiabilité
- **Routes explicites `/ping` et `/stats`** dans `HttpUrlConnectionTransport` avec en-tête `User-Agent: CircuitLibre` et `Accept: application/json`.
- **Allowlist HTTPS restreinte** à `circuitlibre-stats.circuitlibre.workers.dev` et `*.circuitlibre.workers.dev`.
- **Backend Cloudflare Worker durci :** lecture streamée bornée à `512` octets UTF-8 (anti-DoS *chunked*), contrôle `Content-Type: application/json`, rejet des clés JSON inconnues, et en-têtes `x-content-type-options: nosniff` / `referrer-policy: no-referrer`.
- **Écritures atomiques cohérentes** sur Android (`Files.move` + `fd.sync()`) et Windows Desktop (`writeTextAtomic`), et sérialisation des pings par `Mutex`.

---

## 2. Validation & Métriques de Qualité

* [x] **Tests Unitaires `:core` :** 267 / 267 PASS
* [x] **Tests Unitaires `:app` :** 81 / 81 PASS
* [x] **Tests JVM `:desktop` :** 30 / 30 PASS
* [x] **Total suite de tests :** 378 / 378 PASS (0 échec, 0 régression)
* [x] **Compilation Android (`:app:assembleDebug` / `:app:assembleRelease`) :** PASS (`CircuitLibre-0.14.1-release.apk`)
* [x] **Packaging Windows (`:desktop:packageMsi`) :** PASS (`CircuitLibre-0.14.1.msi`)

---

## 3. Livrables et Artefacts

* APK Android signé : `CircuitLibre-0.14.1-release.apk` (`v0.14.1`, `versionCode 47`)
* Installateur Windows : `CircuitLibre-0.14.1.msi`
* Empreintes de vérification : `SHA256SUMS.txt`
