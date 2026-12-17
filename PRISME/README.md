# OECD/NEA PRISME Experiments

The PRISME experiments were conducted by the Institut de radioprotection et de sûreté nucléaire (IRSN) at Cadarache, France, under the OECD Nuclear Energy Agency. The FDS Validation Guide states that the test reports are not publicly available. It cites the following publications, and none of them is in the FDS validation test reports folder on Google Drive:

> L. Audouin, L. Rigollet, H. Prétrel, W. Le Saux and M. Röwekamp. OECD PRISME project: Fires in confined and ventilated nuclear-type multi-compartments—Overview and main experimental results. Fire Safety Journal, 62:80–101, 2013.

> J. Wahlqvist and P. van Hees. Validation of FDS for large-scale well-confined mechanically ventilated fire scenarios with emphasis on predicting ventilation system behavior. Fire Safety Journal, 62:102–114, 2013.

> J. Dreisbach, S. Nowlen, K. McGrattan and S. Hostikka. Electrical Cable Failure—Experiments and Simulation. Interflam 2010, pp. 1857–1866, 2010.

> H. Prétrel. Interaction between water spray and smoke in a fire event in a confined and mechanically ventilated enclosure. Fire Safety Journal, 91:336–346, 2017.

> T. Beji and H. Prétrel. Computational Fluid Dynamics Simulations of Water Spray Interaction with Smoke in a Confined and a Mechanically-Ventilated Enclosure Fire. Fire Safety Journal, 103801, 2023.

The folder holds data from four groups of experiments: DOOR, SOURCE, LEAK, and the water spray test PR2_FES_PA2a. The DOOR, SOURCE, and spray files are measured time histories with French channel names (for example `HAUT`/`BAS` for high/low). The `_HGL` files and `v_l1_l2.csv` were reduced from them in this repository. None of the commits that added the files states where the data came from. Because the reports are not available, no values have been checked against a source.

## PRISME DOOR: `PRS_Dn.csv`

Tests D1 to D6: two rooms (L1, L2) connected by a doorway, and a third room (L3) in D6. Row 1 holds the IRSN channel names and row 2 the units (s, C, mol/mol, Pa, kW/m2, m3/s, kg, kg/s, l/min). Data start on row 3, with `TIME` at 15 s intervals from about −60 s. There are about 400 to 560 channels. The Validation Guide explains the naming of the cable thermocouples (`TCA_L2_HE_SURF`: analytical cable, room 2, high, east, surface). The other names follow the same pattern: `TG` gas temperature, `TP` wall temperature, `FLT`/`FLR` total/radiative heat flux, `O2`/`CO2`/`CO` with `HAUT`/`BAS` (high/low), `P` pressure, `DADM`/`DEXT` inlet/exhaust flow, and `V_L1_L2_hhh` doorway velocity at height hhh cm. The files were added in June 2015 (commit `82fb43e`, "Add PRISME DOOR results"). The Validation Guide states that Wahlqvist and van Hees contributed the FDS input files.

## PRISME DOOR HGL: `PRS_Dn_Room_m_HGL.csv`

Columns `Time` (s), `Height` (m), `T_lower` (°C), `T_upper` (°C), at the times of `PRS_Dn.csv`.

The Validation Guide states that each room had three vertical arrays of 18 thermocouples, and that the array above the fire was excluded. The files were checked against the reduction method of the Validation Guide's HGL chapter (`Utilities/Python/scripts/layer_height.py` in the fds repository), using a ceiling height of 4.0 m and the thermocouple heights in the channel names. They are reproduced within about 0.01 m and 0.01 °C as follows:

- Room 1: arrays `TG_L1_NW` and `TG_L1_SE`, weighted equally; the plume array `TG_L1_FP` is excluded.
- Room 2: arrays `TG_L2_CC`, `TG_L2_NE`, and `TG_L2_SW`, weighted equally.
- Room 3 (D6): arrays `TG_L3_CC`, `TG_L3_NE`, and `TG_L3_SW`, weighted equally. A few rows differ by up to 0.1 m.

The method was checked against the files; the tool actually used to produce them is not recorded.

## PRISME SOURCE: `PRS_SI_Dn.csv` and `PRS_SI_Dn_HGL.csv`

Tests D1 to D6, D5a, and D6a: a single room (L2) connected to the ventilation network. Same layout as the DOOR files, with 87 channels at 10 s intervals from 0 s to 3300 s. The files were added in September and October 2015 (commits `0b9a4e5` and `e86efa7`).

The HGL files were reduced from the single array `TGL2_NE` (18 thermocouples, 0.05 m to 3.90 m) with a ceiling height of 4.0 m. This is recorded in the `layer_height` input file `PRS_SI_D1_HGL.input`, which existed from October to December 2015, and the files are reproduced by that method within 0.02 m and 0.1 °C. The Validation Guide also describes the reduction.

In December 2015 (commit `14f9fbe`, "Add PRISME SOURCE files"), the ventilation flow rates (`DADM`, `DEXT`, `DVJ`) in all `PRS_SI_Dn.csv` files were changed from negative to positive, and the gas concentrations were rounded to three significant figures.

## PRISME LEAK: `PRISME_Test_LK_n*.csv`

Temperatures (°C, inferred) for Tests LK 1 to 4. `Air` is the gas temperature near the cables. The other columns are named after cables (`GRS_1`, `IRSN_2`, `NRC_1`, `TRAC_3`, `VTT_1`, …). Tests 1 and 2 are split into `_Lower` and `_Upper` files. Time is in s from about −60 s, at about 1 s intervals, and some times repeat. The files were added in February 2010 (commit `346b30e`) and have not changed since.

The Validation Guide states that the measured gas temperature near the cables was used as the exposing temperature for THIEF calculations of the cable temperatures. The validation scripts plot `Air` and the cable columns, and use the cable columns to find the time to reach the failure temperature. The files do not say where on the cable the temperature was measured.

## Water spray test: `PR2_FES_PA2a.csv` and `PR2_FES_PA2a_ebudget.csv`

`PR2_FES_PA2a.csv` holds 28 channels of the test analyzed by Prétrel (2017) and Beji and Prétrel (2023), in the same IRSN naming and units, at 10 s intervals from 0 s to 1250 s. `D_WATER_SPRAY` (L/min) rises from near zero to about 75 L/min at 420 s. It was added on May 3, 2023 (commit `f2e0846`), and the next day all of its data rows were replaced (commit `f9ad843`, "Pretrel data update"). The reason is not given.

`PR2_FES_PA2a_ebudget.csv` gives `Q_vent`, `Q_wall`, and `Q_water` (kW) as constant values from 250 s to 400 s and from 500 s to 650 s, separated by a `NaN` row at 450 s. It was added on May 4, 2023 (commit `f215433`, "Pretrel energy budget"). The origin of these values is not documented.

## Doorway velocity profile: `v_l1_l2.csv`

`H` (m) and the time-averaged doorway velocity (m/s) for DOOR tests `D1` to `D6`. It was added in September 2025 (commit `157d781`) with the message "Add time averaged vel profile for PRISME". The averaging period is not documented. Each column equals the plain average of the 14 bidirectional probe channels `V_..._205` to `V_..._005` of `PRS_Dn.csv` over these rows:

- D1: `V_L1_L2`, 196 s to 390 s (14 rows)
- D2: `V_L1_L2`, 196 s to 345 s (11 rows)
- D3: `V_L1_L2`, 226 s to 391 s (12 rows)
- D4: `V_L1_L2`, 1037 s to 1080 s (4 rows)
- D5: `V_L1_L2`, 90 s to 106 s (2 rows)
- D6: `V_L2_L3`, the doorway between rooms 2 and 3, 300 s to 390 s (7 rows)

## Notes

- In every HGL file, `Height` is set to 4.0 m (the ceiling) for the first rows: up to between 0 s and 76 s in the DOOR files, and the first 4 to 6 rows (0 s to 50 s) in the SOURCE files. This is not what the reduction gives. In Room 2 of D1 and D2, the following three rows (31 s to 61 s) also have heights that step down from the ceiling (3.9, 3.7, 3.6 m and 3.5, 3.3, 3.1 m), where the reduction gives 1.2 m to 2.9 m. These edits are not documented.
- The validation scripts compare the D6 column of `v_l1_l2.csv` with the predicted velocity in the doorway between rooms 1 and 2. The D6 values match the room 2–3 probes (`V_L2_L3`), not the room 1–2 probes; no window of the `V_L1_L2` channels reproduces them.
- The SOURCE HGL files keep the padded header `   Time , Height , T_lower , T_upper` written by the Fortran `layer_height` program; the DOOR HGL files have an unpadded header.
- CFAST also uses files in this folder.
