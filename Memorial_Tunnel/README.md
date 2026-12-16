# Memorial Tunnel Fire Ventilation Test Program

These data are associated with the following reports, all prepared by Bechtel/Parsons Brinckerhoff for the Massachusetts Highway Department and the Federal Highway Administration:

> Memorial Tunnel Fire Ventilation Test Program, Comprehensive Test Report, November 1995. Volume 1 and Volume 2, "Natural Ventilation and Longitudinal Ventilation with Jet Fans".

> Memorial Tunnel Fire Ventilation Test Program, Phase IV Report, January 1999.

> Memorial Tunnel Fire Ventilation Test Program, Memorial Tunnel Test Data Report.

The reports are in the FDS validation test reports folder on Google Drive as `Memorial_Tunnel_Test_Report_Volume_1.pdf`, `Memorial_Tunnel_Test_Report_Volume_2.pdf`, `Memorial_Tunnel_Phase_4_Report.pdf` and `Memorial_Tunnel_Data_Report.pdf`.

Except for `Cold_Flow_Series_1.csv`, the `.csv` files were converted from the original Excel workbooks, one per test and data type, by `data_processing/read_xls.py`. The workbooks are not in this repository. The conversion of all 98 tests was added in November 2023 (commit message "Add all Memorial Tunnel data files").

## Tests

As stated in the FDS Validation Guide, 98 fire ventilation tests were run between 1993 and 1995 in a decommissioned road tunnel in West Virginia, 854 m long, 8.8 m wide and 7.9 m high. Eighty-one tests used transverse ventilation, with a ceiling 4.4 m above the roadway. Seventeen used natural or longitudinal ventilation with jet fans and no ceiling. The guide's tables `tab:Memorial_Test_Matrix_Transverse` and `tab:Memorial_Test_Matrix` list the nominal heat release rate and ventilation sequence of each test.

The paths of the original workbooks, listed in `data_processing/File_Names.csv`, are `VOLUME<n>/TH<test>/<type><test>.XLS`. The volume numbers match the volumes of the Comprehensive Test Report listed in Volume 1, for example Volume 2 for natural and longitudinal ventilation and Volume 3 for full transverse ventilation. The Phase IV report says that a CD-ROM version of the 9-volume report was produced with all of its data. The workbooks presumably came from that CD-ROM (inferred).

| Volume | Ventilation (Volume 1) | Tests |
|---|---|---|
| 2 | Natural and longitudinal with jet fans | 501, 502, 605, 606A, 607, 608, 610, 611, 612B, 615B, 617A, 618A, 621A, 622B, 623B, 624B, 625B |
| 3 | Full transverse | 101CR, 102, 102R, 102R1, 103 to 111, 112A, 113A, 115A, 126B, 126BR1, 128B |
| 4 | Partial transverse supply and exhaust | 202, 203, 205, 207A, 208A, 210, 212, 214A, 215A, 216A, 217A, 218B, 223, 226, 227A, 244B, 247B, 248B, 249B, 252B |
| 5 | Two-zone partial transverse | 229, 230, 231, 233, 235, 236, 238A, 239, 245B, 246B, 250B, 251B |
| 6 | Partial transverse with single point extraction | 301A, 302A, 303A, 305A, 306A, 309A, 312A, 313A, 338B to 346B |
| 7 | Partial transverse with oversized exhaust ports | 401A, 403A, 404A, 407B, 408B |
| 8 | Point supply and point exhaust | 314, 315A, 316, 317A, 318A, 319A, 320A, 321A |

## Test records

The files are named `<type><test>.csv`, for example `TP615B.csv`. Row 1 is the header, row 2 is units, and the first column is `Time` (s). The channel names are those of the workbooks. The Data Report (Appendix B) defines the channel names of the archived test data, and the meanings below are taken from it where the names match.

| Type | Tests | Columns | Units | Conversion in `read_xls.py` |
|---|---|---|---|---|
| `TP` | all 98 | `TIWC<loop><elevation>`, and in Volume 2 also `TINC<loop><elevation>`: average temperature of the thermocouples at one elevation of one instrument loop | °C | from °F, × 0.556 − 17.78 |
| `VP` | all 98 | `VT<loop><elevation>2V`: air velocity at one elevation of one loop (Volume 2: see Notes) | m/s | from ft/min, × 0.00508 |
| `QP` | all 98 | `Loop 214`, `Loop 209`, … `Loop 202`: volume flow at each loop | m³/s | from cfm, × 0.000472 |
| `CO` | all 98 | `CT<loop><sample point>`: carbon monoxide | ppm | none |
| `HR` / `HRR` | all 98 (`HRR` for Volume 2) | `Based On Efficiency`, `Raw (Calculated)`: heat release rate | kW | from MW, × 1000 |
| `AP` | Volumes 3 to 8 | `South Central Fans`, `North Central Fans`: air flow of the central fans | m³/s | from cfm, × 0.000472 |
| `FT` | Volumes 3 to 8 | `South Central Fans`, `North Central Fans`: temperature at the central fans | °C | from °F, × 0.556 − 17.78 |

- The Data Report says that the heat release rate was archived in two channels, `QI001`, the smoothed heat release rate with combustion efficiency, and `QI001:RAW`, without it. `Based On Efficiency` and `Raw (Calculated)` appear to be these two channels (inferred from the names).
- The plotting scripts in the FDS repository treat elevation A as the lowest.
- `read_xls.py` reads the sheet `Graph_Data` of each workbook, applies the factor and addend in `File_Names.csv`, and writes every value with two decimals. It drops the rows before the last time of 0.5 s or less, so most files start at 0.00 s.
- The time step is about 30 s and irregular, for example 0, 6.5, 27.5, 57.5 s. A few files, such as `TP223.csv`, `HR223.csv` and `AP223.csv`, have steps of 2.5 s to 9 s.
- The time origin is not documented. The Data Report notes that time zero of the archived data is not the time of full pan engulfment.

The validation plots use the `HR` and `HRR` files of most tests, and the `TP`, `VP` and `QP` files of the Volume 2 tests. The plotting scripts `Memorial_Tunnel.py` and `Memorial_Tunnel_2.py` also read the `TP`, `QP`, `HR` and `HRR` files to draw temperature contours.

## Cold flow tests

`Cold_Flow_Series_1.csv` gives the volume flow (m³/s) through the tunnel, `Volume Flow with Silhouettes` and `Volume Flow without Silhouettes`, for 1 to 15 operating jet fans. It was added in July 2022. The origin of `Cold_Flow_Series_1.csv` is not documented.

The Data Report describes Series 1 of the jet fan cold flow tests: 15 tests with 1 to 15 fans, with the flow averaged over 6 minutes after it stabilized. Vehicle silhouettes were steel plates placed on the roadway to simulate the blockage of stopped vehicles. The Validation Guide says the cold flow volume flows in the 1995 test report are about 20 % higher than those in the Phase IV report, because instrument packages reduced the cross-sectional area at the measurement locations.

The plotting script `Memorial_Tunnel.py` in the FDS repository reads this file but does not plot it. It plots instead five measured flows written into the script, 169.4, 164.7, 292.6, 372.4 and 379.9 m³/s for 3, 3, 9, 15 and 15 fans. These equal 359, 349, 620, 789 and 805 thousand cfm, values that appear in the cold flow results table of the Phase IV report.

## History

- July 2022: the first files, for the 17 Volume 2 tests, were made by a script `xls_to_csv.py` with different names (`TP-501.csv`, `VF-501.csv`, `HRR-501.csv`, …) and different rounding. Later that month they were edited by hand, for example "Remove negative HRR values" and "Clean up data", which set the heat release rate of Test 624B to zero after 1409.5 s.
- November 2023: these files and the script were replaced by the output of `read_xls.py` for all 98 tests. The 2022 hand edits were not carried over.
- November 2023: rows with repeated times were removed from `AP223.csv`, `HR223.csv` and `TP223.csv`, and a last row with an out-of-order time (2030.88 s) from `AP317A.csv`, `HR317A.csv` and `TP317A.csv`. One of these commits has the message "Remove redundant columns", but it removed rows.

## Spot check

The Volume 2 test report gives two observations for Test 501:

- Loop 307, elevation C peaks at 134 °F, with a maximum carbon monoxide concentration of 102 ppm. `TINC307C` in `TP501.csv` peaks at 56.56 °C (133.8 °F) at 1677.5 s, and `CT307C2` in `CO501.csv` peaks at 101.75 ppm at 1977.5 s. These agree.
- Loop 302, elevation C peaks at 76 °F, with no carbon monoxide. Up to 1800 s, `TINC302C` peaks at 25.09 °C (77.2 °F) and `CT302C2` is 0, which agree. After about 2000 s they rise to 92.6 °C and 120 ppm. Volume 2 says the test was concluded when the central fans were started, about 29 minutes after ignition, so these later values were probably recorded after the end of the test (inferred).

## Notes

- In the 17 `VP` files of Volume 2, the columns are labelled with temperature channel names (`TIWC202G`, `TINC301H`, …), although the units row says m/s. The values match the velocity columns of the July 2022 files, where `TINC301A` was labelled `301-U-A2`. The validation plots use `TINC305H` of these files as the velocity at loop 305, elevation H. The `TIWC202` and `TINC214` columns of `VP501.csv` are zero throughout.
- Many records contain values that are not physical. 56 of the 98 heat release rate files contain negative values. There are single-point spikes, for example 1,267 MW at 542.5 s in `HR252B.csv` (a 20 MW test) and 974 MW at 1978.5 s in `HRR624B.csv`. The 2022 hand edits had removed such values from the Volume 2 files, including this spike in Test 624B; the current files keep them.
- `Raw (Calculated)` is zero throughout in the `HR` files of the 11 tests from 101CR to 109. 145 `CO` columns are zero throughout, and 17 `CO` files (Tests 101CR to 111, 223, 235, 316 and 407B) have a column with an empty name.
- The record lengths of the data types of a test sometimes differ, for example `TP223.csv` has 460 rows and `QP223.csv` 78. `CO102R1.csv` starts at 167 s.
- The °F conversion uses the factor 0.556 rather than 5/9. This raises converted temperatures by about 0.4 °C at 1000 °F.
