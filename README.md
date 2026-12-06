# arduino-fw-desk

Releases OTA du firmware `Desk_Firmware` (ESP32-C3 SuperMini, contrôleur de bureau assis-debout).

Le code source est dans `projets_arduino` (dossier `Desk_Firmware/`). Ce dépôt ne contient que les artefacts de mise à jour :

- `versions-desk.json` : liste des versions publiées, lue par l'appareil (`releases/latest/download/versions-desk.json`)
- `Desk_Firmware.ino.bin` : binaire ESP32-C3 de chaque release (nom d'asset fixe, sans suffixe de version)

Publication : mettre à jour `versions.json` ici (nouvelle version en tête, 10 entrées maximum), puis créer la release avec les deux assets.
