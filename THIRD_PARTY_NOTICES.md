# Dépendances tierces et attributions — CircuitLibre

Les binaires officiels de **CircuitLibre** (APK Android et installateur Windows MSI) embarquent les bibliothèques open-source suivantes, chacune régie par sa propre licence :

## Bibliothèques Kotlin / Android / Desktop
- **Kotlin et coroutines** : [Kotlin](https://github.com/JetBrains/kotlin) et [kotlinx.coroutines](https://github.com/Kotlin/kotlinx.coroutines) — **Apache-2.0**
- **AndroidX, Jetpack Compose, Material 3, Lifecycle, Activity** : [Android Open Source Project](https://android.googlesource.com/platform/frameworks/support/) — **Apache-2.0**
- **Compose Multiplatform et Skiko** (Windows Desktop) : [JetBrains Compose Multiplatform](https://github.com/JetBrains/compose-multiplatform) et [Skiko](https://github.com/JetBrains/skiko) — **Apache-2.0**
- **Dagger / Hilt** : [Google Dagger](https://github.com/google/dagger) — **Apache-2.0**

## Bibliothèques natives embarquées (Simulation SPICE)
- **ngspice** (`libngspice.so` Android arm64-v8a, `ngspice.dll` Windows x64) : [ngspice](https://ngspice.sourceforge.io/) — **Modified BSD (BSD-3-Clause)**
- **LLVM libc++** (`libc++_shared.so` Android) : [LLVM Project](https://llvm.org/) — **Apache-2.0 with LLVM Exception**
- **OpenMP Runtime** (`libomp140.x86_64.dll` Windows x64) : Runtime OpenMP / LLVM redistribué avec `ngspice`
- **libsndfile** (`sndfile.dll` Windows x64, dépendance dynamique de `ngspice`) : [libsndfile](https://github.com/libsndfile/libsndfile) — **LGPL-2.1-or-later**
- **libsamplerate** (`samplerate.dll` Windows x64, dépendance dynamique de `ngspice`) : [libsamplerate](https://github.com/libsndfile/libsamplerate) — **BSD-2-Clause**

## Bibliothèques et formats KiCad (non redistribués)
- **Bibliothèques 3D officielles KiCad (`kicad-packages3D`)** : **CC-BY-SA 4.0** (avec exception KiCad pour les designs). CircuitLibre ne redistribue aucune copie de ces bibliothèques ; les modèles `.wrl` / `.glb` officiels sont téléchargés uniquement à la demande depuis GitLab par l'utilisateur.
