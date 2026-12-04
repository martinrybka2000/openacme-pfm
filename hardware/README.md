# Hardware

Two-board modular design (**KiCad 10**):

- `control-board/` — universal `Main PCB` KiCad project using an `ESP32-S3-WROOM-1` (WiFi) or `ESP32-S31-WROOM-1` (WiFi + RMII Ethernet), USB-C (`TCPP01-M12`), SD card slot (SDMMC), LEDs, 3.3 V LDO, plus optional Ethernet PHY + RJ45, RS485 PHY, OLED, and buttons (managed via KiCad 10 Design Variants).
- `measurement-board/` — separate KiCad projects for each swappable `ADC PCB` front-end (each carrying a safe-side I2C identification EEPROM and optional `230 V AC → 5 V` / isolated `24 V DC → 5 V` power variants):
  - `adc-1f-shunt/` — 1-phase shunt (`ADE9112`)
  - `adc-3f-shunt/` — 3-phase shunt (`3× ADE9112` daisy-chain + optional 4th `ADE9112` for Neutral–Earth)
  - `adc-1f-ct/` — 1-phase CT / Rogowski (`ADEMA124` + `ISOW7740` + `ISO6731`)
  - `adc-3f-ct/` — 3-phase CT / Rogowski (`ADEMA127` + `ISOW7740` + `ISO6731`)
- `lib/` — shared KiCad symbols, footprints, 3D models, and reusable PCB Design Blocks / shared hierarchical sheets (`common-sheets/` if used).
- `enclosure/` — DIN-rail enclosure (STEP/FreeCAD).

Licence: **CERN-OHL-S-2.0** (see `LICENSE` in this folder).

See `../docs/architecture/` for the system block diagrams, ADRs, and [current sensor selection](../docs/architecture/current-sensors.md).
