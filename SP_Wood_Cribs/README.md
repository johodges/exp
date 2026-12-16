# SP Wood Crib Experiments

These data are from the experiments described in the following report and paper:

> R. Hansen and H. Ingason. Model scale fire experiments in a model tunnel with wooden pallets at varying distances. Mälardalen University, Sweden, August 2010.

> R. Hansen and H. Ingason. Heat release rates of multiple objects at varying distances. Fire Safety Journal, 52:1–10, 2012.

Neither is in this repository or in the Drive folder of test reports, so the files could not be checked against them.

Piles of 1:4 scale wood pallets were burned in a model tunnel 10 m long, 0.6 m wide, and 0.4 m high, with a longitudinal air flow. The upwind pile was ignited, and the fire spread from pile to pile. According to the FDS Validation Guide (Burning Rate chapter), Tests 1, 4, and 12 had a single pile and the others four piles, and the wind speed was 0.3 m/s in Test 1, 0.9 m/s in Test 12, and 0.6 m/s in the other tests. Test 2 was set up differently and is not used, so there is no `Test2.csv`.

K. McGrattan added the files in November 2019: Tests 3, 6, and 9 on 7 November (commit `249024abe`, "Add SP_Wood_Cribs data") and the other eight tests the next day (commit `9fc57cc89`, "SP Wood Cribs: More data"). The commits do not record where the files came from or how they were reduced. The regular 5 s time step and fixed number of decimals suggest a reduced data record rather than values digitized from figures, but this is an inference.

## TestN.csv

**Row 1 holds the units and row 2 the column names**, the reverse of the usual order. There are 31 columns:

- `Time` (s), at intervals of 5 s from 0 s to between 535 s (Test 1) and 760 s (Test 3)
- `HRR` (kW)
- `T1` to `T21` (°C)
- `PT1` to `PT4` (°C)
- `O2` (mol/mol)
- `Vel_upstream`, `Vel_downstream`, `Duct_Vel` (m/s)

The positions of the thermocouples (`T`), the `PT` sensors, the oxygen sample, and the velocity probes are not documented in this repository. The names `PT1` to `PT4` suggest plate thermometers, but this is not recorded.

The FDS validation plots use only `HRR`, with no plot-time processing.

## Notes

- At 0 s, `HRR` is between −1.7 kW and 0.6 kW, negative in most tests. These values are left as they are.
- In `Test12.csv`, `O2` starts at 2.093E-03 instead of about 0.209, and `Duct_Vel` starts at 1.00 m/s instead of 6 to 11 m/s as in the other tests. The cause is not recorded. These columns are not used by the validation plots.
- In `Test9.csv`, `O2` stays between 0.2088 and 0.2093 throughout the test, whereas in the four-pile Tests 3, 5, 6, 8, 10, and 11 it falls below 0.01. The cause is not recorded.
