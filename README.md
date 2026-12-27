# LBC Launcher — APK

Écran d'accueil pour Google TV / Android TV, en français, inspiré de l'Apple TV.

## Télécharger

**Lien fixe (toujours la dernière version)** : [LBC-Launcher.apk](LBC-Launcher.apk)
`https://raw.githubusercontent.com/Griiinch/LBC-Launcher-APK/main/LBC-Launcher.apk`

**Version 5.0.1** : [LBC-Launcher-5.0.1.apk](LBC-Launcher-5.0.1.apk)

SHA-256 : `95b465182282f1c2a1cdd1d0bdd9161d075d95eb907cdae2a12a3e0f48b54624`

## Installer

1. Copie l'APK sur la TV (clé USB, ou une app comme *Send Files to TV* / *Downloader*).
2. Ouvre-le avec un gestionnaire de fichiers et autorise l'installation d'applications inconnues si la TV le demande.
3. Dans LBC Launcher : **Paramètres → Optimiser la TV → Launcher par défaut**.

Les nouvelles versions s'installent par-dessus l'ancienne, sans perdre les réglages.

## Mises à jour automatiques

À partir de la 3.1, LBC Launcher lit [`update.json`](update.json) toutes les heures et propose la nouvelle version.
Pour publier une version : ajoute l'APK ici (et remplace `LBC-Launcher.apk` par une copie), puis mets à jour `versionCode`, `versionName`, `apk`, `sha256` et `notes` dans `update.json`.
