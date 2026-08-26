# Sub-1V Bandgap Voltage Reference

A current-mode (reverse) bandgap voltage reference targeting sub-1V operation,
designed and simulated in Cadence Virtuoso (gpdk090). Project 1.2 — EEE 4878.

## Target Specifications

| Parameter | Value | Unit |
|---|---|---|
| V_REF | 0.8 – 0.9 | V |
| Temperature Coefficient (−20 °C to 100 °C) | 30 – 40 | ppm/°C |
| Process | gpdk090 (90 nm) | — |

## Architecture

Current-mode reverse bandgap (Banba-style). PTAT and CTAT contributions are
generated as currents and summed into an output resistor:

    V_REF = R3 · (I1 + I2) = (R3/R2) · [ V_EB + (R2/R1) · V_T · ln(N) ]

- CTAT current: I2 = V_EB / R2 (decreases with T)
- PTAT current: I1 = V_T·ln(N) / R1 (increases with T)
- R2/R1 sets first-order TC cancellation; R3/R2 sets output magnitude independently.

The magnitude/compensation decoupling is why the output can sit at 0.8–0.9 V,
unlike a voltage-mode (Kuijk/Brokaw) reference that is locked near 1.2 V.

## Design Values

| Param | Value |
|---|---|
| N (emitter ratio) | 8 |
| R1 | 11.2 kΩ |
| R2 (named `r` in the ADE design-variables table) | 49 kΩ |
| R3 | 72 kΩ |
| L (PMOS length) | 1.5 µm |
| W (PMOS width) | 6 µm |

## Results (simulated)

- V_REF ≈ 857 mV (within 0.8–0.9 V target), peak of the parabolic curve near 25–60 °C
- Parabolic V_REF(T) — first-order compensated, uncompensated curvature remains
- ΔV_REF ≈ 1.3–1.5 mV over [−20, 100] °C
- TC extracted in the ADE waveform calculator via `deriv(VDC("/Vref"))*(1/VDC("/Vref"))*1e6`
- See `/results` for plots and data.

## Tools

- Cadence Virtuoso ADE L
- Spectre
- gpdk090 PDK

## Reproducing

1. Set up a Virtuoso environment with gpdk090.
2. Import the netlists in `/netlists` (or rebuild the schematic from `/docs`).
3. Load the ADE state in `/ade` and run the DC temperature sweep.
4. A nodeset file is provided to seed the sweep from a known-good warm operating
   point and avoid the zero-current startup state at cold corners.

## Reference

Barteselli, Sant, Gaggl, Baschirotto, "Design Techniques for Low-Power and
Low-Voltage Bandgaps," *Electricity* 2021, 2, 271–284.
Note: this project targets a higher V_REF and looser TC than the paper (which
targets 600 mV / 5 ppm/°C with trimming + curvature compensation, neither used here).
