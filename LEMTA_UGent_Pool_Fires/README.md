# LEMTA/UGent Pool Fires

These data are from the experiments described in the following paper:

> T. Beji, B. Lafdal, and R. Mehaddi. Transient heat of liquids in pool fires. Fire Safety Journal, 142:104044, 2024.

The paper is not in this repository or in the Drive folder of test reports, so the files could not be checked against it.

Heptane (`H`) and methanol (`M`) were burned in square pans with an initial liquid depth of about 4.6 cm. The FDS Validation Guide gives the pan widths as 5.5, 8.0, 10.5, and 15.0 cm. The number in each file name (`5`, `8`, `10`, `15`) appears to be the pan width rounded to whole centimeters. This is inferred from the matching FDS inputs, which use 10 cm and 15 cm pans for `H10` and `H15`.

K. McGrattan added the 16 files on December 21, 2023 (commit `f00a25dbf`, message "LEMTA_UGent_Pool_Fires"). The commit does not say who supplied them or how they were reduced. The uniform time steps suggest they are records from the experiments rather than values digitized from the paper's figures, but this is an inference.

## Burning rate

`<fuel><size>_MLRPUA.csv` holds the mass loss rate per unit pan area. Row 1 holds the column names and row 2 the units:

- `Time` (s), at intervals of 30 s
- `MLRPUA` (g/(m²·s)), rounded to 0.01

The first value, at 0 s, is 0. The last row of every file is also 0. It follows a nonzero value one time step earlier, for example 24.79 at 1470 s and then 0.00 at 1500 s in `H10`. The rate does not taper to zero, so the final 0 appears to mark the end of the record rather than a measured burnout (inferred). Whether it was appended by hand is not documented. In `H8` the last interval is 10 s instead of 30 s.

How the mass loss rate was obtained (measurement method, differencing interval, smoothing) is not documented.

## Liquid temperatures

`<fuel><size>_temp.csv` holds the liquid temperatures (°C) measured near the pan center at 5 mm to 45 mm above the pan floor:

- `Time` (s), at intervals of 10 s
- `T05` to `T45` (°C), rounded to 0.1 °C. The number is the height above the pan floor in mm.

Row 1 holds the column names and row 2 the units. The initial depth of the liquid was about 46 mm, so `T45` starts near the liquid surface. It is already 5 °C to 27 °C above the other thermocouples at 10 s.

The FDS validation plots use `T05`, `T20`, and `T35` and the `MLRPUA` files, with no plot-time processing.
