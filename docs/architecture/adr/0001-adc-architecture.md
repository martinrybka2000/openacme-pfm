# ADR-0001: ADC architecture — TI AMC/DFSDM vs ADI ADE9112 / ADEMA12x (SPI)

- Status: **accepted**
- Date: 2026-12-03

## Context

V1.0 used TI **AMC3336** (voltage) and **AMC3306M25** (current) isolated sigma-delta modulators connected to the STM32H750 **DFSDM** peripheral at `78.125 kSps`. For V2.0 we need a swappable Measurement Board (`ADC PCB`) covering 1-phase and 3-phase installations (both shunt and CT/Rogowski front-ends) without locking the Control Board MCU to a hardware DFSDM peripheral.

## Options

### 1-Phase Front-Ends

| Topology | Candidate | Sample Rate | Key Pros | Key Cons | Status |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **Shunt** | TI `AMC3336` + `AMC3306M25` | `~78 kSps` | Highest sample rate | Requires host DFSDM; two separate ICs per phase | Rejected |
| **Shunt** | **ADI `ADE9112`** | `~32 kSps` | Integrated galvanic isolation (signal + power); single chip per phase; SPI | Lower sample rate than V1.0; limited distributor stock | **Selected** |
| **CT / Rogowski** | **ADI `ADEMA124`** | `~64 kSps` | Single chip; built-in digital Rogowski integrator & HPF; SPI | External isolation required; 2 channels unused in 1-phase | **Selected** |

### 3-Phase Front-Ends

| Topology | Candidate | Sample Rate | Key Pros | Key Cons | Status |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **Shunt** | **3× `ADE9112`** *(+ optional 4th for `N–PE`)* | `~32 kSps` | Integrated isolation; SPI daisy-chain; internal synchronization | Lower sample rate; limited distributor stock | **Selected** |
| **CT / Rogowski** | `ADEMA124` + `ADE9113` | `~32 kSps` | SPI daisy-chain; built-in Rogowski integrator | Two mixed ICs; 3rd current channel repurposed for voltage | Rejected |
| **CT / Rogowski** | **ADI `ADEMA127`** | `~64 kSps` | Single 7-channel chip; SPI; built-in Rogowski integrator; same footprint family as `ADEMA124` | External isolation required | **Selected** |

## Decision

Adopt **ADI SPI-based metrology ADCs** across all V2.0 Measurement Boards:

- **Shunt boards:** `ADE9112` (1× for 1-phase, 3× daisy-chained + optional 4th `N–PE` for 3-phase).
- **CT / Rogowski boards:** `ADEMA124` (1-phase) and `ADEMA127` (3-phase), paired with external digital/power isolation.

## Consequences

- Decimation and Rogowski integration move into the ADC, removing the **DFSDM** requirement from the host MCU and enabling the move to **ESP32-S3 / ESP32-S31** (see [ADR-0003](0003-mcu-selection.md)).
- Measurement boards remain passive front-ends (ADC + isolation + power + ID EEPROM) behind a unified 26-pin IDC interface.
- `ADEMA124/127` boards require external SPI + power isolation (see [ADR-0002](0002-isolation-architecture.md)).
- Sample rate drops from `78.125 kSps` (V1.0) to `32 kSps` (`ADE9112`) / `64 kSps` (`ADEMA124/127`), which still comfortably covers harmonic analysis through the 50th harmonic (IEC 61000-4-7).
