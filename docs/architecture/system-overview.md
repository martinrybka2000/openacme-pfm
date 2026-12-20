# System overview

OpenACME-PFM V2.0 is split into two PCBs so one reusable digital core (**Main PCB / Control Board**) can pair with swappable **ADC PCBs (Measurement Boards)** across 1-phase/3-phase and shunt/CT/Rogowski topologies.

> In the block diagrams below, **purple blocks** represent optional / variant-dependent components.

---

## Control Board (`Main PCB`)

Built around a universal **`WROOM-1`** footprint supporting two build configurations on one PCB (see [ADR-0003](adr/0003-mcu-selection.md)):

- **`ESP32-S31-WROOM-1`** (full variant): enables **RMII** to drive an external `Ethernet PHY` (`Eth mag + RJ45`) in addition to WiFi.
- **`ESP32-S3-WROOM-1`** (WiFi-only variant): leaves the Ethernet PHY section unpopulated.

Base blocks: `ESP32-S3/S31`, `USB-C + safety (TCPP01-M12)`, `LDO 3V3`, `SD card slot` (SDMMC / FAT), `LEDs`, `26-pin IDC connector` *(labelled `Goldpin connector` in the block sketches below)*.  
Optional blocks (purple): `Ethernet-PHY` + `Eth mag + RJ45`, `RS485 PHY` + `Conn` (Modbus RTU), `OLED`, `Buttons`.

![Main PCB block diagram](img/main-pcb.jpg)

---

## Measurement Board (`ADC PCB`) variants

All measurement boards share a common safe-side **26-pin IDC interface**, carry an I2C `EEPROM` storing board type and calibration constants, and can optionally host mains (`230 V AC -> 5 V DC`) and isolated (`24 V DC -> 5 V DC`) power modules ORed via Schottky diodes (see [ADR-0004](adr/0004-power-architecture.md)).

### 1. Shunt variants (`ADE9112`)

`ADE9112` integrates galvanic isolation (signal + power) internally, so the safe-side `LDO 3V3` powers the digital side of the ADC(s) and the `EEPROM`:

- **1-phase shunt:** single `ADE9112`, voltage divider (`Neutral`–`Line`), series shunt in `Line`, `SPI`, `Reset, IRQ, ZX` — [Schematic PDF](../../hardware/measurement-board/adc-1f-shunt/adc-1f-shunt/adc-1f-shunt.pdf) · [BOM](../../hardware/measurement-board/adc-1f-shunt/BOM.md).

![ADC PCB - 1-phase shunt variant](img/adc-pcb-1f-shunt.jpg)

- **3-phase shunt:** three `ADE9112` devices on `L1`, `L2`, `L3` connected in an **SPI daisy-chain** (`Reset, 3x IRQ, 3x ZX`), plus an **optional 4th `ADE9112`** (purple) monitoring `Neutral–Earth` (`N–PE`).

![ADC PCB - 3-phase shunt variant](img/adc-pcb-3f-shunt.jpg)

### 2. CT / Rogowski variants (`ADEMA124` / `ADEMA127`)

`ADEMA124` (1-phase) and `ADEMA127` (3-phase, per-line CT/Rogowski + divider inputs) are non-isolated ADCs with built-in digital Rogowski integrators. Per [ADR-0002](adr/0002-isolation-architecture.md), galvanic isolation and isolated 3.3 V ADC power are provided by **`ISOW7740`** + **`ISO6731`**:

- **1-phase CT / Rogowski:** `ADEMA124` + `ISOW7740` + `ISO6731`.

![ADC PCB - 1-phase CT/Rogowski variant](img/adc-pcb-1f-ct.jpg)

- **3-phase CT / Rogowski:** `ADEMA127` + `ISOW7740` + `ISO6731` (same footprint family as `ADEMA124`, sampling all 3 phase lines).

![ADC PCB - 3-phase CT/Rogowski variant](img/adc-pcb-3f-ct.jpg)

> **Isolation note:** On `ADEMA124/127` boards, the identification `EEPROM` connects directly to the ESP32 I2C bus on the inter-board connector and **must stay on the safe (SELV) ground domain** — never powered from `ISOW7740`'s isolated 3.3 V output (see [ADR-0004](adr/0004-power-architecture.md)).

---

## Inter-board connector (`26-pin IDC`, `2×13`, `2.54 mm`)

All Measurement Boards connect to `Main PCB` via a keyed 26-pin IDC box header (Würth **`61202621621`**, ribbon cable `Odd/Even` numbering with `GNDD` interleaved between SPI and I2C lines):

| Odd Pin | Signal | Even Pin | Signal |
| :---: | :--- | :---: | :--- |
| 1 | `+5V` | 2 | `+5V` |
| 3 | `GNDD` | 4 | `GNDD` |
| 5 | `GNDD` | 6 | `SCLK` |
| 7 | `GNDD` | 8 | `MISO` |
| 9 | `GNDD` | 10 | `MOSI` |
| 11 | `GNDD` | 12 | `~CS` |
| 13 | `GNDD` | 14 | `~DREADY` |
| 15 | `~RESET` | 16 | `ADC_DETECT` (tied to `GNDD` on ADC PCB) |
| 17 | `I2C_SDA` | 18 | `GNDD` |
| 19 | `I2C_SCL` | 20 | `IRQ1 / STDBY` |
| 21 | `ZX1` | 22 | `IRQ2` |
| 23 | `ZX2` | 24 | `IRQ3` |
| 25 | `ZX3` | 26 | `IRQ4` (optional 4th `ADE9112` `N–PE`) |

---

## Further architecture references

- [ADR-0001: ADC architecture (ADE9112 / ADEMA124 / ADEMA127)](adr/0001-adc-architecture.md)
- [ADR-0002: Measurement-side isolation (ISOW774x + ISO6731)](adr/0002-isolation-architecture.md)
- [ADR-0003: Control MCU selection (ESP32-S3 / ESP32-S31)](adr/0003-mcu-selection.md)
- [ADR-0004: Multi-source power architecture](adr/0004-power-architecture.md)
- [Current sensing & candidate sensors](current-sensors.md)
- [Requirements](../requirements/requirements.md)
