# Hardware

Two-board modular design in **KiCad 10**, connected via a shared **26-pin IDC** interface.

## Directory layout

- `control-board/` — universal `Main PCB` (`ESP32-S3` WiFi or `ESP32-S31` WiFi + RMII Ethernet, USB-C, SDMMC SD card, optional RS485 / OLED / buttons) *(planned)*
- `measurement-board/` — swappable `ADC PCB` front-ends (shared 26-pin IDC header, safe-side I2C EEPROM, optional `230 V AC → 5 V` and isolated `24 V DC → 5 V` supplies):
  - **`adc-1f-shunt/`** — 1-phase shunt (`ADE9112`) — **schematic & BOM ready**: [Schematic PDF](measurement-board/adc-1f-shunt/adc-1f-shunt/adc-1f-shunt.pdf) · [BOM](measurement-board/adc-1f-shunt/BOM.md) ([CSV](measurement-board/adc-1f-shunt/adc-1f-shunt/adc-1f-shunt.csv))
  - `adc-3f-shunt/` — 3-phase shunt (`3× ADE9112` daisy-chain + optional 4th `ADE9112` for `N–PE`) *(planned)*
  - `adc-1f-ct/` — 1-phase CT / Rogowski (`ADEMA124` + `ISOW7740` + `ISO6731`) *(planned)*
  - `adc-3f-ct/` — 3-phase CT / Rogowski (`ADEMA127` + `ISOW7740` + `ISO6731`) *(planned)*
- `shared-sheets/` — reusable KiCad hierarchical sheets linked across measurement boards (`24_to_5v_flyback`, `230_to_5v_module`, `eeprom`, `idc_connector`).
- `simulations/` — circuit simulations, including the [LTspice `24 V → 5 V` flyback simulation](simulations/flyback-24v-to-5v/README.md).
- `lib/` — shared KiCad symbols, footprints, and 3D models (portable `${KIPRJMOD}` paths).
- `enclosure/` — DIN-rail enclosure (STEP / FreeCAD).

Licence: **CERN-OHL-S-2.0** (see [LICENSE](LICENSE)).

See [`docs/architecture/`](../docs/architecture/) for block diagrams, the 26-pin IDC pinout, ADRs, and [current sensor selection](../docs/architecture/current-sensors.md).
