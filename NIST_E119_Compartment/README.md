# NIST E119 Compartment Experiments

These data are taken from the following report:

> A. Sauca, C. Zhang, W. Grosshandler, L. Choe, and M. Bundy. Development of a Standard Fire Condition for a Large Compartment Floor Assembly. NIST Technical Note 2070, National Institute of Standards and Technology, Gaithersburg, Maryland, October 2019.

The report is not in the FDS validation test reports folder on Google Drive. Nothing below was checked against it.

In December 2018, three natural gas fires were burned in a compartment about 10.8 m × 7.0 m × 3.8 m at NIST. Tests 1 and 2 were 15 min replicates. Test 3 lasted 75 min and reached about 10 MW. `E119_Compartment_Test_n.csv` holds Test *n*. The files appear to be instrument records. They were committed in May 2019 (commit "Add NIST E119 Compartment Experiments"), and the commit history does not record how they were produced.

## Test files

- The first row holds the channel names and the second row the units (s, °C, kW/m², kW). Data start on row 3.
- The records start at *t* = 0 and have a 15 s interval. They end at 2145 s, 3090 s, and 5415 s.
- The time origin is not documented. The gas temperatures and the calorimetry heat release rate start to rise between 30 s and 60 s.

The FDS Validation Guide describes the channels used in the validation plots:

- `TC1` to `TC12` are sheathed thermocouples 0.305 m below the ceiling, used for the HGL comparison.
- `PT1` to `PT3` are plate thermometers.
- `HG1` to `HG3` are Gardon heat flux gauges in water-cooled pipes.

The other channels are not used in the validation plots, and their meaning is not documented here: `BeamTC1` to `BeamTC9`, `PT1_G` to `PT3_G`, `T1_1` to `T1_4`, and `T2_1` to `T2_4`.

`HRRburner` is the heat release rate of the burners and `HRR` is the heat release rate from calorimetry (kW).

## Notes

- In all three tests `HRRburner` reads about 840 kW to 900 kW in the first minute, while `HRR` is near zero and the temperatures are at ambient. Test 3 starts at −0.5 kW and jumps to 842 kW at 15 s. The data do not explain this.
- Test 2 starts with gas temperatures of about 29 °C and `BeamTC` values of about 52 °C (except `BeamTC8`), compared with 15 °C to 21 °C in Tests 1 and 3.
- `HRRburner` stops at 915 s (Test 1), 930 s (Test 2), and 4530 s (Test 3). The maximum in Test 3 is 10004 kW at 4515 s. These agree with the durations and peak heat release rate stated in the Validation Guide.
- In September 2025 a corrupted unit label in one column name of Test 3, `T2_2 (°C)`, was removed, leaving `T2_2` (commits "EXP: remove unrecognized character" and "EXP: remove unit too"). No data values have been changed since the files were added.
- The Validation Guide states that, because of symmetry, TC1 and TC4, TC2 and TC3, TC9 and TC12, and TC10 and TC11 are duplicates.
