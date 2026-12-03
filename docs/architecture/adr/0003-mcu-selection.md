# ADR-0003: Control MCU selection — ESP32-S3 / ESP32-S31 instead of STM32

- Status: **accepted**
- Date: 2026-12-03

## Context

V1.0 used an **STM32H750VBT6** primarily for its hardware **DFSDM** peripheral (required to decimate bitstreams from the TI `AMC3336` / `AMC3306M25` isolated sigma-delta modulators) and its built-in Ethernet MAC. However, the V1.0 prototype hit the 128 kB internal Flash ceiling, forcing the removal of the local HMI (OLED + buttons) and USB interface, and earlier V2.0 drafts assumed keeping an STM32 with external QSPI Flash alongside a separate ESP32 WiFi board variant.

Per [ADR-0001](0001-adc-architecture.md), V2.0 moves to SPI-based metrology ADCs (`ADE9112` and `ADEMA124/127`). Because decimation and integration now happen inside the ADC, **DFSDM is no longer required** on the host microcontroller.

## Decision

**Drop STM32 and external QSPI Flash.** Standardize the V2.0 Control Board (`Main PCB`) on Espressif **ESP32-S3 / ESP32-S31** modules built on a single **ESP-IDF** firmware codebase:

- **`ESP32-S31-WROOM-1`** (full-featured variant): introduces an **RMII** interface for an external Ethernet PHY, alongside native **USB-OTG** (USB-C), **SDMMC**, SPI, I2C, and UART.
- **`ESP32-S3-WROOM-1`** (WiFi-only variant): shares the outer 40-pin `WROOM-1` module footprint, allowing a lower-cost WiFi-only assembly without populating the Ethernet PHY / magnetics / RJ45.
- **Universal Main PCB option:** Both modules share compatible outer pin dimensions (`WROOM-1`), while `ESP32-S31` adds inner pads (`42–61`) around the central GND pad (`41`) and reorders several edge GPIOs. With careful PCB footprint and pin-mapping design, one Control Board PCB can support both configurations (populating RMII + Ethernet PHY for `ESP32-S31`, or leaving Ethernet unpopulated for `ESP32-S3`).
- **Storage:** Replace the planned external QSPI Flash with a **microSD / SD card slot over SDMMC** using a FAT filesystem for measurement logging and PQDIF export, complemented by module internal Flash and a per-board I2C EEPROM on each Measurement Board for board identification and calibration data.

## Consequences

- **Unified hardware & firmware:** Eliminates maintaining separate STM32 and ESP32 hardware variants and HAL targets; firmware uses **ESP-IDF** (`esp-dsp`, `espressif/button`, `espressif/knob`, LwIP, FATFS/SDMMC, TinyUSB/USB-OTG).
- **PCB layout care:** The `WROOM-1` landing pattern must account for the extra inner pads (`42–61`) and GPIO pin differences between `ESP32-S3` and `ESP32-S31`.
- **3.3 V I/O only:** ESP32 GPIOs are **not 5 V tolerant**; all inter-board signals (SPI, I2C, RESET, IRQ/DREADY, ZX, STDBY) must operate at 3.3 V logic levels.
- **Optional Control Board population:** On the Control Board, `Ethernet PHY`, `RS485 PHY` (Modbus RTU), `OLED`, and `Buttons` can be treated as optional/depopulatable blocks on a single PCB.

## References

- ESP32-S3-WROOM-1 Datasheet: https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf
- ESP32-S31-WROOM-1 Datasheet: https://documentation.espressif.com/esp32-s31-wroom-1_wroom-1u_datasheet_en.pdf
- ESP-IDF Programming Guide (ESP32-S31): https://docs.espressif.com/projects/esp-idf/en/latest/esp32s31/get-started/index.html
- ESP-DSP Library: https://github.com/espressif/esp-dsp
