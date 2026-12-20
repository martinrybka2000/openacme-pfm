# Roadmap

Checkboxes reflect the current plan; see also the GitHub issues and `docs/architecture/adr/`.

## Measurement (primary)

- [x] Research ADCs for 1-/3-phase, series and clamp (see [ADR-0001](architecture/adr/0001-adc-architecture.md))
  - [x] Research isolation for SPI and ADCs power supply (see [ADR-0002](architecture/adr/0002-isolation-architecture.md))
- [x] Research Rogowski coils, CTs, and $0.5\text{ m}\Omega$ shunts (see [Current sensors](architecture/current-sensors.md))
- [x] Sketch hardware block diagrams for Main PCB and all 4 ADC PCB variants (see [System overview](architecture/system-overview.md))
- [x] AC measurement signal filtering (`7.23 kHz` C0G RC anti-aliasing filters for `ADE9112` shunt & voltage divider)
- [x] Complete `adc-1f-shunt` KiCad 10 schematic, shared sheets, BOM, and PDF export
- [ ] Route `adc-1f-shunt` PCB layout

## Power

- [x] Research 24 V → 5 V (`LT8306` isolated flyback) and 230 V AC → 5 V (`IRM-05-5`) supplies (see [ADR-0004](architecture/adr/0004-power-architecture.md))
- [x] Research USB-C 5 V supply (`TCPP01-M12`) and Schottky diode ORing
- [x] Design & simulate `LT8306` isolated flyback (snubber, EMI filter, preload) and `IRM-05-5` AC input fusing
- [x] Select Measurement Board 3.3 V LDO and I2C EEPROM
- [ ] Determine exact Control Board (`Main PCB`) current budget and select 3.3 V regulator

## MCU

- [x] Drop STM32 / DFSDM and external QSPI Flash in favour of **ESP32-S3 / ESP32-S31** + SD card (see [ADR-0003](architecture/adr/0003-mcu-selection.md))
- [x] Verify required interfaces (`I2C`, `UART`, `SPI`, `RMII` on S31, `USB-OTG`, `SDMMC`)

## Peripherals

- [x] Evaluate USB-C OTG and SD card (SDMMC + FAT) feasibility
- [x] Decide on RS485 Modbus RTU (optional population on Main PCB)
- [x] Finalize 26-pin IDC inter-board connector (`61202621621`) pinout with interleaved `GNDD` and `ADC_DETECT`
- [ ] Select RS485 transceiver and finalize Main PCB KiCad schematic (SDMMC / OLED / Ethernet / USB-C)

## Software

- [ ] Firmware block diagram and task architecture (ESP-IDF + `esp-dsp`)
- [ ] Informational Class S alignment (IEC 61000-4-30) — not a certification target
- [ ] Modbus register map + PQDIF format
- [ ] EEPROM auto-identification of attached Measurement Board variants
