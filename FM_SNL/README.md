# FM/SNL Enclosure Fire Experiments

These data are taken from the following reports:

> S.P. Nowlen. Enclosure Environment Characterization Testing for the Baseline Validation of Computer Fire Simulation Codes. NUREG/CR-4681 (SAND86-1296), Sandia National Laboratories, Albuquerque, New Mexico, March 1987.

> J.M. Chavez and S.P. Nowlen. An Experimental Investigation of Internally Ignited Fires in Nuclear Power Plant Control Cabinets, Part II: Room Effects Tests. NUREG/CR-4527 (SAND86-0336), Sandia National Laboratories, Albuquerque, New Mexico, November 1988.

The FDS validation test reports folder on Google Drive has `FM_SNL_Test_Report.pdf`. It is a scan of NUREG/CR-4527, both Volume 1 (Part I: Cabinet Effects Tests, April 1987) and Volume 2 (Part II: Room Effects Tests, November 1988). Volume 2 describes Tests 21 to 25. NUREG/CR-4681, which covers the earlier tests, is not in the folder.

The 25 experiments were conducted at Factory Mutual Research Corporation in 1985 in an enclosure about 18 m × 12 m × 6.1 m. There are two files per test. `FM_SNL_Test_n_TC.csv` contains thermocouple data in the form in which they were received; their origin is described below. `FM_SNL_Test_n_Layer.csv` contains the hot gas layer (HGL) height and temperatures reduced from them. FDS uses Tests 1 to 17, 21, and 22.

## Thermocouples: `FM_SNL_Test_n_TC.csv`

Row 1 holds the channel numbers. Row 2 holds the units, `DEG.C`, or `N/C` for channels 140 to 161. Data start on row 3, with time in s in the `TIME` column. All tests except Test 5 have channels 1 to 179. The sampling interval is about 5 s (2 s to 6 s in some tests), and the times are rounded to whole seconds. The Validation Guide states that aspirated thermocouples were used for all the temperature measurements used.

A spreadsheet for each of Tests 4, 5, and 21 (`FM_SNL_Test_n.xls`) was added in July 2007 (commit `3cb5c22`) and deleted in February 2008 (commit `a76c886`). They have one sheet per thermocouple tree. Each column heading gives the channel number and the height as a fraction of the ceiling height H:

- Sectors 1, 2, and 3: channels 1–5, 6–10, and 11–15, at 0.98 H, 0.90 H, 0.70 H, 0.50 H, and 0.30 H
- Stations 1 to 10: channels 16 to 25 at 0.98 H, plus four lower channels each between 41 and 80
- Stations 11 to 16: channels 26 to 31, all at 0.98 H

The spreadsheets give time in both min and s. The present files for Tests 4 and 21 contain these channels with the same values. The only differences are that times are rounded to whole seconds and that some values are rounded to integers in the spreadsheets but have one decimal in the CSV files (at most 0.5 °C difference). The CSV files therefore come from a source with more digits than the spreadsheets (inferred from the data), and they also contain channels the spreadsheets lack. That source is not documented; the files were added in September 2011 with the message "New FM/SNL datasets" (commit `b1473ac`). The spreadsheets carry no other information about where the data came from.

`FM_SNL_Test_5_TC.csv` is different. It holds only channels 1 to 15 and 28, and its times are those of the spreadsheet (for example 7.98 s and 103.02 s). It was made in 2011 by renaming the earlier `FM_Test_5.csv` (added February 2008), which held channels 1 to 15, and adding channel 28. All 16 channels match the spreadsheet exactly.

The FDS validation scripts plot channels 1 and 11 (Sectors 1 and 3 at 0.98 H) as the ceiling jet temperature. As the plume temperature, they plot channel 28 in Tests 1 to 5 and 7 to 9, and channel 24 (Station 9 at 0.98 H) in the other tests.

As a spot check, the Test 21 Sector 2 data (channels 6 to 10) agree with Figure 13 of NUREG/CR-4527 Volume 2: about 17 °C at the start, a peak of about 96 °C at 0.98 H near 19 min, and about 53 °C at 0.98 H at 29 min.

## Hot gas layer: `FM_SNL_Test_n_Layer.csv`

Columns: `Time` (s), `Height` (m), `T_lower` (°C), `T_upper` (°C), at the times of the thermocouple file.

The Validation Guide states that the HGL was reduced from the Sector 1, 2, and 3 trees, weighted evenly, and that Tests 21 and 22 used Sectors 1 and 3 only, because Sector 2 was partly within the plume. The reduction method is the one in the Validation Guide's HGL chapter. The header row of the files (`   Time , Height , T_lower , T_upper`) is the one written by the Fortran program `layer_height.f`. That program was added to the fds repository in January 2009 (`Utilities/Data_Processing`), and `Utilities/Python/scripts/layer_height.py` later replaced it.

The data were checked against that algorithm, using thermocouple heights 1.83 m, 3.05 m, 4.27 m, 5.49 m, and 5.98 m and a ceiling height of 6.1 m. Apart from the start-up rows described in the Notes, the files are reproduced within about 0.01 m and 0.01 °C with the following inputs:

- all three sectors in every test, including Tests 21 and 22;
- a weight of 0.33 on each sector, not 1/3.

Because the weights sum to 0.99, the averaged absolute temperature is 1 % low. `T_lower` and `T_upper` are therefore about 3 °C below the thermocouple average (at 20 °C, 0.01 × 293 K). `Height` does not depend on this scaling. Input files for `layer_height` (`FM_Test_n.input`) existed for Tests 4, 5, and 21 from May to September 2011, for the files that preceded the present ones. They used three sectors weighted 0.33 each (Test 4), three sectors weighted 0.34, 0.33, and 0.33 (Test 5), and Sectors 1 and 3 weighted 0.5 each (Test 21). The present Test 5 and Test 21 files do not match these inputs: they match three sectors weighted 0.33 each.

## Notes

- At the start of each test, before the layer forms, `Height` is set to 6.1 m (the ceiling) and `T_upper` is held at its value at `t` = 0. The program does not produce these values. The period lasts up to 35 s in most tests, 60 s to 120 s in Tests 4, 5, 9, 10, and 21, 160 s to 270 s in Tests 8, 18, and 22, and about 1100 s to 1300 s in Tests 24 and 25. In Tests 2 and 9, some early rows have `Height` set to 6.1 m but `T_upper` from the reduction. In the rows just after this period, `Height` in some tests differs from the reduction by up to 3.5 m (Test 10), 2.4 m (Test 21), and less than 1 m elsewhere (for example, Tests 2, 4, 18, 23, and 25). The reasons for these edits are not documented.
- In October 2012 (commit `967f23b`), three rows of `FM_SNL_Test_2_Layer.csv` (935 s, 940 s, and 1200 s) were removed because their `T_upper` was −273 °C.
- Channels 140 to 161 are marked `N/C`. They are zero in most tests, but hold nonzero values in others (for example, Tests 19, 20, 22, and 24).
- Tests 19, 20, and 22 have two rows at `t` = 0. Test 13 has values below −50 °C in channels 24, 25, and 30 in its first two rows, and Test 24 has −78.9 °C in channel 145 at 2045 s.
- The header of `FM_SNL_Test_1_Layer.csv` was changed from `   Time , Height , T_lower , T_upper` to `Time,Height,T_lower,T_upper` in April 2026 (commit `1ff552a`). The other layer files keep the padded header written by `layer_height.f`.
- The Validation Guide gives the HRR as measured by oxygen consumption calorimetry. For Tests 4, 5, and 21, it gives sustained values of 510 kW, 480 kW, and 470 kW, estimated from the test report; these came from Steve Nowlen, the test director. The HRR is not stored in this folder.
