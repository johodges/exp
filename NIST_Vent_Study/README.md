# NIST Vent Study

There is no test report or paper for these experiments. As stated in the FDS Validation Guide, the 15 experiments were run in the summer of 2017 by NIST Summer Undergraduate Research Fellows Fateema Farzana and Cory Schovanec, and the guide contains all of the available description.

`Test_NN.csv` are the thermocouple records. `Test_NN_HGL.csv` are hot gas layer reductions of these records. The origin of the thermocouple records is not documented beyond the commit history below.

## Experiments

As stated in the FDS Validation Guide:

- The enclosure had two compartments, one above the other, each 119 cm × 121 cm in plan. The lower compartment was 59 cm high and the upper 61 cm. The floors were connected by one or two ceiling vents.
- The fire was a 10 cm square propane burner at 1.65 L/min, or 2.5 kW.
- Each experiment lasted 100 min, followed by a 5 min cool down. The guide's table `tab:NIST_Vent_Study` gives the times at which the windows and vents were opened, and the vent areas and shapes.
- Two trials were run for Tests 1 to 4. The temperatures differed by less than 1 °C.
- Tests 10 to 12 used a circular vent. They are not modelled or plotted.

## Thermocouple records

`Test_01.csv` to `Test_15.csv`:

- Row 1 is the header and row 2 is units.
- `Time` (s) runs every 10 s from 0 s to between 6080 s and 6330 s.
- `TC-01` to `TC-16` are gas temperatures (°C). `TC-01` to `TC-08` are in the upper compartment (floor 2) and `TC-09` to `TC-16` in the lower compartment (floor 1), each set from top to bottom. The Validation Guide gives their heights above the floor of each compartment: 56.5 cm to 10.5 cm on floor 2 and 51.8 cm to 7.0 cm on floor 1.

In Tests 1, 2 and 4, about half of the values have two decimals (for example 17.65). All other tests are given to 0.1 °C. This is consistent with these records being the average of the two trials (inferred).

## Hot gas layer

`Test_01_HGL.csv` to `Test_15_HGL.csv`:

- Row 1 is the header and row 2 is units.
- `Time` (s) runs every 10 s.
- `floor_n_Height` (m) is the layer height above the floor of compartment *n*. `floor_n_T_lower` and `floor_n_T_upper` (°C) are the lower and upper layer temperatures.

The files are reproduced by the method of Janssens described in the Validation Guide, applied separately to each floor (inferred). The reproduction uses a ceiling height of 0.60 m on each floor and thermocouples 5, 10, 15, 20, 25, 30, 40 and 50 cm below the ceiling, the distances given in the guide's HGL chapter. It matches Tests 7 and 13 to the printed digits, and Test 1 within 0.003 m and 0.2 °C. The heights in the guide's table of thermocouple heights give floor 1 layer heights about 0.04 m lower.

The validation plots use `floor_1_Height`, `floor_1_T_upper`, `floor_2_Height` and `floor_2_T_upper` of all tests except 10 to 12.

## History

- June 2017: the HGL files of Tests 1 to 6 were added (as `Test_1.csv` to `Test_6.csv`). Files `Test_1_avg.csv` and `Test_2_avg.csv`, added a week earlier, were removed (commit message "Remove redundant files").
- July 2017: the HGL files were renamed `Test_NN_HGL.csv`, and the thermocouple files of all tests and the HGL files of Tests 7 to 15 were added (commit message "general edits").
- May 2018: `floor_2_Height` was set to 0.6 m at the start of Tests 2, 3, 5 and 6, from 0 s to 1200 s, 2400 s, 1200 s and 800 s (commit message "Set HGL Height to max for beginning of experiment").

## Notes

- Test 3 shows no sign of averaging (no values with two decimals), although the Validation Guide says two trials were run for Tests 1 to 4.
- The HGL files of Tests 1 to 6 do not span the same times as the thermocouple files. For example, the Test 5 HGL file ends at 6420 s and the thermocouple file at 6290 s. For Tests 7 to 15, the HGL file has one more row, or the same number of rows, as the thermocouple file.
