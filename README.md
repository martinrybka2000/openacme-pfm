# OpenACME‑PFM

**Open** **AC** **M**ains **E**nergy — **PFM** (Power Factor Meter).

An open-source **power quality meter** for AC installations. It measures voltage, current, power (active / reactive / apparent), frequency, power factors and THD, and exposes the results over Ethernet and Modbus, with PQDIF export for professional analysis tools.

> ⚠️ **DANGER — MAINS VOLTAGE.**
> This project connects directly to 230 V AC mains. Building, flashing, testing or using it can **injure or kill you** and can **start a fire**. Read [`docs/user-guide/safety.md`](docs/user-guide/safety.md) before touching any hardware. You build and use everything here **entirely at your own risk**.

---

## Status

🚧 **V2.0 — under development.**

- First Measurement Board schematic & BOM (`adc-1f-shunt`) + shared power/EEPROM/IDC sheets are complete in KiCad 10 ([hardware/](hardware/README.md)).
- PCB layout, Control Board (`Main PCB`), and ESP-IDF firmware are next (see [Roadmap](docs/roadmap.md)).
- The V1.0 single-board prototype (the basis of my master's thesis) is preserved **as-is** in [`v1.0/`](v1.0/) for reference only — no cleanup, no support.

## What it measures

- RMS voltage and current (total and fundamental)
- Active `P`, reactive `Q`, non-active `N` and apparent `S` power
- Fundamental components `P1`, `Q1`, `S1`
- Power factors: `PF` (true), `DPF` (displacement), `DF` (distortion)
- `THD` of voltage and current
- Frequency and phase angle (SOGI-PLL grid synchronisation)
- 10-cycle aggregation window (IEC 61000-4-7), loosely aligned with IEC 61000-4-30 Class S (best-effort, not a certification target)

## Planned architecture (V2.0)

- **Two boards:** a reusable _control board_ (`Main PCB`: `ESP32-S3` / `ESP32-S31`, USB-C, SDMMC SD card, LEDs, plus optional Ethernet PHY, RS485, OLED, buttons) + swappable _measurement board_ (`ADC PCB`: 1-phase or 3-phase; shunt via `ADE9112`, or CT/Rogowski via `ADEMA124/127` + `ISOW7740`/`ISO6731`, plus I2C identification EEPROM).
- **Isolated sigma-delta** acquisition over SPI (`32 kSps` on `ADE9112`, up to `64 kSps` on `ADEMA124/127`).
- **Comms:** WiFi (`ESP32-S3/S31`), Ethernet RMII (`ESP32-S31`), Modbus TCP, optional Modbus RTU/RS485, PQDIF (IEEE 1159.3).
- **Power:** 5 V Schottky-ORed bus from USB-C (`TCPP01-M12`), optional isolated `24 V DC → 5 V` flyback (`LT8306`), and optional `230 V AC → 5 V` module (`IRM-05-5`), with local 3.3 V LDOs per board.
- **Mechanical:** DIN-rail enclosure; boards linked via a keyed 26-pin IDC cable.
- **Measurements:** FFT and other power-quality parameters (voltage dips/swells, flicker).

## Repository layout

```
docs/          Requirements, architecture (ADRs), sensor notes, protocol specs, user guide
hardware/      KiCad 10 projects (control-board, measurement-board, shared-sheets, lib) + enclosure
firmware/      Embedded C/C++ (ESP-IDF for ESP32-S3 / ESP32-S31)
software/      Desktop configuration app (Modbus)
tools/         Calibration and data-processing scripts
v1.0/          Legacy V1.0 prototype + master's thesis (reference dump)
```

## Getting started

See [`docs/user-guide/building.md`](docs/user-guide/building.md) for build/flash instructions and [`docs/requirements/requirements.md`](docs/requirements/requirements.md) for the current feature set.

## Documentation

- [Requirements](docs/requirements/requirements.md)
- [Roadmap](docs/roadmap.md)
- [System overview](docs/architecture/system-overview.md)
- [Current sensors](docs/architecture/current-sensors.md)
- [Architecture Decision Records](docs/architecture/adr/)
- [Protocol / Modbus map](docs/protocol/modbus-map.md)

## License

This project uses **strong copyleft** licences — if you use it, you must keep your derivatives open:

| Component                            | Licence                            | File               |
| ------------------------------------ | ---------------------------------- | ------------------ |
| Firmware & software                  | [GPL-3.0](LICENSE)                 | `LICENSE`          |
| Hardware (KiCad, Gerbers, enclosure) | [CERN-OHL-S-2.0](hardware/LICENSE) | `hardware/LICENSE` |
| Documentation                        | [CC-BY-SA-4.0](docs/LICENSE)       | `docs/LICENSE`     |

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
