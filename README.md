# LBC Launcher — APK

Écran d'accueil pour Google TV / Android TV, en français, inspiré de l'Apple TV.

## Télécharger

**Lien fixe (toujours la dernière version)** : [LBC-Launcher.apk](LBC-Launcher.apk)
`https://raw.githubusercontent.com/Griiinch/LBC-Launcher-APK/main/LBC-Launcher.apk`

**Version 5.3.8** : [LBC-Launcher-5.3.8.apk](LBC-Launcher-5.3.8.apk)

SHA-256 : `9181a3f6f8b6a4db0b55a56db0763447895b8adc9f04c34efca41d65d6c19f40`

## Installer

1. Copie l'APK sur la TV (clé USB, ou une app comme *Send Files to TV* / *Downloader*).
2. Ouvre-le avec un gestionnaire de fichiers et autorise l'installation d'applications inconnues si la TV le demande.
3. Dans LBC Launcher : **Paramètres → Optimiser la TV → Launcher par défaut**.

Les nouvelles versions s'installent par-dessus l'ancienne, sans perdre les réglages.

## Mises à jour automatiques

À partir de la 3.1, LBC Launcher lit [`update.json`](update.json) toutes les heures et propose la nouvelle version.
Pour publier une version : ajoute l'APK ici (et remplace `LBC-Launcher.apk` par une copie), puis mets à jour `versionCode`, `versionName`, `apk`, `sha256` et `notes` dans `update.json`.

## Voix de LBC Assistant

Le dossier `voix/` contient les phrases enregistrées, téléchargées par l'application quand une voix est choisie.
Voix de synthèse : Piper, SIWIS (CC BY 4.0) et UPMC Jessica et Pierre (CC BY-SA 4.0) ; Supertonic 3 de Supertone (OpenRAIL-M).
