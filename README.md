# M7-SpectrumLab ("Cagou")

Analyseur de spectre Sub-GHz (433 MHz) et banc d'essai de transmission radio sur **STM32 Cortex-M7** avec modules **CC1101**, conçu dans une logique bas niveau (configuration des périphériques directement en C via CMSIS / registres sur socle CMake STM32CubeMX).

---

## Matériel ciblé

- **MCU / Carte** : `STM32H7B3ZIT6U` (NUCLEO-H7B3ZI-Q, Cortex-M7) avec sonde **ST-LINK** intégrée et **VCP** (Virtual COM Port USB).
- **RF Sub-GHz** : modules **CC1101 433 MHz** (interface SPI mode 0, connecteur 2×4, prise SMA).
- **Instrumentation** : analyseur logique USB 24 MHz 8 canaux (PulseView / sigrok), atténuateur SMA 50 Ω optionnel pour banc filaire.

### Points de vigilance matériel

> [!CAUTION]
> **Vérification PCB avant le premier flash (`MB1363` vs `MB1364`)**
> Vérifier le code `MBxxxx` sous la Nucleo avant de flasher :
> - `MB1364` (LDO) : `USE_PWR_LDO_SUPPLY` / `PWR_LDO_SUPPLY` (configuration actuelle générée dans `Core/Src/main.c`).
> - `MB1363` (SMPS) : nécessite `USE_PWR_DIRECT_SMPS_SUPPLY` / `PWR_DIRECT_SMPS_SUPPLY`.
> Une incompatibilité coupe `VCORE` au démarrage et bloque SWD (récupérable via `BOOT0 = 3.3V` ou *Connect Under Reset*).

- **Alimentation & logique 3,3 V strictes** sur le CC1101 (ne jamais alimenter ou piloter en 5 V).
- **SPI CC1101** : Mode 0 (`CPOL=0`, `CPHA=0`), `f_SCLK <= 6 MHz`, attendre `MISO = 0` (`CHIP_RDYn`) après passage de `CSn` à l'état bas avant le premier octet.
- **Sécurité RF** : ne jamais émettre sans antenne ou charge 50 Ω ; essais de banc à très faible puissance (`PATABLE = 0x12`, `-30 dBm`), dans le respect de la réglementation ISM 433 MHz.

---

## Architecture logicielle

- **Socle CubeMX minimal** (`Core/`, `Drivers/`, `cmake/`) : démarrage, MPU, horloges, script linker `STM32H7B3xx_FLASH.ld`.
- **Développement bas niveau en C** : configuration des périphériques (GPIO, `USART3` VCP, `SPI1`/`SPI2`, Timers/DMA) directement en C (registres CMSIS `stm32h7b3xx.h`), sans dépendre de l'assistant graphique CubeMX pour chaque périphérique.

---

## Build & Flash

### Prérequis

- **STM32CubeCLT** (`arm-none-eabi-gcc`, `CMake`, `Ninja`, `ST-LINK_gdbserver`, `STM32_Programmer_CLI`).

### En ligne de commande (PowerShell)

```powershell
# Configurer et compiler (Preset Debug)
cmake --preset Debug
cmake --build --preset Debug

# Flasher directement via ST-LINK (SWD)
cmake --build --preset Debug --target flash
# ou directement :
STM32_Programmer_CLI -c port=SWD -w build/Debug/M7-SpectrumLab.elf -v -rst
```

Les binaires générés dans `build/Debug/` sont `M7-SpectrumLab.elf`, `M7-SpectrumLab.hex` et `M7-SpectrumLab.bin`.

### Dans CLion

1. **Settings > Build, Execution, Deployment > Toolchains** : placer **`STM32CubeCLT`** en priorité au-dessus de `WSL`.
2. **Settings > Build, Execution, Deployment > CMake > `Debug - Debug`** : sélectionner **Toolchain : `STM32CubeCLT`** puis recharger CMake.
3. Utiliser la configuration **`STM32 Flash`** (Debug/Flash via `ST-LINK_gdbserver`) ou la cible CMake **`flash`** (Flash direct via `STM32_Programmer_CLI`).

---

## Feuille de route

1. **Phase 1 — Socle & Validation SPI** : VCP (`USART3` à 921600 bauds), pilote SPI mode 0, lecture `PARTNUM` / `VERSION` du CC1101 et capture à l'analyseur logique.
2. **Phase 2 — Analyseur de spectre Sub-GHz** : balayage 433,0–434,8 MHz, lecture `RSSI (0x34)`, conversion dBm, trames binaires temps réel vers le PC.
3. **Phase 3 — Application PC Python** (`pyserial` + `pyqtgraph`) : spectre temps réel, Max Hold, waterfall, commandes et export CSV.
4. **Phase 4 — Chaîne TX/RX faible puissance** : 2 bus SPI distincts, trames personnalisées, mesure RSSI et PER selon `PATABLE`.
5. **Phase 5 — Évolution Flipper Zero** : capture OOK/ASK via `GDO0` (Timer Input Capture + DMA), décodage/replay 433 MHz, extensions futures (PN532 I2C, IR).
