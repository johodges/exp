# ATF Corridors Experiments

These experiments are described in the following report:

> D.T. Sheppard and B.W. Klein. Burn Tests in Two Story Structure with Hallways. ATF Laboratories, Ammendale, Maryland, 2009.

The report is in the FDS validation test reports folder on Google Drive as `ATF_Corridors_Test_Report.pdf`. That copy is an incomplete draft dated April 2, 2009, with blanks in the text. It describes the structure, lists 18 experiments, gives the locations of the thermocouple trees and the planned fire curves, but contains no results or data.

The `_avg.csv` files are averages of the replicate tests of each fire size. The 18 single-test files they were made from were added in 2009 and deleted in 2013. The `_HGL_1.csv` and `_HGL_2.csv` files are hot gas layer reductions. The origin of the single-test files is not documented beyond their commit history.

## Experiments

As stated in the FDS Validation Guide:

- The experiments were run in 2008 in the ATF Fire Research Laboratory, Ammendale, Maryland, in a two-story structure with two 17.0 m hallways connected by a stairway.
- The fire was a 0.45 m square natural gas burner near the closed end of the first-floor hallway. The only opening was the open end of the second-floor hallway.
- Thermocouple tree A was close to the fire, B halfway down the first-floor hallway, C near the stairwell entrance on the first floor, D in the stairwell doorway on the first floor, E roughly on the vertical centerline of the stairwell, F near the stairwell opening on the second floor, and G near the exit of the second-floor hallway.
- Velocity was measured at trees H and I on the first floor and J and K on the second floor, with bi-directional probes.

## Averaged test records

`ATF_Corridors_048kW_avg.csv`, `_097kW_avg.csv`, `_242kW_avg.csv`, `_250kW_avg.csv`, `_485kW_avg.csv` and `_Pulse_avg.csv`:

- Row 1 is the header, with a space after each comma. There is no units row. The units below are inferred from the magnitudes and names.
- `Time` (s) runs every 10 s from 0 s to between 730 s and 940 s.
- `HRR` is the heat release rate (kW). The steady values are about 48.6 kW, 97.0 kW, 243 kW, 250.5 kW and 485 kW. In the Pulse tests the heat release rate steps through 49, 97, 243, 49, 485 and 49 kW.
- `Heat_Flux_Wall1Radiative`, `Heat_Flux_Wall1Total`, `Heat_Flux_Wall2Total` and `Heat_Flux_HallTotal` are heat fluxes (kW/m²). Their locations are not documented here.
- `TC_A01` to `TC_G10` are gas temperatures (°C) on trees A to G, ten per tree except tree E, which has eight. Thermocouple 01 is the lowest on each tree.
- `VEL_TEMP_H01` to `VEL_TEMP_K04` are temperatures (°C) and `VEL_BDP_H01` to `VEL_BDP_K04` are velocities (m/s) at the four bi-directional probes of trees H to K. Probe 01 is the lowest and 04 the highest.

Each value is the arithmetic mean of the replicate tests at that time, as shown by recomputing the averages from the deleted single-test files. The replicates were:

| File | Tests |
|---|---|
| `048kW` | 3402, 3411, 3414, 3415, 3416 |
| `097kW` | 3418, 3419, 3420 |
| `242kW` | 3422, 3426 |
| `250kW` | 3429, 3430 |
| `485kW` | 3444, 3446, 3458 |
| `Pulse` | 3433, 3435, 3443 |

Some channels leave out replicates whose readings were bad. This is not recorded anywhere, but it follows from the recomputation:

- `048kW`: `TC_E01` without Test 3416; `VEL_TEMP_J03` without Test 3402; `VEL_TEMP_K04` without Test 3402 (and possibly 3415).
- `242kW`: `VEL_BDP_H03`, `VEL_BDP_H04` and `VEL_BDP_I04` from Test 3422 only. In Test 3426, `VEL_BDP_H04` and `VEL_BDP_I04` read −3 m/s and −5 m/s before ignition.
- `250kW`: `VEL_BDP_I03` and `VEL_BDP_I04` from Test 3429 only.
- `485kW`: `VEL_BDP_I03` from Tests 3444 and 3446 (possibly 3444 only); `VEL_BDP_I04` from Tests 3444 and 3446.
- `Pulse`: `VEL_BDP_I03` and `VEL_BDP_I04` from Test 3433 only.

## Hot gas layer

`ATF_Corridors_<size>_HGL_1.csv` (first floor) and `ATF_Corridors_<size>_HGL_2.csv` (second floor) were added in February 2013.

- Columns: `Time` (s), `Height` (m), `T_lower` and `T_upper` (°C). There is no units row.
- `Time` runs every 10 s, except in the `097kW` files, which are every 20 s.

`HGL_1` is reproduced, within about 0.01 m and 0.2 °C, by the method of Janssens described in the Validation Guide, applied to the average of trees A, B and C (inferred). The reproduction uses a ceiling height of 2.4 m and thermocouple heights of 0.24, 0.54, 0.85, 1.15, 1.46, 1.76, 2.07, 2.22, 2.29 and 2.34 m, taken from the FDS input files.

`HGL_2` could not be reproduced from trees F and G, alone or together, or from D and F. The Validation Guide says the upper corridor reduction used "Trees G and H", but tree H is a velocity tree on the first floor. `T_lower` in `HGL_2` (for example 21.5 °C) is higher than the lowest thermocouples of trees F and G (19.6 °C) at the same time. The origin of `HGL_2` is not documented.

The validation plots use `T_upper` and `Height` of both HGL files, the top and bottom thermocouples of trees A to G, and the velocity columns.

## Notes

- In February 2013, a commit with the message "Add HGL plots for ATF Corridors" added exactly 1.00 m/s to `VEL_BDP_H04` of `ATF_Corridors_242kW_avg.csv` from 0 s to 390 s (for example −1.02 m/s became −0.02 m/s at 0 s). All values after 390 s are NaN. The message does not mention the change. Before the change, the column equalled `VEL_BDP_H04` of Test 3422, which reads −1.02 m/s before ignition.
- The Validation Guide says probe 1 is the uppermost on the velocity trees. In these files and in the FDS input files, probe 01 is the lowest.
