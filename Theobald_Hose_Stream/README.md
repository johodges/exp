# Theobald Hose Stream

These data are taken from the following reference:

> C. Theobald. The effect of Nozzle Design on the Stability and Performance of Turbulent Water Jets.  Fire Safety Journal, 4(1981) 1-13.

The aim of this test series is to allow for hose stream applications in FDS.  This is accomplished by reducing the particle drag to near zero for particles within the jet stream, prior to "primary breakup".

The paper is not in the Google Drive folder, and none of the values below were checked against it. According to the Validation Guide, Theobald fired water jets from fire hose nozzles of 1.3 cm to 2.5 cm nominal diameter over a range of pressures and elevation angles. He recorded the maximum throw, the maximum height of the arc and the horizontal distance to the maximum height, and correlated the jet break-up length with the Weber and Reynolds numbers. `theobald_effect_1981_fds.csv` lists the test conditions and results. The two shape factor files hold the coefficients of the break-up length correlation.

## Test conditions and results: `theobald_effect_1981_fds.csv`

The FDS cases use the "jet break-up length" reported in the paper as the PRIMARY_BREAKUP_LENGTH in the input files.

In the FDS repository, the python script `build_spray_input_files.py` reads `theobald_effect_1981_fds.csv` to generate the fds input files.

The file has one row per jet, 90 in all, with these columns:

- unnamed first column: the row index, 0 to 89. The input builder uses it as the case number in `Theobald_Test_<n>`.
- `nozzle`: nozzle 6, 7, 9 or 10. Nozzle 9 was written `9 (Rouse)` until October 9, 2025 (see Notes).
- `nozzle diameter (mm)`: 13, 19 and 25.4 mm for nozzles 7 and 9, and 13.5 mm for nozzles 6 and 10.
- `dP (bar)`: 2.1, 2.8, 4.1, 4.8 or 6.2 bar. These equal 30, 40, 60, 70 and 90 psi rounded to 0.1 bar, which suggests the pressures were converted from psi.
- `firing angle (deg.)`: 20° to 45°.
- `max height (m)` and `horiz distance to max height (m)`: given only for some of the 35° jets. The other cells are empty, not `NaN`.
- `max range (m)`: given for all 90 jets.
- `avg. x_b/d_0`: a dimensionless number that is the same for all rows with the same nozzle, diameter and pressure. Its origin is not documented. Neither the input builder nor the plotting script reads it. It is not reproduced by Theobald's Eq. (2) with the shape factors in this folder: the ratio of the file value to the computed value ranges from 0.38 to 0.94.

Ranges, heights and distances are given to 0.1 m. Seventeen of the 20 maximum heights and 17 of the 18 horizontal distances equal a whole number of feet rounded to 0.1 m (for example 18.3 m = 60 ft and 30.5 m = 100 ft). This suggests that they were converted from feet. The maximum ranges do not show this pattern as clearly (44 of 90). Where in the paper the values come from, a table or a figure, is not documented.

History of the file:

- July 13, 2022: first committed to the fds repository by N. Crump, as `Validation/Theobald_Hose_Stream/FDS_Input_Files/theobald_effect_1981_fds.csv` (fds commit `7dc6a3ac44`).
- August 4, 2022: added here (commit `085274270`, "added experimental parameters csv"), with identical content.
- October 9, 2025 (commit `19b6d490b`, "File format issues"): `9 (Rouse)` changed to `9`, `13.0` written as `13`, and `avg. x_b/d_0` shortened to nine significant digits. No values changed.

At plot time, `Utilities/Python/scripts/Theobald_Hose_Stream.py` in the fds repository plots the measured against the predicted maximum range, maximum height and horizontal distance to maximum height. It scales the diameter column internally for plotting.

## Shape factors: `Nozzle_10_shape_factor.csv` and `Table1_relative_shape_factors.csv`

The file `Nozzle_10_shape_factor.csv` was digitized from Fig. 7 of the paper.  Data for the relative shape factors of the other nozzles is taken from Table 1 of the paper.

- `Nozzle_10_shape_factor.csv`: the jet velocity `V (m/s)` and the shape factor of nozzle 10, `S_f_10`, at 8 points. The velocities are irregular and given to four significant figures, as expected of digitized points.
- `Table1_relative_shape_factors.csv`: the jet velocity `V (m/s)`, and the shape factors of nozzles 6, 9 (Rouse) and 7 relative to nozzle 10. The velocities are exactly 3.71√p for p = 10, 15, 20, 30, 40, 60, 80 and 110 psi. This is the relation the input builder uses for the efflux velocity, which suggests the table's columns were given as pressures and converted to velocity.

History of `Table1_relative_shape_factors.csv`:

- August 5, 2022 (commit `80035a13e`): added as `Table1_shape_factors.csv`, with headers `S_f_6, S_f_9, S_f_7`.
- Same day (commit `e4522ecac`): headers changed to `S_f_6/S_f_10` and so on.
- Same day (commit `0c876ae92`): file renamed, headers changed to the nozzle names `6`, `9(Rouse)`, `7`, and a column `10` added with every value 1.0. That column is not from Table 1. It is the reference nozzle against which the factors are defined, and it lets the builder look up every nozzle by name.

The input builder interpolates both files at the efflux velocity, V = 3.71√p with p in psi. It multiplies the two factors and computes the 50 % break-up length Z from Theobald's Eq. (2) (comment in the builder), then sets `PRIMARY_BREAKUP_LENGTH` to 2Z.

## Notes

- The input builder is now `Validation/Theobald_Hose_Stream/FDS_Input_Files/Build_Input_Files/build_input_files.py` in the fds repository. It was renamed from `build_spray_input_files.py` on July 14, 2022 (fds commit `c495b204c3`).
- The FDS inputs do not use a break-up length reported in the paper directly. Since August 5, 2022, the builder has set `PRIMARY_BREAKUP_LENGTH` to twice the 50 % break-up length calculated from Eq. (2) with the shape factors above, and the Validation Guide says "twice the value of Z". Earlier versions of the builder used 0.75 and then 1.0 times a length from a simpler form of the correlation.
- The builder looks up the relative shape factor by the nozzle name in `theobald_effect_1981_fds.csv`, with spaces removed. Since nozzle `9 (Rouse)` was renamed `9` in October 2025, the name no longer matches the column header `9(Rouse)` of `Table1_relative_shape_factors.csv`. Re-running the builder would fail for the nozzle 9 rows. The FDS inputs in the repository were generated before the rename.
