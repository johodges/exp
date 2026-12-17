# Forest Products Laboratory Cone Calorimeter Data

These data are derived from the following data set:

> Cone Calorimeter Datasets. US Forest Service, Forest Products Laboratory Dataset, 2008. https://research.fs.usda.gov/fpl

None of the files here is a measurement. Each file is the mean heat release rate per unit area (HRRPUA) of the replicate FPL cone calorimeter tests of one material at one heat flux. The averaging script that produced the current files is not in this repository or in fds.

## Files

- `FPL_<material>-<HF>.csv`: 31 files, for eight wood products at 20, 35, 50, and 65 kW/m². `plywood_douglas_fir_12mm` has no 65 kW/m² file. The materials are `hardboard_6mm`, `lumber_redoak_20mm`, `osb_12mm`, `plywood_douglas_fir_12mm`, `plywood_douglas_fir_frt_12mm`, `plywood_oak_13mm`, `plywood_southern_pine_frt_11mm`, and `waferboard_13mm`.
- Columns: `Time` (s) and `HRRPUA` (kW/m², rounded to 0.1 kW/m²).
  - The first two rows are (0, 0) and (0.9 *t*<sub>ign</sub>, 0).
  - The averaged curve starts at *t*<sub>ign</sub>, with a step of 15 s, or about 12 s to 13.7 s in nine of the files.
  - The curves end while the HRRPUA is still 6 to 24 kW/m².
- The FDS Validation Guide (Table "Properties of FPL Materials") lists the FPL test numbers averaged for each material. For example, hardboard uses 670a-b, 682a-b, 697a-b, and 710a-b, and plywood oak uses 1a-c, 2a-c, 3a-c, and 4a-c.

## Source records

One spreadsheet per test (for example `697a.xls`) is kept in J. Hodges's public repository `github.com/johodges/materials`, under `data/fpl_materials/<material>/`. The commit that added them is described as a migration from a "2024 combustion symposium repo". The eight hardboard spreadsheets were examined for this README.

- Each is an export of the FPL cone software. A text header gives the test date (1998 for hardboard), the scan interval (1 s/scan), the sample surface area (0.00883 m², with the note "with frame; no grid"), the heat flux, the reduction parameters (C-factor, 13.1 MJ/kg O₂), and summary results, including `Time to Sustained Ignition`.
- The header is followed by a table of scan number, HRR (kW/m²), effective heat of combustion, SEA, MLR, CO₂ and CO yields, and duct flows.
- The HRR in these files is already per unit area. Its reduction was done by the FPL software.

## Processing

The current files are from fds/exp commit `8199ecad2` (June 1, 2023, "Update FPL data to cleaner processing"), renamed in `b0302f79d` ("Remove % from name"). The script that made them was not committed anywhere.

The first version (`4c5756d77`, May 13, 2023, and `fdfb3dbd8`, "Reduce precision") was produced by `scripts/process_fpl_data.py` in the materials repository. The copies in `../Scaling_Pyrolysis/FPL_*.csv` are identical to that first version to within 1e-13. That script:

1. Reads the HRR column of each test and sets negative values, and values before the reported `Time to Sustained Ignition`, to 0.
2. Interpolates each test onto a 1 s grid and applies a 41-point moving average.
3. Defines the ignition time of each test as the time at which the cumulative energy of the smoothed curve reaches 0.01 % of its total. *t*<sub>ign</sub> is the median of these.
4. Shifts each test to its own ignition time and takes the plain mean.
5. Resamples at 15 s, reducing the step by 10 % at a time until the energy is within 1 %. It prepends (0, 0) and (0.9 *t*<sub>ign</sub>, 0).

The script also records thickness, density, heat of combustion, and soot yield (SEA / 8700 m²/kg) for the specification table. Its specification file sets *k* = 0.4 W/(m·K) and *c* = 1.0 kJ/(kg·K).

**Spot check.** Steps 1 to 4 were applied to hardboard tests 697a and 697b (50 kW/m²).

- The replicate ignition times are 23 s and 32 s. Their median, 27.5 s, matches `../Scaling_Pyrolysis/FPL_hardboard_6mm-50.csv`.
- The mean curve peaks at 442.0 kW/m², against 441.3 kW/m² in that file.
- The reported times to sustained ignition are 27.63 s and 39.97 s.

**What changed in June 2023.** Peaks and total energies changed by only a few percent, but the ignition times moved later.

- Each *t*<sub>ign</sub> in this folder is 16.5 s to 33 s later than in the first version. The exception is `plywood_douglas_fir_frt_12mm-20`; see Notes.
- The rising part of the curve before the new *t*<sub>ign</sub> is dropped. For example, `FPL_hardboard_6mm-50.csv` goes from 0 at 49.5 s to 90.6 kW/m² at 55.0 s.
- For hardboard, the new *t*<sub>ign</sub> is 14 s to 31 s later than the mean reported time to sustained ignition: 289.5 s against 258.5 s at 20 kW/m², 94.0 s against 62.5 s at 35, 55.0 s against 33.8 s at 50, and 32.0 s against 18.8 s at 65.
- How the new ignition times were chosen is not documented.

## Notes

- For `plywood_douglas_fir_frt_12mm-20`, the first version (and `../Scaling_Pyrolysis`) puts the ignition at 6 s. That point was triggered by pre-ignition noise of about 0.5 kW/m². The HRRPUA does not exceed 5 kW/m² until about 396 s. The file in this folder uses 335 s.
- The FDS Validation Guide states that the FPL database gives no thermal properties, but it is not consistent about what was used in their place.
  - The section "FPL Materials" says the properties were taken from the SFPE Handbook (Tewarson).
  - The section "FPL Wood Experiments" says *k* = 0.4 W/(m·K), *c* = 1.0 kJ/(kg·K), and ε = 1.0 were fixed in order to compute an effective ignition temperature.
- **Current use.** The 2023 version of the fds case generator (`scaling_pyrolysis_cone_cases.csv`, removed in February 2024) read this folder. The current validation reads `../Scaling_Pyrolysis/FPL_*.csv`, which is the earlier processing, not these files.
