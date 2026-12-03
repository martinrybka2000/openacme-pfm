# ADR-0004: Multi-source power architecture (USB-C, 230 V AC, 24 V DC)

- Status: **proposed**
- Date: 2026-12-03

## Context

V2.0 separates the system into a `Main PCB` (Control Board) and a swappable `ADC PCB` (Measurement Board). The power subsystem must support:

- Safe bench bring-up, flashing, and configuration over **USB-C** (5 V).
- Standalone field operation in a DIN-rail enclosure from either an industrial **24 V DC** supply or directly from the measured **230 V AC** phase.
- Strict galvanic separation between mains-referenced circuits and the safe (SELV) digital rails.

## Decision

Adopt a **5 V diode-ORed bus** shared across the inter-board header, combined with separate local 3.3 V LDO regulators per board and isolated power where crossing the mains barrier:

### 1. Three 5 V power sources (ORed via Schottky diodes)

Each 5 V source feeds the shared 5 V rail through an **`SS24F-DC`** Schottky diode (2 A, 40 V, ~$0.5\text{ V}\ V_F$) to prevent reverse current between supplies:

1. **USB-C 5 V (on Main PCB):** Protected at the input by an STMicroelectronics **`TCPP01-M12`** USB Type-C protection/interface IC.
2. **230 V AC → 5 V DC (optional on Measurement Board):** Taps Line and Neutral on the hot side and provides an isolated 5 V output. Candidate PCB modules:
   - **`IRM-05-5`** (Mean Well, 5 W / 1 A, 85–264 V AC, 130 kHz, built-in EMI filter — preferred for lower conducted/radiated noise), or
   - **`AMEM5-5S277HAVZ`** (Aimtec, 5 W / 1 A, 85–305 V AC, 60 kHz, requires external EMI filtering).
3. **24 V DC → 5 V DC (optional on Measurement Board, isolated):** Analog Devices **`LT8306`** isolated flyback controller (4.5–60 V DC input, primary-side sensing without an optocoupler or third transformer winding; requires a minimum preload).
   - *Isolation rule:* The external 24 V DC supply must **never** share a reference with mains potential; using an isolated flyback (`LT8306`) keeps the 24 V input isolated from the Control/SELV rail as well as mains. (A non-isolated `TSR1-2450` buck module was evaluated but is only viable where 24 V DC is already isolated and safely separated from mains.)

### 2. Local 3.3 V regulation & isolation boundaries

- **Main PCB:** Dedicated **`LDO 3V3`** converts the ORed 5 V rail to 3.3 V for the `ESP32-S3/S31`, Ethernet PHY, RS485 transceiver, SD card, and OLED.
- **Measurement Board (`ADE9112` shunt variants):** Dedicated **`LDO 3V3`** converts the ORed 5 V rail to 3.3 V on the safe (SELV) side for the `ADE9112` digital/low-voltage side and the I2C identification EEPROM (`ADE9112` supplies its own isolated hot-side power internally).
- **Measurement Board (`ADEMA124/127` CT/Rogowski variants):** Per [ADR-0002](0002-isolation-architecture.md), **`ISOW7740`** generates the **isolated 3.3 V** rail on the mains side for `ADEMA124/127`.
  - *EEPROM supply constraint:* The I2C identification EEPROM communicates directly with the ESP32 over the unisolated inter-board header and therefore **must remain on the safe (SELV) side**. It **must never** be powered from `ISOW7740`'s isolated 3.3 V output (which would bridge the isolation barrier). If powered from the safe-side 5 V rail on `ADEMA124/127` boards, it must use 3.3 V-compatible I2C thresholds ($V_{IH} \le 2.0\text{ V}$) with pull-ups strictly to 3.3 V on the Main PCB, an I2C level shifter, or a dedicated safe-side 3.3 V LDO.

## Consequences

- USB-C, 230 V AC, and 24 V DC can be connected simultaneously without back-feeding external supplies.
- The `230 V AC → 5 V` and `24 V DC → 5 V` blocks on the Measurement Board are optional population variants, allowing minimal measurement boards powered solely from USB-C during lab testing.
- **Remaining work:** Determine exact worst-case current budgets for both boards to size and select the specific 3.3 V LDO regulators and `LT8306` minimum load resistor.

## References

- Mean Well IRM-05-5: https://www.meanwellusa.com/webapp/product/search.aspx?prod=IRM-05
- Aimtec AMEM5-5S277HAVZ: https://www.tme.eu/Document/9c42fdddb467e5046661a926e42863dd/amem5-277havz.pdf
- Analog Devices LT8306: https://www.analog.com/media/en/technical-documentation/data-sheets/lt8306.pdf
- STMicroelectronics TCPP01-M12: https://www.st.com/resource/en/datasheet/tcpp01-m12.pdf
- SS24F-DC Schottky Diode: https://www.tme.eu/Document/3a744d50e6dd2d8069565a273205b519/SS22F_SER.pdf
