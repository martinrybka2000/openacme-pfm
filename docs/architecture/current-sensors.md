# Current sensing & candidate sensors (V2.0)

This document summarises the sensor technology trade-offs and candidate parts evaluated for the V2.0 swappable Measurement Boards (`ADC PCB`).

## Technology comparison

| Method | Pros | Cons / design risks | Typical V2.0 pairing |
|---|---|---|---|
| **Shunt resistor** | Ideal linearity; measures DC and high frequencies; immune to magnetic saturation; compact and low-cost up to ~40–50 A | $I^2R$ thermal losses and Seebeck/TCR drift (observed in V1.0); parasitic inductance (ESL) with fast edges; no inherent galvanic isolation | `ADE9112` (integrated isolation) |
| **Current Transformer (CT)** | Inherent galvanic isolation; short signal path with no digital-integrator delay; low cost in pure AC grids | Core saturation (especially with DC component); bulky/heavy; **dangerous high-voltage arc hazard** if secondary is open-circuited (requires burden resistor $R_B$ + TVS) | `ADEMA124` / `ADEMA127` + `ISOW7740` + `ISO6731` |
| **Rogowski coil** | No magnetic core → cannot saturate even on kA fault peaks; natural galvanic isolation; flexible form factor / PCB coil options | Cannot measure DC; requires integration ($di/dt \rightarrow i(t)$); susceptible to crosstalk from adjacent phase conductors | `ADEMA124` / `ADEMA127` (built-in digital integrator & HPF) |

> **Note on Rogowski integration:** Classical analog op-amp integrators suffer from droop, thermal drift, and phase shift. Using `ADEMA124` / `ADEMA127` eliminates external analog integrators by performing digital integration and high-pass filtering inside the ADC.

---

## Shunt resistor sizing & candidates

### Sizing target (40 A RMS)

Targeting $I_{\text{RMS}} = 40\text{ A}$ ($I_{\text{peak}} = \sqrt{2} \cdot 40\text{ A} \approx 56.57\text{ A}$) and a nominal ADC differential peak input $V_{\text{peak}} = 31.5\text{ mV}$:

$$
R_{\text{shunt}} = \frac{V_{\text{peak}}}{I_{\text{peak}}} = \frac{31.5\text{ mV}}{56.57\text{ A}} \approx 0.55\text{ m}\Omega
$$

A standard **$0.5\text{ m}\Omega$** shunt is selected (also usable at $25\text{ A}$ with extra headroom for transient current spikes).

### Candidate shunt resistors ($0.5\text{ m}\Omega$)

| Type | Part number | Package | Power | Tolerance | TCR | Datasheet |
|---|---|---|---|---|---|---|
| 2-pad | `SVSQ251260R0005FTDG` (TE Connectivity) | 2512 | 6 W | 1% | 20 ppm/K | [PDF](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1773467&DocType=Data%20Sheet&DocLang=English&DocFormat=pdf&PartCntxt=2176799-8) |
| 2-pad | `SVSQ3920100R0005FTDG` (TE Connectivity) | 3920 | 10 W | 1% | 20 ppm/K | [PDF](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=srchrtrv&DocNm=1773467&DocType=Data%20Sheet&DocLang=English&DocFormat=pdf&PartCntxt=2176799-8) |
| 4-pad (Kelvin) | `CSS4C-1216T-L500F` (Bourns) | 1216 | 5 W | 1% | 50 ppm/K | [PDF](https://www.mouser.pl/datasheet/3/40/1/css4c_1216.pdf) |
| 4-pad (Kelvin) | `HCSK1216FTL500` (SEI Stackpole) | 1216 | 5 W | 1% | 50 ppm/K | [PDF](https://www.mouser.pl/datasheet/3/1099/1/SEI-HCSK.pdf) |
| 4-pad (Kelvin) | `HCSK4026FTL500` (SEI Stackpole) | 4026 | 5 W | 1% | 50 ppm/K | [PDF](https://www.mouser.pl/datasheet/3/1099/1/SEI-HCSK.pdf) |

---

## Candidate Current Transformers (CT)

| Part number | Manufacturer | Rated current | Ratio | Notes | Datasheet |
|---|---|---|---|---|---|
| `T60404-E4626-X002` | Vacuumschmelze | 100 A | 1:2500 | 97 H | [PDF](https://vacuumschmelze.com/03_Documents/Datasheets%20-%20Drawings/Current%20Transformers/4626-X002.pdf) |
| `T60404-E4624-X502` | Vacuumschmelze | 60 A | 1:2500 | 122 H | — |
| `AZ-0750` | Talema | 40 A | 750:1 | $33\,\Omega$ burden reference | [PDF](https://www.tme.eu/Document/70426a11254837900f0ea7ada5026da5/AZ+Series.PDF) |

---

## Candidate Rogowski Coils

- **`FLRC-100-075-0500-S`** (Pulse / Egston) — 100 mV/kA, 75 mm ([Datasheet](https://www.mouser.pl/datasheet/3/508/1/DATASHEET_TSC00006.pdf)).
- **DIY wire-wound coil** — low-cost custom winding option for experimental builds.
- **PCB-integrated Rogowski coil** — planar multi-layer PCB coil under evaluation for compact/reproducible builds (reference literature: Tsukuda et al., 2016; Wang et al., 2014).
