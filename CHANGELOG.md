# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [SemVer](https://semver.org/).

## [Unreleased]

### Added

- Repository skeleton: README, licences, docs, CI stubs, directory layout.
- Legacy V1.0 prototype + master's thesis preserved in `v1.0/` (reference dump).
- ADR-0003: Control MCU selection (`ESP32-S3` / `ESP32-S31` with SDMMC SD card, dropping STM32 and external QSPI Flash).
- ADR-0004: Multi-source 5 V Schottky-ORed power architecture (USB-C `TCPP01-M12`, `IRM-05-5` / `AMEM5-5S277HAVZ`, isolated `LT8306` flyback, local 3.3 V LDOs).
- Architecture block diagrams (`docs/architecture/system-overview.md`) covering `Main PCB` and all 4 `ADC PCB` variants (`1-phase shunt`, `3-phase shunt`, `1-phase CT/Rogowski`, `3-phase CT/Rogowski`).
- Current sensing comparison and candidate component list (`docs/architecture/current-sensors.md`).
- KiCad 10 schematic, plotted PDF (`adc-1f-shunt.pdf`), and readable BOM (`BOM.md` + `adc-1f-shunt.csv`) for the 1-phase shunt Measurement Board (`hardware/measurement-board/adc-1f-shunt/`).
- LTspice simulation of the `LT8306` 24 V → 5 V isolated flyback (`hardware/simulations/flyback-24v-to-5v/`).
- Reusable shared hierarchical schematic sheets in `hardware/shared-sheets/` (`24_to_5v_flyback`, `230_to_5v_module`, `eeprom`, `idc_connector`) and portable `${KIPRJMOD}` library tables.
- Finalized 26-pin IDC inter-board pinout (`61202621621`) documented in `docs/architecture/system-overview.md`.

### Changed

- Updated `.gitignore` to exclude KiCad 10 temporary files (`.history/`, `*.lck`, `*.bak`), non-KiCad vendor CAD exports, and unused Würth `WR-BHD` 3D STEP models.
- Updated `ADR-0004`, `hardware/README.md`, `docs/architecture/system-overview.md`, and `docs/roadmap.md` with finalized `adc-1f-shunt` power, filtering, EEPROM, and inter-board connector selections.

## [0.1.0] - TBD

- Placeholder for the first V2.0 milestone.
