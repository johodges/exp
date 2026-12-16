# NIST/NRC Compartment Experiments (ICFMP Benchmark Exercise 3)

These data are taken from the following report:

> A. Hamins, A. Maranghides, R. Johnsson, M. Donnelly, J. Yang, G. Mulholland and R.L. Anleitner. Report of Experimental Results for the International Fire Model Benchmarking and Validation Exercise #3. NIST Special Publication 1013-1 (NUREG/CR-6905), National Institute of Standards and Technology, Gaithersburg, Maryland, May 2006.

The report is in the FDS validation test reports folder on Google Drive as `NIST_NRC_Test_Report.pdf`. That copy is dated November 2003, revised June 2005.

Fifteen heptane or toluene spray fire tests (Tests 1–5, 7–10, 13–18) were run in June 2003 in a 21.7 m by 7.1 m by 3.82 m compartment. The report came with an electronic data set of two tab-delimited files per test, described in its Appendix D. `NIST_NRC_Test_nn_file_1.csv` and `NIST_NRC_Test_nn_file_2.csv` are these files, converted to comma-separated form and edited as described below. The `_layer` and `_gauge` files are reduced from them for FDS.

## History

- July 2007 (commit `30a3a77`): the 30 files were added as `ICFMP_BE#3_Test_nn_file_1.csv` and `_file_2.csv`. The source of the conversion is not recorded. File 1 of Tests 10, 15 and 18 was a placeholder in this commit; its content first appears in May 2008 (`a813fe6`).
- February 2008 (`0332a38`): the `_layer` files were added (see below).
- August 2008 (`b930601`): the files were renamed `NIST_NRC_Test_nn_*`.
- January 2013 (`f444364`): the `_gauge` files were added.
- 2016: the folder moved from `Validation/NIST_NRC/Experimental_Data` to `NIST_NRC`.

## File 1 (`NIST_NRC_Test_nn_file_1.csv`)

Table D.1 of the report lists the columns, with units, coordinates and NIST channel numbers. One header row gives the names, padded with spaces. There is no units row.

- `Time` (s) from −60 s to the end of the test in steps of 10 s. Time zero is the start of the fuel spray (Appendix D).
- Net heat flux of the uncooled wall, floor and ceiling gauges (`North U-1` and so on, kW/m²); tree, wall, cable and aspirated thermocouples (°C); `O2-1`, `O2-2` (upper and lower), `CO-3`, `CO2-4` (volume fraction); `Smoke Conc.` (mg/m³); cable target heat fluxes (kW/m²); `CompP` (Pa).
- The last columns are quantities calculated by NIST, as listed in Table D.1: door, supply and exhaust mass and energy flows, wall losses, `HRR (kW)`, and `Layer Height above floor (m)`, `Tavg lower layer (C)` and `Tavg upper layer (C)`. Section 9.2 of the report says the layer values are based on Tree 7. A two-layer reduction of the Tree 7 temperatures (the method in the Validation Guide) gives these three columns within about 0.02 m and 1 °C in Tests 1, 3, 5 and 13 (90 % of the rows); in Test 17 it does not agree.
- `Trans. (%/m)` follows. It was added in May 2026 (`fd70c63`, "Replace smoke density with transmission") and equals 100 exp(−σ<sub>s</sub> *M*<sub>s</sub> × 1 m) with σ<sub>s</sub> = 8.7 m²/g, the specific extinction coefficient in Section 5 of the report. It reproduces from `Smoke Conc.` within 0.005 %/m in all 15 tests.
- `Ext. Coef. (1/m)` is the last column. It was added in November 2026 (`cf709ed76`, "Add Extinction Coefficient") and equals σ<sub>s</sub> *M*<sub>s</sub> with the same σ<sub>s</sub> = 8.7 m²/g, written with two decimals. It reproduces from `Smoke Conc.` within 0.005 1/m in all 15 tests, and equals −ln(T/100) with T the `Trans. (%/m)` value. The commit changed no other value.
- Tests 16 and 18 have two more columns, `IU` and `IV`, before `Trans. (%/m)`. They were in the 2007 files. Their meaning is not documented.

The report says that a measurement not made has "0" in the first row and blanks below, and that an inoperative instrument has a blank column. In these files such columns have 999.0 in the first row (t = −60 s) and 0.0 below.

Edits since 2007:

- May 2008 (`a813fe6`, "Remove bogus zeros from O2 columns"; `0e6766d`, "Clean up"): the trailing records of `O2-1`, `O2-2`, `CO-3` and `CO2-4` were deleted from the time they drop to zero until the end of the test (from 1510 s in Test 1, for example). In most tests the first deleted value is not zero. The same commit `a813fe6` rounded Tests 3, 4, 5, 7, 8, 13, 16 and 17 from 10 significant figures to 3, the precision of the other tests.
- June 2008 (`ccc0162`): in Test 2, the `O2-1` values at 630 s and 640 s (0.115 and 0.103) were also deleted, so that the record ends at 620 s.
- June 2009 (`905ffee`): the blanks were written as NaN. In May 2026 (`fd70c63`) they became empty fields again, and the numbers were rewritten from E format to decimals without a change of value.
- January 2013 (`f444364`): in Tests 3, 4, 5, 13 and 16 the second of two columns named `TC South U-3-1` was renamed `TC South U-3-2`, as in the other tests.
- Header-only changes: `time (s)` became `Time` (2008, `14b317f`), `Vertical Cable Ts-31` and similar became `G-Ts-31` (2013, `9fce047`), and the `+` signs in `Door+Exhaust+Surfaces` were removed (2025, `b9c1b37`).

## File 2 (`NIST_NRC_Test_nn_file_2.csv`)

Table D.2 of the report lists the 69 columns. Tests 13 and 15 have four more, `BR` to `BU`, which are zero throughout. They include the door, supply and exhaust thermocouples, aspirated thermocouples (°C), the thermocouples on the marinite slabs, and the bidirectional probe velocities `BP ...` and `Ceiling C-4-V`, `Ceiling C-5-V` (m/s). Time runs from −60 s in steps of 10 s. The values are in Fortran E format with 10 significant figures, as added in 2007. The only change since then is the header of 2008 (`14b317f`). Columns not measured have 999.0 in the first row and 0.0 below.

## Hot gas layer (`NIST_NRC_Test_nn_layer.csv`)

`Time` (s), `Height` (m), `T_lower` and `T_upper` (°C), from 0 s in steps of 10 s. The header is padded with spaces and the values have two decimals, like the output of the Fortran program `layer_height.f` that was in the FDS repository from 2009 to 2017. The files are unchanged since February 2008, apart from the rename.

The Validation Guide (HGL chapter) says the layer height and temperature are calculated from Trees 1, 2, 3, 5, 6 and 7, and that Tree 4 was not used because TC 4-9 failed. The inputs and weights used for these files are not recorded. A two-layer reduction of Trees 1, 2, 3, 5, 6 and 7 with equal weights and a 3.82 m ceiling does not reproduce them: the median difference per test is 0.03 m to 0.5 m in height and 0.2 °C to 19 °C in `T_upper`. Using Tree 7 alone, or all seven trees, does not reproduce them either.

In February 2008 the folder also held `ICFMP_BE#3_Test_03_layer_equal_weight.csv` and `_layer_tree_7.csv`; they were deleted two weeks later (`97dd763`). The first matches the six-tree reduction in height, with temperatures that correspond to weights summing to 0.97. The second matches the Tree 7 reduction. Neither is the same as `NIST_NRC_Test_03_layer.csv`.

## Gauge heat flux (`NIST_NRC_Test_nn_gauge.csv`)

The 36 wall, floor and ceiling gauges (`N G-1` ... `C G-8`, kW/m², three decimals) from 0 s in steps of 10 s. The Validation Guide (heat flux chapter) gives the conversion from net to gauge heat flux:

*q*″<sub>gauge</sub> = *q*″<sub>net</sub> + σ (*T*<sub>gauge</sub>⁴ − *T*<sub>∞</sub>⁴) + *h* (*T*<sub>gauge</sub> − *T*<sub>∞</sub>), with *h* = 0.005 kW/(m²·K).

Applied to file 1, with the net flux `North U-1`, the gauge temperature `TC North U-1-1` (the "-1" thermocouple on the gauge) and *T*<sub>∞</sub> = 20 °C, it reproduces the values that are not NaN in all tests except 16 and 17. The largest difference in a test is between 0.002 kW/m² and 0.034 kW/m².

- Test 17 is not converted: its values equal the net flux of file 1, rounded to three decimals. Gauges whose thermocouple reads 0.0 in file 1 have 0.000 rather than NaN.
- In Test 16 every gauge is NaN. In Test 13 only `N G-1` has values. The Validation Guide says all heat flux measurements in Tests 13 and 16 were flawed.
- Other gauges are NaN for the whole test, or for most of it (Tests 10, 14, 15, 18). The selection criteria are not documented. They include the gauges whose net flux or thermocouple has 999.0 in file 1.

## Notes

- The Drive copy of the report gives J. Yang (Jiann Yang) as an author. The FDS bibliography entry `Hamins:SP1013-1` has "Yang, G.".
- Test 17 `Smoke Conc.` peaks at 353 mg/m³ at 280 s. Table 5.2 and Figure 5.5 of the report give 1.007 g/m³ at 275 s for this test. The ratio, about 0.35 throughout the test, is close to 29/80; footnote c of Table 5.2 says the path length was reduced from 80 cm to 29 cm for this measurement. `Trans. (%/m)` and `Ext. Coef. (1/m)` of Test 17 are computed from the file value. For Tests 1, 2, 3, 4 and 13 the file peaks are within 8 % of Table 5.2.
- The FDS validation plots use `Ext. Coef. (1/m)` from file 1.
- CFAST uses these files too.
