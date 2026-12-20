# Bill of Materials — `adc-1f-shunt` (1-Phase Shunt Measurement Board)

Readable summary generated from [`adc-1f-shunt.csv`](adc-1f-shunt/adc-1f-shunt.csv) (raw CSV for procurement/import).  
See also: [Schematic PDF](adc-1f-shunt/adc-1f-shunt.pdf).

---

## Active Components & ICs

| Ref | Qty | Value / Part | Role | Package | MPN | Links |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `U3` | 1 | `ADE9112ARNZ` | Isolated 24-bit sigma-delta ADC | SOIC-28W | `ADE9112ARNZ` | [Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ade9103-ade9112-ade9113.pdf) · [Buy](https://pl.farnell.com/analog-devices/ade9112arnz/adc-24bit-32ksps-40-to-125deg/dp/4378766?CMP=grhb-synd-frn-octo-buynow-invf) |
| `Y1` | 1 | `16.384 MHz` | CMOS clock oscillator (`ADE9112`) | 2016 | `KC2016Z16.3840C1KX00` | [Datasheet](https://www.mouser.pl/datasheet/3/5926/1/clock_z_x_e.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/KYOCERA-AVX/KC2016Z16.3840C1KX00?qs=sGAEpiMZZMtldj7qu1ydrbV2KlGvrVWINNYRkp8XW5dZSS5jXDCfeg%3D%3D) |
| `IC2` | 1 | `M24C16` | 16 kbit (2 kB) I2C ID/calibration EEPROM | SOIC-8 | `M24C16-FMN6TP` | [Datasheet](https://www.st.com/resource/en/datasheet/m24c16-w.pdf) · [Buy](https://www.mouser.co.uk/ProductDetail/STMicroelectronics/M24C16-FMN6TP?qs=xYt8xtm2zhnU3jKqBsGeCQ%3D%3D) |
| `U4` | 1 | `MIC5317-3.3` | Local safe-side 3.3 V / 150 mA LDO | SOT-23-5 | `MIC5317-3.3YM5-TR` | [Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/MIC5317-High-Performance-Single-150mA-LDO-DS20006195B.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Microchip-Technology/MIC5317-3.3YM5-TR?qs=U6T8BxXiZAUR0BSg3XdMLw%3D%3D) |
| `U2` | 1 | `IRM-05-5` | Optional 230 V AC → 5 V / 1 A module | THT module | `IRM-05-5` | [Datasheet](https://s3.amazonaws.com/snapeda/datasheet/IRM-05-5_MEAN_WELL.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/MEAN-WELL/IRM-05-5?qs=WkdRfq4wf1OdYoHS8Am9VA%3D%3D) |
| `U1` | 1 | `LT8306` | Optional 24 V → 5 V flyback controller | TSOT-23-6 | `LT8306RS6-TRMPBF` | [Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/lt8306.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Analog-Devices/LT8306RS6WTRMPBF?qs=amGC7iS6iy%252BUpPVa5nSNvQ%3D%3D) |
| `IC1` | 1 | `SI3474DV` | 100 V / 3.8 A flyback N-MOSFET | TSOP-6 | `SI3474DV-T1-GE3` | [Datasheet](https://www.vishay.com/docs/62875/si3474dv.pdf) · [Buy](https://www.mouser.co.uk/ProductDetail/Vishay-Siliconix/SI3474DV-T1-GE3?qs=IcBct1gTIwxCtuXyVRELiQ%3D%3D) |

## Magnetics, Protection & Diodes

| Ref | Qty | Value / Part | Role | Package | MPN | Links |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `T1` | 1 | `40 µH` (`3:1:1`) | Isolated flyback transformer (1500 VAC) | EP10 SMD | `750313974` | [Datasheet](https://www.we-online.com/catalog/datasheet/750313974.pdf?ki) · [Buy](https://www.mouser.pl/pl/ProductDetail/Wurth-Elektronik/750313974?qs=x30FU183Eu532zXeh%2Fnknw%3D%3D) |
| `L1` | 1 | `10 µH` | 24 V Pi EMI filter inductor (`2.8 A` $I_{\text{sat}}$) | 4020 SMD | `SDCL1V4020-100M-R` | [Datasheet](https://www.eaton.com/content/dam/eaton/products/electronic-components/resources/data-sheet/eaton-sdcl1v40-semi-shielded-smt-power-inductor-data-sheet-elx1032-en.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Eaton-Electronics/SDCL1V4020-100M-R?qs=sGAEpiMZZMv126LJFLh8y3oK%2F4QoE5%2FeGAhYbnTkdDQ%3D) |
| `FL1` | 1 | `500 Ω @ 100 MHz` | 24 V common-mode choke (`2 A`) | 3225 SMD | `SRF3225TP-501Y` | [Buy](https://www.mouser.co.uk/ProductDetail/Bourns/SRF3225TP-501Y?qs=mELouGlnn3fYkewi9FuBbw%3D%3D) |
| `F1` | 1 | `1.5 A` (`63 VDC`) | 24 V DC input fuse (fast) | 0603 | `JB06F1501R` | [Datasheet](https://www.mouser.pl/datasheet/3/508/1/JB06F_1.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/YAGEO/JB06F1501R?qs=sGAEpiMZZMsIz3CjQ1xegZx2pdJYlyprJg2zoIh8XbvlZMT263X4DQ%3D%3D) |
| `F2` | 1 | `T1A` (`250 VAC`) | 230 V AC `IRM-05-5` input fuse (slow-blow) | Radial THT | `0HAAL1000-01` | [Buy](https://www.mouser.pl/pl/ProductDetail/Bel-Fuse/0HAAL1000-01?qs=iLKYxzqNS76320XvcwQGLA%3D%3D) |
| `D1` | 1 | `SMAJ33A` | 24 V input unidirectional TVS | SMA | `SMAJ33A/TR13` | [Datasheet](https://www.littelfuse.com/media?resourcetype=datasheets&itemid=75e32973-b177-4ee3-a0ff-cedaf1abdb93&filename=smaj-datasheet) · [Buy](https://www.mouser.pl/pl/ProductDetail/YAGEO/SMAJ33A-TR13?qs=PzGy0jfpSMvlJVb%252B4noSwA%3D%3D) |
| `D2` | 1 | `SMBJ24A` | Flyback primary clamp TVS | SMB | `SMBJ24A/TR13` | [Datasheet](https://www.mouser.pl/datasheet/3/508/1/SMBJ_1.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/YAGEO/SMBJ24A-TR13?qs=PzGy0jfpSMsgBjv43Eqg4A%3D%3D) |
| `D3` | 1 | `ES1DJ` | Flyback primary clamp blocking diode | SMA | `ES1DJ` | [Datasheet](https://assets.nexperia.com/documents/data-sheet/ES1D.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Nexperia/ES1DJ?qs=jcD%2FCkGBYeMpY0jc0SvbSg%3D%3D) |
| `D4` | 1 | `PMEG4030ER` | Flyback secondary Schottky (`40 V / 3 A`) | SOD-128 | `PMEG4030ER,115` | [Datasheet](https://assets.nexperia.com/documents/data-sheet/PMEG4030ER.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Nexperia/PMEG4030ER115?qs=GcY6OjH1zdm%2Fc340ECNPOw%3D%3D) |
| `D5, D6` | 2 | `SS24FL` | 5 V ORing Schottky diodes (`40 V / 2 A`) | SOD-123FL | `SS24FL` | [Datasheet](https://www.mouser.pl/datasheet/3/101/1/SS26FL_D.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/onsemi/SS24FL?qs=tqW9UTzndZyvT5hdH%252BfSxg%3D%3D) |
| `D7` | 1 | Green LED | Flyback active indicator + minimum preload | 0603 | `APT1608SGD3` | [Datasheet](https://www.kingbrightusa.com/images/catalog/SPEC/APT1608SGD3.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Kingbright/APT1608SGD3?qs=sGAEpiMZZMvVL5Kk7ZYykbtgoZm7obL5DdhzhWb%2F3Yg%3D) |
| `D8` | 1 | `SMF5.0A` | Shared 5 V bus unidirectional TVS | SOD-123FL | `SMF5.0A` | [Datasheet](https://diotec.com/request/datasheet/smf50a.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Diotec-Semiconductor/SMF5.0A?qs=OlC7AqGiEDn%252BpVra0bqFbQ%3D%3D) |

## Resistors

| Ref | Qty | Value | Role | Package | MPN | Links |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `R8` | 1 | `0.5 mΩ` | Main current shunt (`10 W`, 1%, `20 ppm/K`) | 3920 | `SVSQ3920100R0005FTDG` | [Datasheet](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1773467&DocType=Data%20Sheet&DocLang=English&DocFormat=pdf&PartCntxt=2176799-8) · [Buy](https://www.mouser.pl/pl/ProductDetail/TE-Connectivity-CGS/SVSQ3920100R0005FTDG?qs=PBDs2xEllI9nggwbFnZpWA%3D%3D) |
| `R9–R12` | 4 | `249 kΩ` | Mains voltage divider upper leg (0.1%, `25 ppm/K`) | 0805 | `RG2012P-2493-B-T5` | [Datasheet](https://www.mouser.pl/datasheet/3/826/1/n_catalog_partition01_en.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Susumu/RG2012P-2493-B-T5?qs=juJhw1yPxAGW9LFQ4tCWTw%3D%3D) |
| `R13, R16` | 2 | `1 kΩ` | Voltage divider bottom leg + `V1M` match (0.1%) | 0805 | `RG2012P-102-B-T5` | [Datasheet](https://www.mouser.pl/datasheet/3/826/1/n_catalog_partition01_en.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Susumu/RG2012P-102-B-T5?qs=juJhw1yPxAEQNCaGnCWiqg%3D%3D) |
| `R14, R15, R17` | 3 | `220 Ω` | `ADE9112` current filter (`R14/15`) + LED preload (`R17`) | 0603 | `RG1608P-221-B-T5` | [Datasheet](https://www.mouser.pl/datasheet/3/826/1/n_catalog_partition01_en.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Susumu/RG1608P-221-B-T5?qs=01v%252BktAZElZaKEijhScs1w%3D%3D) |
| `R5` | 1 | `56 mΩ` | Flyback primary current sense (`I_lim ≈ 1.7 A`) | 0805 | `RL1220T-R056-G` | [Datasheet](https://www.mouser.pl/datasheet/3/826/1/n_catalog_partition08_en.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Susumu/RL1220T-R056-G?qs=sGAEpiMZZMtlubZbdhIBIHPiT0YkkodQ%252BZ5ruPZ6MUg%3D) |
| `R4` | 1 | `100 Ω` | Flyback primary RC snubber resistor | 1206 | `RT1206FRE13100RL` | [Datasheet](https://www.mouser.pl/datasheet/3/203/1/PYU_RT_1_TO_0_01_ROHS_L.pdf) · [Buy](http://mouser.pl/pl/ProductDetail/YAGEO/RT1206FRE13100RL?qs=sGAEpiMZZMtlubZbdhIBIMaxnMKvEBNd1975MvjJzRo%3D) |
| `R3` | 1 | `158 kΩ` | `LT8306` feedback resistor (`RFB`) | 0603 | `RC0603FR-07158KL` | [Datasheet](https://www.mouser.com/catalog/specsheets/YAGEO_PYu_RC_Group_51_RoHS_L_12.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/YAGEO/RC0603FR-07158KL?qs=VU8sRB4EgwDXmrP6ln8dnQ%3D%3D) |
| `R1` | 1 | `150 kΩ` | `LT8306` `EN/UVLO` divider upper leg | 0603 | `CRCW0603150KFKEBC` | [Datasheet](https://www.vishay.com/docs/28773/crcwce3.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Vishay/CRCW0603150KFKEBC?qs=sGAEpiMZZMtlubZbdhIBIEVnJA25NYWZKsp%2FnN0jRo0%3D) |
| `R2, R7` | 2 | `11 kΩ` | `LT8306` `UVLO` lower leg + EEPROM `~WC` pull-down | 0603 | `RT0603DRE0711KL` | [Datasheet](https://www.mouser.pl/datasheet/3/203/1/PYU_RT_1_TO_0_01_ROHS_L.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/YAGEO/RT0603DRE0711KL?qs=sGAEpiMZZMtlubZbdhIBIK36V95%2FrXmtLmmQOBK50do%3D) |
| `R6` *(DNP)* | 1 | `11 kΩ` | Optional EEPROM `~WC` write-protect pull-up | 0603 | `RT0603DRE0711KL` | [Buy](https://www.mouser.pl/pl/ProductDetail/YAGEO/RT0603DRE0711KL?qs=sGAEpiMZZMtlubZbdhIBIK36V95%2FrXmtLmmQOBK50do%3D) |

## Capacitors

| Ref | Qty | Value | Role | Package | MPN | Links |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `C1` | 1 | `4.7 µF` (`50 V` X7R) | 24 V Pi EMI filter input cap | 1206 | `UMK316AB7475KL-T` | [Datasheet](https://www.tme.eu/Document/d73b07306d6a5eca97d7f7c4ba4498b1/MLCC-Capacitor-Catalog.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/TAIYO-YUDEN/UMK316AB7475KL-T?qs=PzICbMaShUdhkFpVfJnFcA%3D%3D) |
| `C2` | 1 | `22 µF` (`50 V` elec.) | 24 V input bulk / EMI damping | Radial D5 | `860020672011` | [Datasheet](https://www.we-online.com/components/products/datasheet/860020672011.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Wurth-Elektronik/860020672011?qs=sGAEpiMZZMsh%252B1woXyUXj4jKQI6sNRw62404IIOvquU%3D) |
| `C3, C5` | 2 | `10 µF` (`50 V`) | Flyback primary input decoupling | 1210 | `1210B106K500CT` | [Datasheet](https://www.mouser.pl/datasheet/3/317/1/WTC_MLCC_General_Purpose.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Walsin/1210B106K500CT?qs=ZrPdAQfJ6DOtQAGg7UCuGA%3D%3D) |
| `C6` | 1 | `330 pF` (`200 V` C0G) | Flyback primary RC snubber cap | 0805 | `885342007002` | [Datasheet](https://www.we-online.com/components/products/datasheet/885342007002.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Wurth-Elektronik/885342007002?qs=MLItCLRbWszyOBvIrUsNfg%3D%3D) |
| `C7–C9` | 3 | `22 µF` (`16 V`) | Flyback 5 V output bulk capacitors | 1206 | `MSASE31LAB5226KTNA01` | [Datasheet](https://www.mouser.pl/datasheet/3/940/1/c_mlcc_S_e.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/TAIYO-YUDEN/MSASE31LAB5226KTNA01?qs=PBDs2xEllI%2FETqY1W8qFWw%3D%3D) |
| `C12, C17` | 2 | `22 nF` (`50 V` C0G) | Voltage channel anti-aliasing filter (`7.24 kHz`) | 0805 | `C2012C0G1H223J125AA` | [Datasheet](https://product.tdk.com/system/files/dam/doc/product/capacitor/ceramic/mlcc/catalog/mlcc_commercial_general_en.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/TDK/C2012C0G1H223J125AA?qs=dfay7wIA1uELGAjHIQfFSA%3D%3D) |
| `C13, C14` | 2 | `100 nF` (`50 V` C0G) | Current channel anti-aliasing filter (`7.23 kHz`) | 1206 | `GRM3195C1H104JA05J` | [Datasheet](https://www.mouser.pl/datasheet/3/76/2/GRM3195C1H104JA05_01A.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Murata-Electronics/GRM3195C1H104JA05J?qs=d0WKAl%252BL4KaAAGMwlt9ztA%3D%3D) |
| `C15, C18, C19, C25, C26` | 5 | `4.7 µF` (`50 V` X7R) | `ADE9112` power & reference decoupling | 0805 | `GRM21BZ71H475ME15L` | [Datasheet](https://www.mouser.pl/datasheet/3/76/2/GRM21BZ71H475ME15_01A.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Murata-Electronics/GRM21BZ71H475ME15L?qs=Ey7%2FXF42M3fAFLHerjg1cA%3D%3D) |
| `C28–C30` | 3 | `1 µF` (`50 V` X7R) | `LT8306` `VIN` (`C28`) + `MIC5317` in/out (`C29/30`) | 0603 | `CL10B105KB8NQNC` | [Datasheet](https://www.tme.eu/Document/7da762c1dbaf553c64ad9c40d3603826/mlcc_samsung.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Samsung-Electro-Mechanics/CL10B105KB8NQNC?qs=Jm2GQyTW%2FbjBq1uiSyA2AQ%3D%3D) |
| `C4, C10, C11, C16, C20–C24, C27` | 10 | `100 nF` (`50 V` X7R) | Local high-frequency decoupling | 0603 | `885012206095` | [Datasheet](https://www.we-online.com/components/products/datasheet/885012206095.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Wurth-Elektronik/885012206095?qs=0KOYDY2FL2%2FIErXVpcsrTQ%3D%3D) |

## Connectors & Off-Board Cable Parts

| Ref | Qty | Value / Part | Role | Package | MPN | Links |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| `J2, J3` | 2 | `41 A` Terminal Block | Mains IN / OUT (`L`, `N`, `6.35 mm` pitch) | THT 2-pin | `1017514` | [Datasheet](https://www.mouser.pl/datasheet/3/507/9/phoenix_contact_1017514_en.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Phoenix-Contact/1017514?qs=F5EMLAvA7IBNXXt%252B4%252BYDIg%3D%3D) |
| `J1` | 1 | `24V_IN` Terminal | 24 V DC screw terminal (`5.00 mm` pitch) | THT 2-pin | `MKDS 1,5/2` *(generic)* | — |
| `J4` | 1 | `26-pin IDC` (`2×13`) | Keyed inter-board box header (`2.54 mm`) | THT 2×13 | `61202621621` | [Datasheet](https://www.we-online.com/en/components/products/datasheet/61202621621?ki) · [Buy](https://www.mouser.pl/pl/ProductDetail/Wurth-Elektronik/61202621621?qs=ZtY9WdtwX57AwIRbd5IHkA%3D%3D) |
| `J5` *(off-board)* | 1 | `26-pin IDC Socket` | Mating ribbon-cable socket (excluded from PCB) | Cable IDC | `FCS-26-SG` | [Datasheet](https://www.mouser.pl/datasheet/3/6015/1/fcs_xx_sg_data_sheet.pdf) · [Buy](https://www.mouser.pl/pl/ProductDetail/Adam-Tech/FCS-26-SG?qs=xBpwZ0JX2zI54H6VOcDbGw%3D%3D) |
