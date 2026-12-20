# LTspice Simulation — `LT8306` 24 V → 5 V / 1 A Isolated Flyback

Transient, snubber, load-step, and input EMI filter simulation for the Measurement Board isolated `24 V DC → 5 V DC` power supply (`hardware/shared-sheets/24_to_5v_flyback.kicad_sch`).

## Files

- `lt8306_24v_to_5v_flyback.asc` — LTspice schematic (`LT8306`, `750313974` `40 µH` `3:1` transformer with `K = 0.987`, `SI3474DV`, `100 Ω + 330 pF` RC snubber, input Pi filter).
- `Si3474DV_PS.LIB` — Vishay SPICE subcircuit model for `SI3474DV` (included via `.inc Si3474DV_PS.LIB`).
- `lt8306_24v_to_5v_flyback.plt` — Saved plot settings.

## Running

Open `lt8306_24v_to_5v_flyback.asc` in **LTspice 26.0.2+** *(earlier LTspice 24.0.x builds had a soft-start bug in the `LT8306` model)* and click **Run**. Generated `.raw` / `.fft` / `.log` files are ignored by `.gitignore`.
