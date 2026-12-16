# Sandia Ethane, Ethylene, Propane and Isopentane Pool Fires

The FDS Validation Guide cites the following report for these experiments:

> A. Luketa, S. Adee, R. Allen and A. Cruz-Cabrera. Fire and Thermal Experiments in Support of the Model Evaluation Protocol for LNG Facility Fires. SAND2025-11078, Sandia National Laboratories, Albuquerque, New Mexico, September 2025.

The experiments are also described in Section 4.1.5 of the following report, which documents the Sandia model validation database (a spreadsheet) for fires at LNG facilities:

> A. Luketa. Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2). SAND2026-19311, Sandia National Laboratories, Albuquerque, New Mexico, April 2026.

Neither report is in the FDS validation test reports folder on Google Drive. Both are available from OSTI. SAND2025-11078 could not be obtained for this review, so the values have not been checked against it. SAND2026-19311 describes the measurements but tabulates no heat flux or flame data for these tests. All the files hold averages over steady periods. There are no time histories. Where the values were taken from is not documented.

Four 5 m diameter pool fires, one for each fuel, were run at Sandia's Lurance Canyon Burn Site. According to SAND2026-19311, the burning rate was set by the fuel supply rate, except for isopentane, which formed a liquid layer. That report gives the steady periods used for averaging (its Table 4-26):

| Fuel | Period 1 | Period 2 |
|---|---|---|
| Ethane | 72–100 s | 129–156 s |
| Ethylene | 320–346 s | 433–462 s |
| Propane | 328–378 s | |
| Isopentane | 356–383 s | |

## Heat flux (`<fuel>_pool.csv`)

`Exp` is the radiometer label, R1 to R40. SAND2026-19311 describes 40 wide-angle total heat flux gauges with a 180° view angle, all aimed horizontally. Their positions are not in this folder. They are in the FDS input files.

`HF` is the average incident heat flux (kW/m², units inferred from the plotting script) during steady burning. The ethane and ethylene files have two columns, `HF1` and `HF2`. These fuels had two steady periods, so `HF1` and `HF2` are presumably the averages over periods 1 and 2 (inferred). `NaN` marks a radiometer with no value. Why a radiometer has no value is not recorded.

## Flame geometry and emissive power (`<fuel>_pool_flame.csv`)

The columns give values seen from the south and west cameras:

- `SEP`: surface emissive power (kW/m²).
- `L_F`: flame length (m).
- `Tilt`: flame tilt (degrees).

Each period has two rows with identical values, at `Time` = 10 s and 40 s. For ethane and ethylene a second period follows after a row of `NaN`, at 50 s and 80 s. The times are not measurement times. The two rows stand in for one steady value so that it can be plotted against the time-averaged FDS result.

SAND2026-19311 gives the following definitions:

- The flame length runs from the center of the pool to the flame tip, through the middle of the flame.
- The tilt is measured from vertical.
- The SEP and flame dimensions come from the infrared cameras, using the region hotter than 1123 K (equivalent to 90 kW/m² for a blackbody).
- The SEP assumes an emissivity of 1 and is corrected for atmospheric attenuation.

Some tilts are negative. The sign convention is not documented.

## Use in the FDS validation scripts

`Utilities/Python/scripts/Sandia_Pool_Fires.py` in the fds repo reads only the second column of each `<fuel>_pool.csv` (`HF`, or `HF1` for ethane and ethylene). It pairs each value with the last row of the FDS device file. After dropping pairs with a `NaN`, it writes `Ethane.csv`, `Ethylene.csv`, `Propane.csv` and `Isopentane.csv` (columns `Index`, `Heat Flux`) into this folder and into the output folder. Dataplot reads those generated files. They are not committed, so they appear here as untracked files after the script runs. `HF2` is not used.

## History

- September 2025: the heat flux files were added to the folder `Sandia_Jets_Pools_Fireballs` (commit "FDS Validation: Sandia pool fire data").
- April 2026: commit "Minor edits" changed `propane_pool.csv`. R13 went from 37.3 to 37.2, R14 from 72.2 to `NaN`, and R34 from `12` to `12.0`. The reason is not recorded.
- April 2026: the folder was renamed `Sandia_Pool_Fires`.
- June 2026: the `_flame` files were added (commit "Add flame info").

## Notes

- In `ethylene_pool.csv` the row for R22 has a space before the second value (`R22,5.8, 6.2`).
