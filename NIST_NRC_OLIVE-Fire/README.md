# NIST/NRC OLIVE-Fire Experiments

These data are from the following report:

> K. McGrattan and I. Leventon. Oxygen-Limited Fires Inside Under-Ventilated Enclosures (OLIVE-Fire). NIST Technical Note 2232, National Institute of Standards and Technology, Gaithersburg, Maryland, August 2022.

The report is not in the FDS validation test reports folder on Google Drive, and it was not consulted for this README. The description below relies on the FDS Validation Guide (sections "NIST/NRC OLIVE-Fire Experiments" in the experiment and suppression chapters) and on the history of this folder.

The experiments were conducted at NIST in March 2022 with eight steel electrical enclosures. Of the 32 experiments, 18 natural gas experiments (Tests 3, 4, 8, 9, 12, 13, 15, 16, 17, 19, 22, 23, 24, 26, 27, 29, 30, 31) are included here. The files were added by K. McGrattan in March 2022 (`_hrr`, commit `0f3f73d`) and October 2022 (`_gas_temp`, commit `104431c`). The data acquisition records they came from are not in this repository, and the reduction from those records is not documented.

## Heat release rate (`Test_nn_hrr.csv`)

A header row and a units row. `Time` (s) from 0 s in steps of 10 s. `HRR_ideal` (kW) is the heat release rate based on the metered natural gas flow, and `HRR_actual` (kW) the heat release rate from oxygen consumption calorimetry, according to the Validation Guide. `HRR_actual` is slightly negative before ignition. The files are unchanged since they were added.

Spot check: the maximum of `HRR_actual` in each file is 0 % to 9 % above the maximum HRR listed for that test in the Validation Guide (Table "Summary of NIST/NRC OLIVE-Fire Experiments"). For example, Test 31: 403 kW (file) and 400 kW (guide); Test 12: 629 kW and 580 kW.

## Gas temperature and composition (`Test_nn_gas_temp.csv`)

A header row and a units row. `Time` (s) from 0 s in steps of 10 s. `TC-1` to `TC-9` are gas temperatures (°C) inside the enclosure. Tests 22, 23, 24, 27, 29, 30, and 31 have `TC-1` to `TC-7` only. Test 9 has no `TC-7`, and Test 26 has no `TC-8`. `O2`, `CO2`, and `CO` are volume fractions (mol/mol), measured near the ceiling of the enclosure according to the Validation Guide. Whether they are dry or wet is not documented. The thermocouple positions are not documented here.

The `_gas_temp` files cover a longer or shorter time than the `_hrr` file of the same test; for example, Test 15 runs to 1180 s and its `_hrr` file to 980 s.

In December 2022 (commit `42103a3`, whose message refers to another data set), `O2`, `CO2`, and `CO` were moved 20 s earlier in all 18 files: the value at time *t* is now the value previously listed at *t* + 20 s, and the last two rows are NaN. The reason is not recorded. The thermocouple values were rewritten without trailing zeros but not changed.

## Notes

- In Test 3, all nine thermocouple columns are constant for the whole test (30.5 °C, 28.4 °C, and so on). They do not contain measurements.
- The FDS validation plots use `HRR_ideal`, `HRR_actual`, `O2`, `CO2`, and `CO`, but not the thermocouples.
