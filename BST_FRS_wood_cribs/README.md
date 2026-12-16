# BST/FRS Wood Crib Fire Experiments

These experimental data have been digitized from the test report "Natural Fires in Large Compartments, A British Steel Technical, Fire Research Station, Collaborative project. British Steel, 1994" by Rahul Kallada Janardhan, during his doctoral project at Aalto University, 2021.

The report cited above is listed in the fds bibliography as:

> B.R. Kirby, D.E. Wainman, L.N. Tomlinson, T.R. Kay, and B.N. Peacock. Natural Fires in Large Scale Compartments - A British Steel Technical, Fire Research Station Collaborative Project. British Steel Technical, Swinden Laboratories, Rotherham, UK, June 1994.

The report is not in this repository or in the Drive folder of test reports, so the files could not be checked against it. The modeling of these tests is described in R. Kallada Janardhan and S. Hostikka, Fire Safety Journal 126 (2021) 103485.

Wood cribs were burned in a compartment 22.9 m long, 5.6 m deep, and 2.8 m high, with a single ventilation opening at one end. The FDS Validation Guide lists the six tests used for validation: fire loads of 40 kg/m² (Tests 1 and 4) and 20 kg/m² (Tests 2, 3, 5, 6), with ventilation openings of 1/1, 1/1, 1/2, 1/2, 1/4, and 1/8 of the full area for Tests 1 to 6. The report describes nine experiments. Whether the test numbers 1 to 6 used here are the report's own numbers is not recorded.

## BST_FRS_n.csv

S. Hostikka added the six files in June 2022 (commit `76dd21a51`, "Rename BST_FRS to BST_FRS_wood_cribs"). That commit is the first appearance of the files in this repository.

- `Time (s)`: 0 s to the end of the test, at intervals of 60 s. The last time is 7200 s (Test 1), 5400 s (Test 2), 8400 s (Test 3), 12540 s (Test 4), 10140 s (Test 5), and 27060 s (Test 6).
- `Line 2`, `Line 6`, `Line 10` (°C): gas temperature along crib lines 2 (back of the compartment), 6 (middle), and 10 (front, near the opening).

According to the Validation Guide, the temperatures were measured with 3 mm thermocouples 300 mm below the ceiling, and the average of the three thermocouples at the same position along the compartment is used for validation. Whether the curves in these files were digitized as averages, or digitized for each thermocouple and averaged afterwards, is not recorded.

Since the curves were digitized, the uniform 60 s time step implies that the digitized points were resampled onto that grid. How this was done is not documented.

The FDS validation plots use all three columns of all six files, with no plot-time processing.

## Notes

- The last row of `BST_FRS_4.csv` (12540 s) has `NaN` for `Line 10`. That curve ends one time step earlier.
- Some values dip below the starting temperature early in a test, for example `Line 6` of Test 4 falls from 20.4 °C at 0 s to 15.2 °C at 60 s. These values have been left as they are.
