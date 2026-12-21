# M7-SpectrumLab

Analyseur de spectre Sub-GHz (433 MHz) et banc d'essai de transmission radio sur **STM32 Cortex-M7** avec modules **CC1101**, avec une évolution prévue vers la capture et le replay de signaux OOK/ASK.

## Présentation

Ce projet vise à concevoir un outil de diagnostic et d'expérimentation radio Sub-GHz piloté par un microcontrôleur STM32H7 et connecté à une interface PC en temps réel. Le développement logiciel privilégie une approche bas niveau en C (configuration des périphériques directement en code) sur une base CMake.

## Matériel

- **Carte** : Nucleo `STM32H7B3ZIT6U` (Cortex-M7, ST-LINK + port série virtuel USB).
- **Modules RF** : émetteurs-récepteurs **CC1101 433 MHz** (interface SPI, prise SMA).
- **Instrumentation** : analyseur logique USB 24 MHz (PulseView/sigrok) pour le débogage des bus, atténuateur 50 Ω pour les tests en banc filaire.
- **Interface PC** : script Python (`pyserial` + `pyqtgraph`) pour la visualisation temps réel et la commande.

## Objectifs par phases

1. **Validation SPI** : communication avec le CC1101 et lecture des registres `PARTNUM` et `VERSION`.
2. **Analyseur de spectre Sub-GHz** : balayage en fréquence (ex. 433,0–434,8 MHz), mesure du RSSI, conversion en dBm et transmission binaire temps réel vers le PC.
3. **Application PC** : affichage temps réel, Max Hold, waterfall, paramétrage de la plage et de la puissance TX, export CSV.
4. **Banc d'essai TX/RX** : liaison entre deux CC1101 sur deux bus SPI distincts à très faible puissance, mesure du RSSI et du taux d'erreur paquet (PER).
5. **Capture et replay** : acquisition OOK/ASK via `GDO0` (Timer Input Capture + DMA), décodage et rejeu de trames 433 MHz, puis extensions futures (NFC PN532 en I2C, IR).
