# LBC Launcher — APK

Écran d'accueil pour Google TV / Android TV, en français, inspiré de l'Apple TV.

## Télécharger

**Lien fixe (toujours la dernière version)** : [LBC-Launcher.apk](LBC-Launcher.apk)
`https://raw.githubusercontent.com/Griiinch/LBC-Launcher-APK/main/LBC-Launcher.apk`

**Version 3.2** : [LBC-Launcher-3.2.apk](LBC-Launcher-3.2.apk)

SHA-256 : `3df223d660895f5ba1b5b857e8aa9c9e0ac16566a34486ed5948601e65bbfab4`

## Installer

1. Copie l'APK sur la TV (clé USB, ou une app comme *Send Files to TV* / *Downloader*).
2. Ouvre-le avec un gestionnaire de fichiers et autorise l'installation d'applications inconnues si la TV le demande.
3. Dans LBC Launcher : **Paramètres → Optimiser la TV → Launcher par défaut**.

Les nouvelles versions s'installent par-dessus l'ancienne, sans perdre les réglages.

## Mises à jour automatiques

À partir de la 3.1, LBC Launcher lit [`update.json`](update.json) toutes les heures et propose la nouvelle version.
Pour publier une version : ajoute l'APK ici (et remplace `LBC-Launcher.apk` par une copie), puis mets à jour `versionCode`, `versionName`, `apk`, `sha256` et `notes` dans `update.json`.
