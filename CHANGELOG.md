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

### Changed

- Updated `README.md`, `hardware/README.md`, `CONTRIBUTING.md`, `docs/requirements/requirements.md`, `docs/roadmap.md`, `docs/user-guide/building.md`, `docs/architecture/adr/0001-adc-architecture.md`, and `docs/architecture/adr/0002-isolation-architecture.md` to reflect the ESP32-S3/S31 architecture, KiCad 10 workflow (Design Variants & PCB Design Blocks), and power/sensor research.

## [0.1.0] - TBD

- Placeholder for the first V2.0 milestone.
