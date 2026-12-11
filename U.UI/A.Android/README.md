# 🤖 Réinitialiser un émulateur Android avec ADB

## 🎯 Objectif

À la fin de ce laboratoire, vous serez capable de :

- Identifier les appareils Android connectés
- Redémarrer un émulateur Android
- Réinitialiser complètement un émulateur
- Effacer les données d'une application
- Désinstaller une application NativeScript
- Réinstaller une application après sa réinitialisation

---

# 📱 1. Identifier les appareils Android

Afficher les appareils connectés :

```bash
adb devices
```

Exemple :

```text
List of devices attached
emulator-5554 device
```

✅ L'émulateur Android est connecté et disponible.

---

# 🔄 2. Redémarrer l'émulateur

Pour redémarrer Android sans supprimer les applications ni les données :

```bash
adb -s emulator-5554 reboot
```

Cette commande redémarre uniquement l'appareil sélectionné.

✅ Les applications installées et leurs données sont conservées.

---

# 🧹 3. Réinitialiser complètement l'émulateur

⚠️ **Attention : cette opération supprime les applications installées, les paramètres et les données utilisateur de l'émulateur.**

## Étape 1 : Afficher les émulateurs disponibles

```bash
emulator -list-avds
```

Exemple :

```text
Pixel_9a
```

## Étape 2 : Arrêter l'émulateur

```bash
adb -s emulator-5554 emu kill
```

## Étape 3 : Réinitialiser l'émulateur

```bash
emulator -avd Pixel_9a -wipe-data
```
<details>

```powershell
INFO         | Android emulator version 37.3.10.0 (build_id 16970787) (CL:N/A)
INFO         | Graphics backend: gfxstream
INFO         | Found systemPath /Users/valiha/Library/Android/sdk/system-images/android-37.0/google_apis_playstore/arm64-v8a/
INFO         | Saving last run QEMU version for the AVD to 2
INFO         | Guest usage of host flag 'VulkanVirtualQueue' will be ignored.
INFO         | Increasing RAM size to 4096MB
INFO         | Guest GLES Driver: Auto (ext controls)
INFO         | API level 37 requires GLES 3.1, using ANGLE on Vulkan for GLES.
INFO         | emuglConfig_init: vulkan_mode_selected:host gles_mode_selected:angle
INFO         | Checking system compatibility:
INFO         |   Checking: hasSufficientDiskSpace
INFO         |      Ok: Disk space requirements to run avd: `Pixel_9a` are met
INFO         |   Checking: hasSufficientHwGpu
INFO         |      Ok: Hardware GPU requirements to run avd: `Pixel_9a` are passed
INFO         |   Checking: hasSufficientSystem
INFO         |      Ok: System requirements to run avd: `Pixel_9a` are met
FATAL        | Running multiple emulators with the same AVD is an experimental feature.Please use -read-only flag to enable this feature.
```
    
</details>

Remplacer `Pixel_9_API_36` par le nom réel de votre émulateur.

✅ L'émulateur redémarre avec ses données utilisateur réinitialisées.

---

# 🗑️ 4. Effacer les données d'une application NativeScript

Il n'est pas toujours nécessaire de réinitialiser complètement Android.

On peut simplement supprimer les données d'une application.

## Étape 1 : Identifier l'application

Dans le projet NativeScript, ouvrir :

```text
nativescript.config.ts
```

Exemple :

```typescript
export default {
    id: 'org.nativescript.myapp'
};
```

L'identifiant de l'application est :

```text
org.nativescript.myapp
```

## Étape 2 : Effacer les données

```bash
adb -s emulator-5554 shell pm clear org.nativescript.myapp
```

Résultat attendu :

```text
Success
```

✅ L'application reste installée, mais ses données locales sont effacées.

---

# ❌ 5. Désinstaller une application NativeScript

Pour supprimer complètement une application :

```bash
adb -s emulator-5554 uninstall org.nativescript.myapp
```

Résultat attendu :

```text
Success
```

✅ L'application est désinstallée de l'émulateur.

---

# 🚀 6. Réinstaller l'application NativeScript

Depuis le répertoire du projet NativeScript :

```bash
ns run android
```

Cette commande permet de compiler, installer et exécuter l'application sur l'appareil Android disponible.

---

# 🔍 7. Vérifier les applications installées

Afficher les applications installées :

```bash
adb -s emulator-5554 shell pm list packages
```

Rechercher une application particulière :

### macOS / Linux

```bash
adb -s emulator-5554 shell pm list packages | grep nativescript
```

### Windows PowerShell

```powershell
adb -s emulator-5554 shell pm list packages | Select-String nativescript
```

---

# 📚 8. Résumé des commandes

| Opération | Commande |
|-----------|----------|
| Lister les appareils | `adb devices` |
| Redémarrer Android | `adb -s emulator-5554 reboot` |
| Lister les émulateurs | `emulator -list-avds` |
| Arrêter l'émulateur | `adb -s emulator-5554 emu kill` |
| Réinitialiser l'émulateur | `emulator -avd Pixel_9_API_36 -wipe-data` |
| Effacer les données d'une application | `adb shell pm clear PACKAGE_ID` |
| Désinstaller une application | `adb uninstall PACKAGE_ID` |
| Lister les applications | `adb shell pm list packages` |
| Exécuter NativeScript | `ns run android` |

---

# 🧪 Travaux pratiques

## Exercice 1 : Identifier l'émulateur

Exécuter :

```bash
adb devices
```

Noter l'identifiant de l'émulateur.

---

## Exercice 2 : Redémarrer Android

```bash
adb -s emulator-5554 reboot
```

Attendre le redémarrage complet.

Vérifier :

```bash
adb devices
```

---

## Exercice 3 : Réinitialiser une application

Identifier le nom du paquet de votre application NativeScript.

Exécuter :

```bash
adb shell pm clear PACKAGE_ID
```

Remplacer `PACKAGE_ID` par l'identifiant réel de votre application.

---

## Exercice 4 : Réinstaller l'application

Désinstaller :

```bash
adb uninstall PACKAGE_ID
```

Puis réinstaller depuis votre projet NativeScript :

```bash
ns run android
```

---

# ⚠️ Précautions

- Ne jamais utiliser `-wipe-data` sans avoir vérifié le nom de l'émulateur.
- La commande `adb reboot` ne supprime pas les données.
- La commande `pm clear` efface les données locales de l'application.
- La commande `adb uninstall` supprime l'application.
- La commande `-wipe-data` réinitialise les données utilisateur de l'émulateur Android.

---

# ✅ Compétences développées

- Administration Android en ligne de commande
- Utilisation d'ADB
- Gestion des émulateurs Android
- Gestion des applications installées
- Débogage d'applications NativeScript
- Réinitialisation d'environnements de développement
- Automatisation des opérations Android
