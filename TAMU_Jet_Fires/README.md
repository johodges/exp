# TAMU Propane Jet Fires

The FDS Validation Guide cites the following paper for these experiments:

> B. Zhang, Y. Liu, D. Laboureur and M.S. Mannan. Experimental Study on Propane Jet Fire Hazards: Thermal Radiation. Industrial & Engineering Chemistry Research, 54:9251–9256, 2015.

The tests are also described in Section 4.2.1 of the following report, which documents the Sandia model validation database (a spreadsheet) for fires at LNG facilities:

> A. Luketa. Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2). SAND2026-19311, Sandia National Laboratories, Albuquerque, New Mexico, April 2026.

Neither document is in the FDS validation test reports folder on Google Drive. The paper could not be obtained for this review, so the values have not been checked against it. SAND2026-19311 describes the tests but tabulates no heat flux or flame data. Where the values were taken from is not documented.

Texas A&M University ran propane jet fires at the Brayton Fire Training Field. The repo has the horizontal vapor releases of test series 3, Tests 16, 17, 18 and 19. These are the tests that SAND2026-19311 includes in its database. In Test 19 the flow rate was changed in steps, each held for 50 s. The steps are labelled 19a to 19f, at mass flow rates from 0.016 to 0.11 kg/s (SAND2026-19311, Table 4-33).

## Heat flux (`TAMU_TNN.csv`)

`Exp` is the radiometer label and `HF` the average incident heat flux (kW/m², units inferred from the plotting script). According to SAND2026-19311, eleven radiometers stood 0.85 m above the ground, and only seven were reported for test series 3. The files have those seven: R1, R2, R5, R6, R9, R10 and R11. Their positions are in the FDS input files. `NaN` marks a reading that is missing (R5 in Test 16).

SAND2026-19311 notes that its database swaps the positions of R6 and R9, because R9 always read higher although R6 was reported to be closer to the fire. Whether the labels and positions used here follow that swap is not documented.

## Flame length (`TAMU_TNN_flame.csv`)

`Length` is the flame length (m). SAND2026-19311 defines it as the distance from the release point to the farthest edge of the visible flame, including the lift-off. The file has two rows, at `Time` = 10 s and 30 s, with identical values. The time column is not a measurement.

## Use in the FDS validation scripts

`Utilities/Python/scripts/TAMU_Jet_Fires.py` in the fds repo pairs each `HF` value with the last row of the FDS device file. After dropping pairs with a `NaN`, it writes `T16.csv`, `T17.csv`, … `T19f.csv` (columns `Index`, `Heat Flux`) into this folder and into the output folder. Dataplot reads those generated files. They are not committed.

## History

All files were added in August 2026 (commit "TAMU Jet Fires").

## Notes

- The flame length of step 19e (4.8 m) is larger than that of step 19f (4.4 m), although 19f had the higher flow rate. This could not be checked against the source.
