# Câblage matériel — M7-SpectrumLab

Référence : `DS13139` (Ch. 5, fonctions `AF`) et `UM2408` (§7.16–7.17, connecteurs Zio/Morpho).

## Broches réservées par la NUCLEO-H7B3ZI (ne pas réutiliser)

| Broche | Usage carte |
| :--- | :--- |
| `PA13` / `PA14` | SWD (ST-LINK debug) |
| `PD8` / `PD9` | `USART3` VCP USB |
| `PB0`, `PE1`, `PB14` | LEDs utilisateur LD1, LD2, LD3 |
| `PC13` | Bouton utilisateur B1 |
| `PH0` | Horloge MCO 8 MHz |

## CC1101 #1 — RX / Analyseur de spectre (SPI #1)

> Vérifier la sérigraphie exacte du connecteur 2×4 sur le module CC1101 avant branchement (**3,3 V strict, jamais 5 V**).

| Signal CC1101 | Broche STM32 | Connecteur Nucleo | Fonction (`AF`) | Fil | Analyseur logique |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VCC` | `3V3` | CNx | Alim 3,3 V (+ 100 nF + 10 µF) | Rouge | — |
| `GND` | `GND` | CNx | Masse | Noir | `GND` |
| `CSn` | `À définir` | CNx | GPIO Output (NSS logiciel) | Orange | `CH0` |
| `SCLK` | `À définir` | CNx | `SPIx_SCK` | Jaune | `CH1` |
| `MOSI` | `À définir` | CNx | `SPIx_MOSI` | Vert | `CH2` |
| `MISO` | `À définir` | CNx | `SPIx_MISO` | Bleu | `CH3` |
| `GDO0` | `À définir` | CNx | GPIO / `TIMx_CHy` (capture Phase 5) | Violet | `CH4` |
| `GDO2` | `À définir` | CNx | GPIO Input (optionnel) | Blanc | — |

## CC1101 #2 — TX faible puissance (SPI #2, Phase 4)

| Signal CC1101 | Broche STM32 | Connecteur Nucleo | Fonction (`AF`) | Fil |
| :--- | :--- | :--- | :--- | :--- |
| `VCC` | `3V3` | CNx | Alim 3,3 V (+ 100 nF + 10 µF) | Rouge |
| `GND` | `GND` | CNx | Masse | Noir |
| `CSn` | `À définir` | CNx | GPIO Output | — |
| `SCLK` | `À définir` | CNx | `SPIy_SCK` | — |
| `MOSI` | `À définir` | CNx | `SPIy_MOSI` | — |
| `MISO` | `À définir` | CNx | `SPIy_MISO` | — |
| `GDO0` | `À définir` | CNx | GPIO | — |
| `GDO2` | `À définir` | CNx | GPIO | — |
