# NBS Multi-Room Experiments

These data are taken from the following report:

> R.D. Peacock, S. Davis, and B.T. Lee. An Experimental Data Set for the Accuracy Assessment of Room Fire Models. NBSIR 88-3752, National Bureau of Standards, Gaithersburg, Maryland, April 1988.

The report is in the FDS validation test reports folder on Google Drive as `NBS_Multi-Room_Test_Report.pdf`. It is a scanned copy of NBSIR 88-3752 with no text layer. These are not the FM/NBS experiments of Heskestad and Hill, which are in `FM_NBS`.

The series had 45 gas burner fires in a suite of two small rooms joined by a corridor. Three 100 kW tests are in the repo: 100A (Set 1), 100O (Set 2), and 100Z (Set 4). `NBS_MV100A.csv`, `NBS_MV100O.csv`, and `NBS_MV100Z.csv` are unmodified extracts of the original data files. The `_layer.csv` files are reduced from them. `NIST_Plaza.csv` belongs to a different test series (see below).

## Thermocouple trees: `NBS_MV100x.csv`

- `Time` (s), every 10 s, from −60 s to 1800 s (100A), 1180 s (100O), or 1200 s (100Z). The temperature rise begins at `t` = 0.
- `T#n h` is the gas temperature (°C, integer) on thermocouple tree *n* at mark *h*. The report uses trees 1 through 8, one per position, to find the layer interface. Treating *h* as the height above the floor in inches matches the thermocouple heights in the FDS input files (for example, `T#1 14` is at 0.36 m). In the FDS input, Tree 1 is in the burn room.
- `ECC953`, `ECC963`, and `ECC871` (100O and 100Z only) are channels carried over from the original files. Their meaning is not documented.

The original data files, `MV100A.csv`, `MV100O.csv`, and `MV100Z.csv`, were added in July 2007 (commit `aef4662`) and deleted in February 2008 (commit `59950c5`). They are fixed-width text with a row of channel numbers, a row of channel names, and 255, 264, and 311 channels. They start 300, 320, and 600 s before `t` = 0. In July 2009 (commit `2b5818b`, "Simplify NBS_Multi_Room datasets"), the current files were made from them by keeping only the tree thermocouples and the rows from −60 s onward. For every column and row, the values are identical to the original files.

## Hot gas layer: `NBS_MV100x_Treen_layer.csv`

`Height` (m), `T_lower` (°C), and `T_upper` (°C) every 10 s from `t` = 0, for Trees 1, 3, 4, 5, and 6 (100A, 100O) and Trees 1, 3, 4, 5, and 7 (100Z). The Tree 1, 4, 5, 6, and 7 files were added in February 2008 (commit `0332a38`). The Tree 3 files were added in November 2012 (commit `2f5ea7e`). The commits do not say how the files were made.

The report (Section 3.4.1) determines the interface height from each tree's vertical temperature profile, following Cooper et al. Whether the repo files are the report's reductions or were reduced later is not documented. They are consistent with the integral method in the HGL chapter of the FDS Validation Guide, applied to the tree thermocouples in `NBS_MV100x.csv`:

- `T_lower` equals the lowest thermocouple on the tree exactly.
- Assuming ceiling heights of 2.2 m for Tree 1 and 2.4 m for the other trees (taken from the FDS input files), the method reproduces `Height` within 0.03 m, except for Tree 6, where the difference is up to 0.1 m.
- The method reproduces `T_upper` within 5 %, except for Tree 6, where the difference is up to 21 %.

## Notes

- In December 2011 (commit `4151375`, "Updated results testing MPI cases"), the first 1 to 8 rows of `Height` (`t` = 0 to at most 70 s) in the Tree 1, 4, 5, 6, and 7 files were replaced. The new values start at 2.2 m (Tree 1) or 2.4 m and decrease. The reduced values they replaced were between about 0.7 m and 1.9 m. The commit message does not mention the change. The Tree 3 files were not edited this way and still start at 1.05 m (100A), 1.74 m (100O), and 1.80 m (100Z).
- In March 2008 (commit `c5c9a2f`), a final row of `NaN` values at 1190 s was removed from the 100O layer files.
- The burn room thermocouples near the ceiling are above ambient before ignition (for example, 43 °C to 51 °C on Tree 1 in Test 100A at `t` = −60 s).
- `NBS_MV100Z.csv` ends with an empty line.
- The FDS Validation Guide states that only the HGL temperature and depth from these tests are used. It gives the HRR (110 kW, steady burning) and radiative fractions as information supplied by R. Peacock.

## `NIST_Plaza.csv`

This file is from the NIST seven-story hotel (Plaza Hotel) smoke control tests, not from the NBS multi-room series. The CFAST Validation Guide cites the source as:

> J.H. Klote. Fire Experiments of Zoned Smoke Control at the Plaza Hotel in Washington, DC. NISTIR 90-4253, National Institute of Standards and Technology, 1990.

The file was added in January 2018 by R. Peacock for CFAST (commit `80e89dd`, "Add NBS Multi-Story experimental data for CFAST V&V"). Only CFAST uses it. The commit does not say which test of the series it is or how the data were obtained.

- `Exp_Time` (s), every 30 s from 0 to 1800 s. After that row the measured columns are `NaN`.
- Measured columns: `T_upper_1`, `T_upper_2`, and `T_upper_7` (°C), `O2_2`, `CO_2`, and `CO2_2` (volume fractions), and `Pressure_7` (Pa). The suffixes appear to refer to locations; they are not defined.
- `Mod_Time`, `ULT_BR`, `ULT_Corr`, `O2_Corr`, `CO_Corr`, `CO2_Corr`, `ULT_Floor_7`, and `P_Floor_7` appear to be model results, not measurements. They have CFAST-style names, `Mod_Time` is in minutes, and the oxygen is in percent. Their origin is not documented.
