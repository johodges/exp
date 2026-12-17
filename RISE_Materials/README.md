# RISE Fire Database: Cone Calorimeter Data

These data are derived from the following database:

> RISE Fire DataBase. RISE Research Institutes of Sweden, 2005. https://www.ri.se/en/expertise-areas/services/rise-fire-database

None of the files here is a measurement. Each file is the mean heat release rate per unit area (HRRPUA) of the cone calorimeter tests in the RISE database for one material, thickness, and heat flux, computed by a script. The script that produced these files is not in this repository or in fds.

## Files

- `<Material>-<thickness>mm-<HF>.csv`: 240 files for 77 material/thickness combinations. For example: `Fabric_Foam-28mm-50.csv` and `80_wool__20__Nylon_Glue_Plywood-22mm-25.csv`.
  - `<Material>` is the RISE `Material1` to `Material4` keywords joined with `_`, with spaces and commas also replaced by `_`.
  - `<thickness>` is the RISE `Thickness` scalar.
  - `<HF>` is the RISE `Flux` scalar (kW/m²). By file count: 15 (4), 20 (7), 25 (21), 30 (1), 35 (68), 40 (3), 50 (74), 75 (62).
- Columns: `Time` (s) and `HRRPUA` (kW/m²).
  - Both columns are rounded to 0.1.
  - The time step is uniform from *t* = 0 and differs from file to file.
  - HRRPUA is 0 before the ignition time.

## Source records

The RISE database exports one text file per test. A set of 406 of them (`Testdata-NNN.txt`) is kept in J. Hodges's public repository `github.com/johodges/materials`, under `data/rise_materials/`.

Each export has three sections:
- **Keywords:** `Material1` to `Material4`, `Product`, `Method` (e.g. ISO 5660), `Reference` (e.g. EUREFIC), and `Comment`.
- **Scalars:** `Flux`, `tig` (s), `qmax`, `q180`, `q300`, `DHc`, specific extinction area, `Area`, `Thickness`, and `Density`.
- **VectorData:** `Time` (s), `HRR` (kW/m²), MLR (g/s), and SEA. Time steps are irregular, about 2 s.

## Processing

The files were added in commit `d4aee5730` (May 24, 2023, "Add RISE cone calorimeter data."), and `%` was removed from the names in `b0302f79d` (June 13, 2023). The 2023 script was not committed.

The materials repository contains a later version of the same processing, `scripts/process_rise_database.py`. Its output matches these files (see the spot check below). That script:

1. Groups the tests by material (the material keywords joined by `|`) and by thickness. Thicknesses that differ by less than 0.5 mm are merged. It drops any material/thickness tested at only one heat flux.
2. Sets the HRRPUA of each test to 0 before its reported `tig`.
3. For each heat flux, shifts each test by its own `tig`, interpolates it onto a 0.1 s grid, and takes the mean. Each test is held at its last value after it ends.
4. Places the mean curve at *t*<sub>ign</sub>, preceded by the points (0, 0) and (*t*<sub>ign</sub> − 1, 0), and sets negative values and NaN to 0. See Notes for how *t*<sub>ign</sub> is chosen.
5. Resamples on a uniform grid from *t* = 0. The step starts at 15 s and is reduced by 10 % at a time until the energy is within 0.1 % and the peak is within 1 %. The step is never reduced below 0.1 s.
6. Rounds both columns to 0.1.

For the specification table, the script also computes the mean density and heat of combustion. It sets the soot yield to SEA / 8700 m²/kg, or 0.05 if no SEA is available, and uses *k* = 0.4 W/(m·K) and *c* = 1.0 kJ/(kg·K).

**Spot check.** `Plastic_faced_steel_sheet_Mineral_wool-25mm-25.csv`, `-35.csv`, and `-50.csv` were rebuilt from RISE tests CS000033 to CS000038 (EUREFIC, ISO 5660, two tests per heat flux) by following steps 1 to 4.
- The peaks match: 53.6, 63.9, and 68.2 kW/m².
- All values agree to within 1.6 kW/m². The only differences are in the first few seconds after ignition, where the rounded time column has repeated values (see Notes).

## Notes

- **Ignition time.** In step 4, the code means to use the mean of the reported `tig` values, but it takes the mean of a variable that holds only the last test's `tig`. So *t*<sub>ign</sub> is the `tig` of the last replicate read. For the spot-checked 25 kW/m² case, the reported values are 85 s and 80 s, and the file uses 80 s.
- In four files the step reached the 0.1 s limit, so rounding the times to 0.1 s produced repeated time values:
  - `Painted_paper_plasterboard_plasterboard-00mm-35.csv`
  - `Plastic_faced_steel_sheet_Mineral_wool-25mm-25.csv`, `-35.csv`, and `-50.csv`
- The FDS Validation Guide (section "RISE Materials") says the database contains cone data for 156 material/thickness combinations, and that 74 of them were used. Its tables list the RISE test numbers used for each material.
- The RISE database gives no thermal properties, and the guide is not consistent about what was used in their place.
  - Its Experiment chapter says they were taken from the SFPE Handbook.
  - Its Burning Rate chapter ("RISE Experiments") says *k* = 0.4 W/(m·K), *c* = 1.0 kJ/(kg·K), and ε = 1 were fixed in order to compute an effective ignition temperature.
- **Current use.** The 2023 version of the fds case generator (`scaling_pyrolysis_cone_cases.csv`, removed in February 2024) read this folder.
  - The current validation reads `../Scaling_Pyrolysis/RISE_*.csv`. Those files were produced by the materials-repository script in 2024, with lower-case names truncated to 40 characters.
  - 149 of the 240 files here are byte-identical to files there.
