# DelCo Trainer Experiments

These data are taken from the following report:

> J.M. Willi. Propane Gas Fire Experiments in Residential Scale Structures. NIST Technical Note 1953, National Institute of Standards and Technology, Gaithersburg, Maryland, February 2017.

The report is in the FDS validation test reports folder on Google Drive as `DelCo_Trainers_Test_Report.pdf`.

NIST burned propane gas burners in two training structures at the Delaware County Emergency Services Training Center in Sharon Hill, Pennsylvania. Tests 2 to 6 were in the single-storey East Structure, and Tests 22 to 25 in the two-storey West Structure. The report keeps the original test numbers.

- The `Test_N.csv` files are instrument records. They were committed in August 2016 without a record of where they came from, and have been edited since (see below).
- The `_HGL.csv` files are reduced from them.

## Test files `Test_N.csv`

- The first row holds the channel names and the second the units. Data start on row 3.
- Records start at 0 s and have a 10 s interval. They end at 2010 s (Test 2), 1870 s, 1690 s, 3250 s, 1700 s (Test 6), 1430 s (Test 22), 1000 s, 1150 s, and 930 s (Test 25).
- The event tables of the report (Figs. 3.1 to 3.3 and the West Structure tables) give times "for the data files". In each of them the burners are turned on at 0 s.

Channel names follow the channel lists of the report: Table 2.1 for the East Structure, and the corresponding table for the West Structure.

- `TC_An_k` (°C) is thermocouple *k* of array A*n*. In the room thermocouple arrays, *k* = 1 to 8 are 0.03 m, 0.30 m, 0.61 m, 0.91 m, 1.22 m, 1.52 m, 1.83 m, and 2.13 m below the ceiling, which is 2.4 m high. The doorway arrays of the East Structure are positioned relative to the soffit.
- `BDP_An_k` (m/s) are bidirectional probe velocities.
- `HF_*` and `RAD_*` (kW/m²) are total and radiative heat flux.
- `CO_A`, `CO2_A`, and `O2_A`, and the same with suffix `_B`, are dry gas volume fractions (mol/mol) from two gas sample inlets 1.22 m above the floor.

## HGL files

- `Test_N_Room_r_HGL.csv` is for Tests 2 to 6, Rooms 1 to 3. `Test_N_Floor_f_HGL.csv` is for Tests 22 to 25, Floors 1 and 2.
- Columns: `Time` (s), `Height` (m), `T_lower`, and `T_upper` (°C).

These files were added with the data in August 2016. They were recomputed here with the method of `Utilities/Python/scripts/layer_height.py` (Janssens and Tran). The inputs are those of the matching `out/DelCo_Trainers/Test_NN_*_HGL.input` files used for the FDS results:

- ceiling height 2.4 m;
- start time 0;
- thermocouples `_8` to `_1` at 0.27 m, 0.57 m, 0.88 m, 1.18 m, 1.49 m, 1.79 m, 2.17 m, and 2.37 m;
- the trees:

| File | Trees | Weights |
|---|---|---|
| `Room_1` | A1, A2 | 0.5, 0.5 |
| `Room_2` | A3 | 1 |
| `Room_3` | A4, A5 | 0.5, 0.5 |
| `Floor_1` | A1, A2, A3 | 0.33, 0.33, 0.34 |
| `Floor_2` | A7, A8, A9 | 0.33, 0.33, 0.34 |

The recomputation from the present data files reproduces all 23 HGL files to within 0.026 m and 0.021 °C.

## Changes made in this repository

- **August 2016.** The data and HGL files were added (commit "Add DelCo_Trainers").
- **September 2016** (commit "Clean up DelCo experimental files"). In Tests 2 to 6:
  - The gas columns were rounded to three significant figures.
  - The `_B` gas columns were moved later in time: by 50 s in Tests 2 and 3, 40 s in Test 4, and 30 s in Tests 5 and 6. The first records were filled with 0 for CO and CO₂ and with the initial value for O₂.
  - In Test 2, `CO2_B` also changed in ways that a shift does not explain.
  - The commit message does not give the reasons.
- **May 2018** (commit "Fix bad data"). In Test 2, `CO_B` from 150 s to the end was raised by a constant 0.00492 mol/mol, which removed negative values of about −0.005. The value at 140 s was changed from 0.000385 to 0.00074.
- **October 2019.** Carriage returns were removed. No values were changed.

## Notes

- The HGL inputs place thermocouple `_2` at 2.17 m. The channel lists put it 0.30 m below the 2.4 m ceiling, at 2.10 m.
  - The HGL files and the FDS HGL results both use 2.17 m.
  - With 2.10 m, the recomputed upper-layer temperature in Room 1 of Tests 2 and 5 rises by a median of about 1.4 °C to 2.0 °C (maximum 4.5 °C), and the interface height changes by up to 0.05 m.
- The report states that the heat release rates of Tests 2 to 4 could not be measured accurately and gives none. It lists heat release rates for Tests 5 and 6 and for the West Structure tests.
