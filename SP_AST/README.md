# SP Adiabatic Surface Temperature Experiments

This folder holds four groups of plate thermometer experiments, taken from the following reports:

> U. Wickström, R. Jansson, and H. Tuovinen. Validation fire tests on using the adiabatic surface temperature for predicting heat transfer. SP Report 2009:19, SP Technical Research Institute of Sweden, Borås, 2009.

> J. Sjöström, A. Byström, D. Lange, and U. Wickström. Thermal exposure to a steel column from localized fires. SP Report 2012:04, SP Technical Research Institute of Sweden, Borås, 2013.

> J. Sjöström, U. Wickström, and A. Byström. Validation data for room fire models: Experimental background. SP Report 2016:54, SP Technical Research Institute of Sweden, Borås, 2016.

The reports are in the FDS validation test reports folder on Google Drive as `SP_AST_Test_Report.pdf`, `SP_AST_Column_Test_Report.pdf`, and `SP_Report_2016_54.pdf`. The plate thermometer measurements in a cone calorimeter (`Plate_TC_*.csv`) have no report.

- `SP_AST_Test_*_exp.csv`: beam tests, reduced from the original 1 s records. The originals are in the git history only.
- `SP_AST_Column_*.csv`: column tests, sampled every 15 s, with averaged columns added.
- `Plate_TC_*_exp.csv`: cone calorimeter measurements, origin not documented.
- `SP_Room_*.csv`: room tests, taken from the spreadsheet dataset published with SP Report 2016:54.

## Beam tests (SP Report 2009:19)

`SP_AST_Test_1_exp.csv`, `SP_AST_Test_2_exp.csv`, `SP_AST_Test_3_exp.csv`

Three tests in the ISO 9705 room (3.6 m × 2.4 m × 2.4 m high) with a 450 kW gas burner and a steel beam hung 20 cm below the ceiling along the centre of the room. Test 1 used a hollow square section beam, and Tests 2 and 3 an I-beam. The burner was in a corner in Tests 1 and 2 and in the centre near the rear wall, under the beam, in Test 3. According to the report, the burner was turned off after 30 min in Tests 1 and 2, and in Test 1 a fan in the doorway was started after 40 min.

Columns (the names follow the notation of Appendix A of the report; the `Cn-` prefix is carried over from the original record headers):

- `Time` (s).
- `Cn-A1` to `Cn-A8`, `Cn-B1` to `Cn-B8`, `Cn-C1` to `Cn-C8`: steel temperatures (°C) at measuring stations A, B and C. The positions on the beam cross section are shown in Figure 10 of the report. Tests 2 and 3 have no `C8-A8`, `C16-B8` or `C36-C8`.
- `PT1` to `PT12`: plate thermometers (°C). `PT1` to `PT4` are at the four positions around the beam at station A, `PT5` to `PT8` at station B, and `PT9` to `PT12` at station C.
- `QT1` to `QT4`, `WT1` to `WT4`: quick-tip and welded thermocouples (°C) at the four positions of station A.
- `TC2`, `TC4`, …, `TC12`: shielded thermocouples (°C) at positions 2 and 4 of each station.
- `AST1` to `AST12`: adiabatic surface temperatures (°C) calculated from `PT1` to `PT12`.

Processing, recorded in the git history:

- The original records were committed in February 2009 (commit `2288aa971`, "Commit SP directories"). They had time in minutes, starting at −1 min, and samples about 1 s apart.
- Four days later (commit `cec79a43e`, "Process SP2009_AST data") they were replaced by the present files: time converted to seconds, one row about every 10 s (0.6 s, 10.8 s, 21 s, 30 s, …), temperatures rounded to 1 °C, and the `AST` columns added. Each value is consistent with the average of the ten 1 s samples up to that time: this reproduces about 90 % of the values exactly. t = 0 is the time zero of the original record.
- The `AST` columns cannot be reproduced exactly. Recalculating them from the `PT` columns with the inverse method and parameters of Section 2.3.1 of the report (Eqs. 19–22) gives values that differ by about 2 °C to 3 °C on average. The method actually used is not recorded. The report gives its own calculated AST values in Appendix C.
- In June 2009 blank `AST` cells at the end of each file were filled with `NaN` ("Add NaNs"). The `AST` columns are `NaN` for the last 6 to 13 rows (about the last 2 min).
- In December 2025 quote marks and commas were removed from the column labels. For example, `"C1,A1"` became `C1-A1`.

Spot check against the report's description of Test 1 at the end of the heating period (about 1790 s): `PT1` reads 705 °C against 764 °C (`QT1`) and 775 °C (`WT1`), and `PT4` reads 742 °C against 666 °C and 657 °C. The report says that the PT reads about 75 °C below the thermocouples at position 1 and almost 100 °C above them at position 4. At position 2 the PT and the thermocouples agree (558 °C to 566 °C), as the report also says.

## Column tests (SP Report 2012:04)

`SP_AST_Column_Heptane_1p1.csv`, `SP_AST_Column_Diesel_1p1.csv`, `SP_AST_Column_Diesel_1p9.csv`

A 6 m high steel column (203 mm outside diameter, 10 mm wall) was hung over 1.1 m heptane, 1.1 m diesel, and 1.9 m diesel pool fires. The report states that the data are available on the SP website and in Appendix B (as figures).

Columns, using the notation of Appendix A of the report:

- `Time` (s), every 15 s, to 1560 s (heptane), 2265 s (diesel 1.1 m) and 1410 s (diesel 1.9 m). One step in the heptane file is 14 s and the next 16 s.
- The height in each name (`1m` to `5m`) is measured along the column. The lower end of the column was 20 cm above the pool surface at the start of each test, and Table 2 of the report gives the same heights as 1.2 m to 5.2 m above the fuel surface.
- `pos1` to `pos4` are positions around the column, 90° apart. According to the report, the flames tilted towards position 1, and position 2 faced a mineral wool board.
- `PT`: standard plate thermometer. `SPT`: plate thermometer embedded in the column (positions 2 and 4 at 2 m and 4 m).
- `gas (0.25)` and `gas (0.50)`: thermocouples for gas temperature (TC25 and TC50 in the report). `gas 3m pos5` and `gas 5m pos5` have no size in the name.
- `steel ... upper` and `steel ... lower`: steel temperature above and below the PT at 2 m and 4 m. `steel 1m pos1` etc.: steel temperature at 1 m, 3 m and 5 m.
- `pos5`: instruments on the mineral wool board, at 1 m, 3 m and 5 m, facing column position 2: `PT`, `SPT` (flat), `gas` (TC25) and `HFM` (heat flux meter; units not stated in the file).
- All temperatures are in °C. The files have no units row.
- `SPT xm pos6` is not described in the report. Its origin is not documented.

The files were added in April 2012 ("Add addition SP_AST cases"). In October 2012 ("Add points to scatterplots, fix various files") these averaged columns were added, which were checked against the data:

- `PT 2m avg`, `PT 4m avg`: mean of the PT or SPT at positions 1 to 4.
- `gas (0.25) 2m avg`, `gas (0.25) 4m avg`: mean of `gas (0.25)` at positions 1 to 4.
- `steel 2m pos1 av` etc.: mean of `upper` and `lower`. `steel 2m avg`, `steel 4m avg`: mean of the four `upper`/`lower` readings at that height.

`NaN` marks missing values: `steel 1m pos1` for the first 24 rows of the diesel 1.1 m file, and one value of `gas (0.25) 2m pos1` and `gas (0.25) 2m avg` in the diesel 1.9 m file.

Spot check against Table 2 of the report (temperatures after 10 minutes): the steel temperatures at 600 s in the files agree with the table within a few degrees (for example, 579 °C, 211 °C and 62.5 °C at 1 m, 3 m and 5 m for heptane, against 584 °C, 214 °C and 63 °C). The gas temperatures agree to within the rounding of the table and the fluctuation of the signals.

At plot time, the validation scripts average the gas and PT temperatures over 600 s to 900 s (600 s to 800 s for heptane), and take the maximum of the steel temperatures. This is not stored in the files.

## Plate thermometers in a cone calorimeter

`Plate_TC_25_exp.csv`, `Plate_TC_75_exp.csv`

The temperature (°C) of a plate thermometer of the NIST design (Putorti et al., SMiRT 23 post-conference seminar, GRS-A-3845, 2015) exposed in a cone calorimeter to nominal heat fluxes of 25 kW/m² and 75 kW/m². This description is from the FDS Validation Guide, whose acknowledgements credit Anthony Putorti and Scott Bareham of NIST for the measurements. The files were added in May 2015 ("Add plate thermometer results from cone calorimeter"). Time is in 5 s steps, to 2010 s (25 kW/m²) and 1470 s (75 kW/m²). The maximum temperatures are 481.6 °C at 1065 s and 762.2 °C at 1150 s. The origin of the files beyond this is not documented. The 75 kW/m² file is written in fixed-width columns.

## Room tests (SP Report 2016:54)

`SP_Room_A1.csv` to `SP_Room_A5.csv`, `SP_Room_B1.csv`, `SP_Room_B2.csv`, `SP_Room_C1.csv` to `SP_Room_C3.csv`, `SP_Room_D1.csv`, `SP_Room_D2.csv`

Twelve tests in a room 2.7 m long, 1.8 m wide and 1.8 m high (inner dimensions), with a propane burner. The test names are those of Table 1 of the report:

- Series A, 100 mm lightweight concrete: A1, 1000 kW, virgin (moist) concrete; A2, 500 kW; A3, 1000 kW with the burner at the back wall; A4, 250 kW + 20 kW/min to 1250 kW; A5, 1000 kW, as A1 but after the free water was gone. The report states that A1 to A4 were run consecutively, and that there was no oxygen consumption calorimetry in series A.
- Series B, steel insulated on the inside (inner dimensions reduced to 2.6 m × 1.7 m × 1.7 m): B1 and B2, 1000 kW.
- Series C, uninsulated steel: C1, 500 kW; C2, 1000 kW; C3, 200 kW + 60 kW/min to 1250 kW.
- Series D, steel insulated on the outside: D1 and D2, 1000 kW.

The report states that the data are published as a spreadsheet: J. Sjöström and U. Wickström, Dataset: Validation data for room fire models, 2016, doi:10.13140/RG.2.1.5138.6482. The files were added in June 2016 ("Add SP_Room experimental data") without further description. Each has a header row and a units row (`s`, `C`, `mol/mol`, `kW`), and one row every 15 s. Whether the 15 s values are samples or averages of the spreadsheet data is not recorded.

- Column names are taken from the spreadsheet and partly in Swedish (`TC travers`, `TC suglada`). The FDS Validation Guide (Surface Temperature chapter) explains the PT naming: left and right as seen looking into the room, and the back wall is the short wall without the door.
- `O2`, `CO2`, `CO` (mol/mol): gas concentrations in the door opening, at the stated distance from the top of the opening.
- `TC tree door ...`: thermocouple tree in the doorway, height above the floor.
- `Tot HRR`, `Conv HRR` (kW): total and convective HRR from oxygen calorimetry. Series B to D only.

Time base: in B1 to D2 the temperatures start at ambient (20 °C to 29 °C) and the HRR rises from zero within the first 3 min (for example, the HRR of B1 is −28 kW at 45 s and 997 kW at 135 s). The A-series files start with temperatures well above ambient (maximum at t = 0 between 84 °C in A3 and 233 °C in A1). Where t = 0 falls relative to ignition in series A is not documented.

`NaN` marks missing values:

- `TC right wall front upper` is `NaN` throughout A1 to A5, and `TC tree door 1050 mm` throughout A5.
- In A1, `TC tree door 1490 mm` and the three `O2` channels are `NaN` for 111 to 239 of the 279 rows. In A5, the three `O2` channels are `NaN` for 201 to 259 of the 281 rows.
- In B1, B2, D1 and D2, the gas analyser channels (and in B1 and D1 the upper door thermocouples) are `NaN` for much of each test, up to all but the first 11 rows.
- C1 to C3 have no `NaN`.

The report notes that the TC trees inside the room did not work in A1 to A4, that the door TC at 1050 mm failed in several tests, and that the gas analysers drifted because of insufficient cooling traps.

Spot check of B1 against Figures 33 and 34 of the report: total HRR of about 1000 kW falling to about 850 kW, convective HRR of about 500 kW to 540 kW, and ceiling steel temperatures at the end of the test (1365 s) of 148.5 °C (right front), 115.7 °C (right mid), 92.6 °C (right back) and 85.8 °C (left mid). These agree with the figures.

## Notes

- In `SP_AST_Test_1_exp.csv`, `C7-A7` falls steadily from 23 °C at 10.8 s to −96 °C at 180.6 s and is `NaN` from 190.8 s on. The negative values of this failed thermocouple are left in the file.
- The FDS bibliography entry for the column tests (`Sjostrom:AST`) gives the title "Large scale test on thermal exposure to steel column exposed to pool fires", the year 2012, and three authors. The report in the Drive is titled "Thermal exposure to a steel column from localized fires", lists D. Lange as a fourth author, and is dated Borås 2013. Both carry the same report number (2012:04) and ISBN (978-91-87017-21-6).
- The FDS Validation Guide captions describe all the `SP_Room` tests as "Insulated Room", although series C is uninsulated steel according to the report.
