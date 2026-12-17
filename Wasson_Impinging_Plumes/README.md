# Wasson Impinging Plumes

These data are from the following thesis:

> R. Wasson. Separation of the Heat Transfer Components from Diffusion Flames Impinging onto Ceilings. PhD thesis, Virginia Tech, 2014.

The thesis is not in this repository or in the Drive folder of test reports, so the files could not be checked against it.

A 30 cm square propane burner with heat release rates of 50 kW and 90 kW was placed below a 1.2 m square ceiling at several heights. A hybrid heat flux gauge measured the heat flux at the stagnation point on the ceiling, and an aspirated thermocouple measured the gas temperature near the gauge. The FDS Validation Guide lists the six tests: 50 kW at 0.97, 0.64, and 0.49 m (Tests 1–3) and 90 kW at 1.28, 0.85, and 0.64 m (Tests 4–6). The height is measured from the top of the burner to the ceiling.

There are two kinds of files: the time histories of Tests 1–6, and a single gauge heat flux per test, which is what the FDS validation plots use.

## Time histories: wasson_testn.csv

J. Hodges added these files in February 2025 (commit `f2ca4e56d`, "add impinging jet data and McCaffrey spatial"). The commit does not record where they came from or how they were reduced. Their regular 10 s time step and values to 0.01 suggest a reduced data record rather than values digitized from figures, but this is an inference.

Row 1 holds the column names and row 2 the units:

- `Time` (s), at intervals of 10 s, from 0 s to between 230 s (Test 5) and 1080 s (Test 1)
- `qtot`, `qrr`, `qabs`, `qconv`, `qgauge` (kW/m²)
- `T_gas` (°C)

The meaning of `qtot`, `qrr`, `qabs`, and `qconv` is not documented in the repository. From the names, they appear to be the total, re-radiated, absorbed, and convective components of the heat flux to the gauge. `qgauge` appears to be the heat flux converted to a gauge at ambient temperature, as described in the Validation Guide. It is much larger than `qtot` (in Test 1 at 1080 s, 14.01 kW/m² against 1.58 kW/m²).

In September 2025, R. McDermott replaced the non-ASCII characters in the unit row (`kW/m²` and `°C`) with `kW/m2` and `C` (commit `d3771d551`). No values were changed.

The FDS validation plots do not use these files.

## Average gauge heat flux: wasson_testn_avg.csv

K. McGrattan added these files on February 20, 2025 (commit `bf5a14f05`, "Wasson averages"). Each holds:

- `x` (m): −0.1 and 0.1
- `HF_gauge` (kW/m²): one value, repeated in every row

The value is the gauge heat flux listed for that test in the table of the Wasson section of the FDS Validation Guide: 13.9, 35.7, 56.9, 23.1, 56.3, and 75.8 kW/m² for Tests 1–6. It is written at x = ±0.1 m so that it plots as a short horizontal line against the predicted heat flux profile across the ceiling. The two rows are repeated, so each file has four data rows.

According to the Guide, the gauge heat flux is the measured net heat flux plus the radiative and convective losses of the gauge relative to a gauge at 20 °C. How the single value per test was obtained from the time history is not documented. No contiguous time window of `wasson_testn.csv` gives both this heat flux and the gas temperature listed in the Guide for Tests 2–6. For example, the mean of the last 10 values of Test 2 is 35.6 kW/m² and 565 °C, compared with 35.7 kW/m² and 550.6 °C in the Guide.

## Notes

- `wasson_test3.csv` has two rows at 0 s. Its numbers are also formatted differently from the other files (no fixed width or trailing zeros).
- The Guide says Test 5 was left out because of high transience in the test data. The validation plots still draw it.
