# Requirements (V2.0)

Status: **draft**. Working requirements for the V2.0 redesign, distilled from the V1.0 master's thesis and ongoing hardware/architecture research.

## Goals

- Rebuild the V1.0 single-phase power quality meter as a modular, open-source platform.
- Fix the V1.0 limitations: 128 kB flash ceiling, shunt thermal drift, MII/RMII pin conflict, no HMI, no local storage.
- Informational, best-effort alignment with **IEC 61000-4-30 Class S** (the less strict of the two classes) — not a formal certification target.

## Non-functional requirements

- Open source under strong copyleft (GPL-3.0 / CERN-OHL-S-2.0 / CC-BY-SA-4.0).
- Public documentation in English.
- Reproducible: everything needed to build is in this repository.

## Functional requirements

### Hardware architecture

- **REQ-HW-01** Two-board modular split connected via a Goldpin header (`5V`, `GND`, `SPI`, `I2C`, control/sync GPIOs):
  - **Control Board (`Main PCB`)** — `ESP32-S3` / `ESP32-S31` MCU (universal `WROOM-1` footprint), USB-C, SD card slot (SDMMC), status LEDs, 3.3 V LDO, plus optional Ethernet PHY (`RMII`, `ESP32-S31`), RS485 PHY, OLED, and buttons.
  - **Measurement Board (`ADC PCB`)** — swappable front-end in four variants:
    - 1-phase shunt (`ADE9112`)
    - 3-phase shunt (`3× ADE9112` daisy-chain + optional 4th `ADE9112` for Neutral–Earth)
    - 1-phase CT / Rogowski (`ADEMA124` + `ISOW7740` + `ISO6731`)
    - 3-phase CT / Rogowski (`ADEMA127` + `ISOW7740` + `ISO6731`)
- **REQ-HW-02** Isolated, high-rate sigma-delta acquisition (`32 kSps` on `ADE9112`; up to `64 kSps` on `ADEMA124/127`).
- **REQ-HW-03** Storage & identification: **SD card slot over SDMMC (FAT)** on the Control Board for measurement logging (replacing external QSPI Flash), plus a **safe-side I2C EEPROM** on each Measurement Board storing board variant ID and calibration constants.
- **REQ-HW-04** Multi-source 5 V power ORed via Schottky diodes (`SS24F-DC`) with separate local 3.3 V LDOs per board:
  - USB-C 5 V with `TCPP01-M12` protection on the Control Board (bench bring-up / config).
  - Optional `230 V AC → 5 V DC` module (`IRM-05-5` or `AMEM5-5S277HAVZ`) on the Measurement Board.
  - Optional isolated `24 V DC → 5 V DC` flyback (`LT8306`) on the Measurement Board (never sharing mains potential).
- **REQ-HW-05** DIN-rail enclosure with normalized mounting.

### Peripherals / HMI

- **REQ-HMI-01** OLED (`SPI / I2C`) + buttons menu (optional population on Control Board, restoring the V1.0 plan).
- **REQ-HMI-02** SD-card slot over SDMMC (FAT filesystem) for local measurement logging and PQDIF recording.

### Measurement

- **REQ-M-01** Measure: Urms, Irms, U1/I1 (fundamental), P, P1, Q1, S, S1, N, PF, DPF, DF, THD_U, THD_I, frequency, peak.
- **REQ-M-02** SOGI-PLL grid synchronisation + FFT; 10-cycle aggregation window (IEC 61000-4-7).
- **REQ-M-03** Additional power-quality parameters: voltage dips/swells, flicker.
- **REQ-M-04** Best-effort Class S behaviour (IEC 61000-4-30) — informational, not certified.

### Communication

- **REQ-C-01** Modbus TCP (configuration + readout, over WiFi or `ESP32-S31` RMII Ethernet).
- **REQ-C-02** Modbus RTU / RS485 (optional RS485 PHY on Control Board).
- **REQ-C-03** PQDIF export (IEEE 1159.3).
- **REQ-C-04** WiFi built in across all Control Boards (`ESP32-S3` WiFi-only or `ESP32-S31` WiFi + Ethernet).

### Firmware

- **REQ-FW-01** Unified **ESP-IDF** firmware supporting both `ESP32-S3` (WiFi) and `ESP32-S31` (WiFi + RMII Ethernet) builds, auto-detecting the attached Measurement Board via I2C EEPROM.

### Host software

- **REQ-SW-01** Desktop configuration app speaking Modbus (stack TBD).

## Open decisions

- Final 3.3 V LDO part selection & power budget verification (see `docs/architecture/adr/0004-power-architecture.md`).
- Analog input anti-aliasing / EMI filtering on measurement channels.
- RS485 transceiver selection and SDMMC wiring details.
- Host app language/stack.
