# ADR-0004: Multi-source power architecture (USB-C, 230 V AC, 24 V DC)

- Status: **accepted** (Measurement Board power blocks implemented; Control Board USB-C/LDO pending)
- Date: 2026-12-03 (updated 2026-12-20)

## Context

V2.0 separates the system into a `Main PCB` (Control Board) and a swappable `ADC PCB` (Measurement Board). The power subsystem must support:

- Safe bench bring-up, flashing, and configuration over **USB-C** (5 V).
- Standalone field operation in a DIN-rail enclosure from either an industrial **24 V DC** supply or directly from the measured **230 V AC** phase.
- Strict galvanic separation between mains-referenced circuits and the safe (SELV) digital rails.

## Decision

Adopt a **5 V diode-ORed bus** shared across the inter-board header, combined with separate local 3.3 V LDO regulators per board and isolated power where crossing the mains barrier:

### 1. Three 5 V power sources (ORed via Schottky diodes)

Each 5 V source feeds the shared 5 V bus through a Schottky ORing diode to prevent back-feeding between supplies, with a unidirectional 5 V TVS on the shared bus:

1. **USB-C 5 V (on Main PCB):** Protected at the input by a `TCPP01-M12` USB Type-C protection IC.
2. **230 V AC → 5 V DC (optional on Measurement Board):** Isolated `IRM-05-5` (5 W / 1 A, built-in EMI filter) tapped off mains Line/Neutral with a slow-blow mains fuse on `AC_L`.
3. **24 V DC → 5 V DC (optional on Measurement Board, isolated):** `LT8306` primary-side-sensing isolated flyback (5 V / 1 A, LTspice-verified) with input fusing/TVS, common-mode + Pi EMI filtering, primary clamp + RC snubber, and an LED minimum preload before the ORing diode.
   - *Isolation rule:* The external 24 V DC rail stays galvanically isolated from both mains and the safe SELV bus.

For exact part numbers, values, and datasheets, see the schematic ([`adc-1f-shunt.pdf`](../../../hardware/measurement-board/adc-1f-shunt/adc-1f-shunt/adc-1f-shunt.pdf)) and [BOM](../../../hardware/measurement-board/adc-1f-shunt/BOM.md).

### 2. Local 3.3 V regulation & isolation boundaries

- **Main PCB:** Dedicated 3.3 V regulator converts the shared 5 V bus for the `ESP32-S3/S31`, Ethernet PHY, RS485 transceiver, SD card, and OLED.
- **Measurement Board (`ADE9112` shunt variants):** Local safe-side 3.3 V LDO powers the `ADE9112` digital side, external clock oscillator, and safe-side I2C identification EEPROM (`ADE9112` generates its own isolated hot-side supply internally).
- **Measurement Board (`ADEMA124/127` CT/Rogowski variants):** Per [ADR-0002](0002-isolation-architecture.md), `ISOW7740` generates the isolated 3.3 V rail on the mains side for `ADEMA124/127`, while the identification EEPROM and `ISO6731` safe side remain on the safe-side 3.3 V LDO (never connected to `ISOW7740`'s isolated output).

## Consequences

- USB-C, 230 V AC, and 24 V DC can be connected simultaneously without back-feeding external supplies.
- Both `230 V AC → 5 V` and `24 V DC → 5 V` blocks live in `hardware/shared-sheets/` as optional population variants, so minimal boards can run solely from USB-C during lab bring-up.
- **Remaining work:** Finalize the Control Board (`Main PCB`) 3.3 V regulator sizing and USB-C `TCPP01-M12` schematic.

## References

- Mean Well IRM-05-5: https://www.meanwellusa.com/webapp/product/search.aspx?prod=IRM-05
- Aimtec AMEM5-5S277HAVZ: https://www.tme.eu/Document/9c42fdddb467e5046661a926e42863dd/amem5-277havz.pdf
- Analog Devices LT8306: https://www.analog.com/media/en/technical-documentation/data-sheets/lt8306.pdf
- STMicroelectronics TCPP01-M12: https://www.st.com/resource/en/datasheet/tcpp01-m12.pdf
- SS24F-DC Schottky Diode: https://www.tme.eu/Document/3a744d50e6dd2d8069565a273205b519/SS22F_SER.pdf
