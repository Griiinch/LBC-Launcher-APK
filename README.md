# LBC Launcher — APK

Écran d'accueil pour Google TV / Android TV, en français, inspiré de l'Apple TV.

## Télécharger

**Lien fixe (toujours la dernière version)** : [LBC-Launcher.apk](LBC-Launcher.apk)
`https://raw.githubusercontent.com/Griiinch/LBC-Launcher-APK/main/LBC-Launcher.apk`

**Version 4.9.5** : [LBC-Launcher-4.9.5.apk](LBC-Launcher-4.9.5.apk)

SHA-256 : `d6ad4d5ec59da2ca3ae846f9427e11d2bc0a5754e1a183ba234afda6d4a92d68`

## Installer

1. Copie l'APK sur la TV (clé USB, ou une app comme *Send Files to TV* / *Downloader*).
2. Ouvre-le avec un gestionnaire de fichiers et autorise l'installation d'applications inconnues si la TV le demande.
3. Dans LBC Launcher : **Paramètres → Optimiser la TV → Launcher par défaut**.

Les nouvelles versions s'installent par-dessus l'ancienne, sans perdre les réglages.

## Mises à jour automatiques

À partir de la 3.1, LBC Launcher lit [`update.json`](update.json) toutes les heures et propose la nouvelle version.
Pour publier une version : ajoute l'APK ici (et remplace `LBC-Launcher.apk` par une copie), puis mets à jour `versionCode`, `versionName`, `apk`, `sha256` et `notes` dans `update.json`.
