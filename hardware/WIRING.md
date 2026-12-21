# Câblage matériel — M7-SpectrumLab (`NUCLEO-H7B3ZI` sans Ethernet)

Brochage vérifié sur **`MB1363_Nucleo144_H7A3ZIQ_Schematics.pdf`** (Feuille 5, incluant les ponts `SBxx`), **`UM2408`** (Figure 18 & Table 18) et **`DS13139`** (Ch. 5, tables AF).  
Schéma KiCad correspondant : [M7-SpectrumLab.kicad_sch](kicad/M7-SpectrumLab.kicad_sch) (export PDF : [M7-SpectrumLab-Blueprint.pdf](M7-SpectrumLab-Blueprint.pdf)).

---

## Repérage des 2 rangées Zio (carte tenue avec USB ST-LINK en haut)

Chaque connecteur Zio (`CN7`, `CN8`, `CN9`, `CN10`) possède **2 rangées** (impaires `1, 3, 5...` à gauche du connecteur ; paires `2, 4, 6...` à droite du connecteur) :

- **Côté GAUCHE de la carte (`CN8` haut, `CN9` bas)** :
  - **Rangée extérieure (gauche)** = broches **impaires** (`3V3`, `GND`, `A0..A5`, `D72..D65`).
  - **Rangée intérieure (droite, côté STM32)** = broches **paires** (`D43..D50`, `D51..D64`).
- **Côté DROIT de la carte (`CN7` haut, `CN10` bas)** :
  - **Rangée intérieure (gauche, côté STM32)** = broches **impaires** (`D16..D25`, `VDDA..D34`).
  - **Rangée extérieure (droite)** = broches **paires** (`D15..D8`, `D7..D0`, `D42..D35`).

---

## Broches réservées par la carte (ne pas réutiliser)

| Broche | Usage carte |
| :--- | :--- |
| `PA13` / `PA14` | SWD (ST-LINK debug) |
| `PD8` / `PD9` | `USART3` VCP USB |
| `PB0`, `PE1`, `PB14` | LEDs utilisateur LD1 (`CN10.31`, `SB54` monté), LD2, LD3 (`CN9.29`) |
| `PC13` | Bouton utilisateur B1 |
| `PH0` | Horloge MCO 8 MHz |
| `PG8`, `PG9`, `PG10`, `PG12` | SMPS (`MB1363`) |

*(Vérifié sur le schéma `MB1363` : aucun module Ethernet monté ; `SB65` DNF donc `PA5`/`D13` est libre ; `SB56` monté / `SB57` DNF donc `D11` = `PA7`.)*

---

## CC1101 #1 (`U2`) — RX / Analyseur de spectre (`SPI1` sur `CN7`)

> **3,3 V strict** (jamais 5 V). Placer `C1 (100 nF)` + `C2 (10 µF)` au plus près de `VCC`/`GND` sur la breadboard. Vérifier la sérigraphie du connecteur 2×4 sur le module.

| Signal CC1101 | Pin STM32 | Port Zio | Position physique (USB ST-LINK en haut) | Fonction (`DS13139`) | Fil | Analyseur (`J1`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `VCC` | `3V3` | `CN8.7` | `CN8` rangée **ext. gauche**, 4e trou depuis le haut | Alim 3,3 V | Rouge | — |
| `GND` | `GND` | `CN7.8` (ou `CN8.11`) | `CN7` rangée **ext. droite**, 4e trou depuis le haut | Masse | Noir | `GND` (Pin 9) |
| `CSn` | `PD14` | `CN7.16` (`D10`) | `CN7` rangée **ext. droite**, 8e trou depuis le haut | GPIO Output (NSS logiciel) | Orange | `CH0` |
| `SCLK` | `PA5` | `CN7.10` (`D13`) | `CN7` rangée **ext. droite**, 5e trou depuis le haut | `SPI1_SCK` (`AF5`) | Jaune | `CH1` |
| `MOSI` | `PA7` | `CN7.14` (`D11`) | `CN7` rangée **ext. droite**, 7e trou depuis le haut | `SPI1_MOSI` (`AF5`) | Vert | `CH2` |
| `MISO` | `PA6` | `CN7.12` (`D12`) | `CN7` rangée **ext. droite**, 6e trou depuis le haut | `SPI1_MISO` (`AF5`) | Bleu | `CH3` |
| `GDO0` | `PD15` | `CN7.18` (`D9`) | `CN7` rangée **ext. droite**, 9e trou depuis le haut | GPIO / `TIM4_CH4` (`AF2`) | Violet | `CH4` |
| `GDO2` | `PC6` | `CN7.1` (`D16`) | `CN7` rangée **int. gauche**, 1er trou depuis le haut | GPIO Input (optionnel) | Blanc | — |

---

## CC1101 #2 (`U3`) — TX faible puissance (`SPI4` sur `CN10`, Phase 4)

> Toujours visser une antenne ou une charge/atténuateur 50 Ω sur la prise SMA avant émission. Tests banc à `PATABLE = 0x12` (-30 dBm).

| Signal CC1101 | Pin STM32 | Port Zio | Position physique (USB ST-LINK en haut) | Fonction (`DS13139`) | Fil |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VCC` | `3V3` | `CN8.7` | `CN8` rangée **ext. gauche**, 4e trou depuis le haut | Alim 3,3 V (+ `100 nF` + `10 µF`) | Rouge |
| `GND` | `GND` | `CN10.5` | `CN10` rangée **int. gauche**, 3e trou depuis le haut | Masse | Noir |
| `CSn` | `PE11` | `CN10.6` (`D5`) | `CN10` rangée **ext. droite**, 3e trou depuis le haut | GPIO Output (NSS logiciel) | Orange |
| `SCLK` | `PE12` | `CN10.26` (`D39`) | `CN10` rangée **ext. droite**, 13e trou (5e depuis le bas) | `SPI4_SCK` (`AF5`) | Jaune |
| `MOSI` | `PE14` | `CN10.8` (`D4`) | `CN10` rangée **ext. droite**, 4e trou depuis le haut | `SPI4_MOSI` (`AF5`) | Vert |
| `MISO` | `PE13` | `CN10.10` (`D3`) | `CN10` rangée **ext. droite**, 5e trou depuis le haut | `SPI4_MISO` (`AF5`) | Bleu |
| `GDO0` | `PE9` | `CN9.15` (`D71`) | `CN9` rangée **ext. gauche**, 8e trou depuis le haut | GPIO / `TIM1_CH1` (`AF1`) | Violet |
| `GDO2` | `PE15` | `CN10.30` (`D37`) | `CN10` rangée **ext. droite**, 15e trou (3e depuis le bas) | GPIO Input (optionnel) | Blanc |
