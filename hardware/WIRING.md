# Câblage matériel — M7-SpectrumLab (`NUCLEO-H7B3ZI` sans Ethernet)

Brochage vérifié sur **`UM2408`** (Table 18 — `NUCLEO-H7A3ZI-Q` / `H7B3ZI`, sans Ethernet) et **`DS13139`** (Ch. 5, tables AF).  
Schéma KiCad correspondant : [M7-SpectrumLab.kicad_sch](file:///D:/Users/taoba/CLionProjects/STM32/M7-SpectrumLab/hardware/kicad/M7-SpectrumLab.kicad_sch) (export PDF : [M7-SpectrumLab-Blueprint.pdf](file:///D:/Users/taoba/CLionProjects/STM32/M7-SpectrumLab/hardware/M7-SpectrumLab-Blueprint.pdf)).

---

## Broches réservées par la carte (ne pas réutiliser)

| Broche | Usage carte |
| :--- | :--- |
| `PA13` / `PA14` | SWD (ST-LINK debug) |
| `PD8` / `PD9` | `USART3` VCP USB |
| `PB0`, `PE1`, `PB14` | LEDs utilisateur LD1 (`CN10.31`), LD2, LD3 (`CN9.29`) |
| `PC13` | Bouton utilisateur B1 |
| `PH0` | Horloge MCO 8 MHz |
| `PG8`, `PG9`, `PG10`, `PG12` | SMPS (si carte `MB1363`) |

*(Note : la carte n'ayant pas de module Ethernet, `PA1`, `PA2`, `PC1`, `PC4`, `PC5`, `PB13`, `PG11`, `PG13`, `PG14` sont libres).*

---

## CC1101 #1 (`U2`) — RX / Analyseur de spectre (`SPI1` sur `CN7`)

> **3,3 V strict** (jamais 5 V). Placer `C1 (100 nF)` + `C2 (10 µF)` au plus près de `VCC`/`GND` sur la breadboard. Vérifier la sérigraphie du connecteur 2×4 sur le module.

| Signal CC1101 | Pin STM32 | Connecteur Nucleo | Fonction (`DS13139`) | Fil | Analyseur logique (`J1`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VCC` | `3V3` | `CN8.7` | Alim 3,3 V | Rouge | — |
| `GND` | `GND` | `CN8.11` / `CN7.8` | Masse | Noir | `GND` (Pin 9) |
| `CSn` | `PD14` | `CN7.16` (`D10`) | GPIO Output (NSS logiciel) | Orange | `CH0` |
| `SCLK` | `PA5` | `CN7.10` (`D13`) | `SPI1_SCK` (`AF5`) | Jaune | `CH1` |
| `MOSI` | `PA7` | `CN7.14` (`D11`) | `SPI1_MOSI` (`AF5`) | Vert | `CH2` |
| `MISO` | `PA6` | `CN7.12` (`D12`) | `SPI1_MISO` (`AF5`) | Bleu | `CH3` |
| `GDO0` | `PD15` | `CN7.18` (`D9`) | GPIO / `TIM4_CH4` (`AF2`, capture Phase 5) | Violet | `CH4` |
| `GDO2` | `PC6` | `CN7.1` (`D16`) | GPIO Input (optionnel) | Blanc | — |

---

## CC1101 #2 (`U3`) — TX faible puissance (`SPI4` sur `CN10`, Phase 4)

> Toujours visser une antenne ou une charge/atténuateur 50 Ω sur la prise SMA avant émission. Tests banc à `PATABLE = 0x12` (-30 dBm).

| Signal CC1101 | Pin STM32 | Connecteur Nucleo | Fonction (`DS13139`) | Fil |
| :--- | :--- | :--- | :--- | :--- |
| `VCC` | `3V3` | `CN8.7` | Alim 3,3 V (+ `100 nF` + `10 µF`) | Rouge |
| `GND` | `GND` | `CN10.5` / `CN10.17` | Masse | Noir |
| `CSn` | `PE11` | `CN10.6` (`D5`) | GPIO Output (NSS logiciel) | Orange |
| `SCLK` | `PE12` | `CN10.26` (`D39`) | `SPI4_SCK` (`AF5`) | Jaune |
| `MOSI` | `PE14` | `CN10.8` (`D4`) | `SPI4_MOSI` (`AF5`) | Vert |
| `MISO` | `PE13` | `CN10.10` (`D3`) | `SPI4_MISO` (`AF5`) | Bleu |
| `GDO0` | `PE9` | `CN9.15` (`D71`) | GPIO / `TIM1_CH1` (`AF1`) | Violet |
| `GDO2` | `PE15` | `CN10.30` (`D37`) | GPIO Input (optionnel) | Blanc |
