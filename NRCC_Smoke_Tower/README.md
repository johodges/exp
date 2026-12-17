# NRCC Smoke Tower Experiments

These data are from the propane burner experiments described in the following thesis:

> Y. Wang. A Study of Smoke Movement in Multi-storey Buildings Using Experiments and Computer Modelling. Master's thesis, Carleton University, Ottawa, Ontario, Canada, January 2008.

The selection of tests, the instrument naming and the FDS model follow:

> P.J. Tyson. Validation of Fire Dynamics Simulator (FDS) v6.2 for Smoke and Heat Transport in Multi-Storey Multi-Compartment Buildings. MSc dissertation, Ulster University, September 2015.

The tower itself is described in:

> G.Y. Achakji. NRCC Experimental Fire Tower for Studies on Smoke Movement and Smoke Control in Tall Buildings. Internal Report No. 512, National Research Council Canada, 1987.

All three are in the FDS validation test reports folder on Google Drive as `NRCC_Smoke_Tower_Yang_Masters_Thesis_2008.pdf` (the Wang thesis), `NRCC_Smoke_Tower_Tyson_Masters_Thesis_2015.pdf` and `NRCC_Smoke_Tower_Report_512_1987.pdf`.

The four tests, BK-R, CMP-R, CLC-I-R and CLC-II-R, used a propane burner on the fire floor to reproduce the temperatures of earlier fires of real fuel packages (BK, CMP, CLC-I, CLC-II). `BK-R.csv`, `CMP-R.csv`, `CLC-I-R.csv` and `CLC-II-R.csv` are time histories of the measurements. The `*_HGL.csv` files are reduced from them. Who prepared the measurement files, and from what original records, is not recorded: they were committed by K. McGrattan on Sep 1, 2015 ("Commit NRCC_Smoke_Tower results"), at the time the FDS inputs based on Tyson's dissertation (`TITLE='PJTyson MSc Dissertation'`) were added.

## Test records: BK-R.csv, CMP-R.csv, CLC-I-R.csv, CLC-II-R.csv

The first row gives the units and the second the column names. `TIME` (s) runs from −30 s at a uniform 10 s interval, to 5360 s (BK-R), 3020 s (CMP-R), 2580 s (CLC-I-R) and 2420 s (CLC-II-R). `HRR` is zero up to t = 0 and positive from t = 10 s, so t = 0 is the start of the burner (inferred).

- `Slot n`: thermocouple temperatures (°C). "Slot" is the channel of the data acquisition system and has no other meaning (FDS Validation Guide). The locations are given in comments on the `DEVC` lines of the FDS input files (`fds/Validation/NRCC_Smoke_Tower/FDS_Input_Files`), which follow Tyson's input file for CMP-R (his Appendix F):
  - `Slot 5` to `Slot 18` (no `Slot 7`): 13 thermocouples on a tree in the SW corner of the fire compartment, 2.95 m down to 0.62 m above the floor.
  - `Slot 19`: near the ceiling on the east side of the fire compartment, 3.1 m above the floor.
  - `Slot 21` to `Slot 25`: 5 thermocouples in the fire-floor lobby doorway, 2.05 m down to 0.35 m.
  - `Slot 20`, `Slot 4`, `Slot 52`, `Slot 44`, `Slot 72`, `Slot 64`, `Slot 92`, `Slot 84`, `Slot 112`, `Slot 104`: stair shaft, between flights, ground floor and floors 2 to 10.
  - `Slot 55`, `Slot 47`, `Slot 75`, `Slot 67`, `Slot 95`, `Slot 87`, `Slot 115`, `Slot 107`: lobbies of floors 3 to 10, 2.25 m above the floor.
  - `Slot 48`, `Slot 88`, `Slot 108`: east side ceiling of the compartments of floors 4, 8 and 10.
  - `Slot 66`: its location is not documented; it has no device in the FDS inputs or in Tyson's input file.
- `Slot 33`, `Slot 34`: O₂ and CO₂ volume fractions (mol/mol) on the fire-floor stair landing in front of the lobby door. CO (`Slot 35` in the FDS input) is not in the files; Tyson notes that little CO was recorded.
- `HRR` (kW): heat release rate estimated from the measured propane mass flow rate. Wang computes it with a heat of combustion of 43.7 kJ/g (Eq. 4-2 of the thesis). Tyson states that he used a combustion efficiency of 1 and 46 MJ/kg, but quotes the same peak values as Wang. Which value underlies the column is not recorded. The FDS inputs set the burner HRR with a ramp taken from this column.

Spot checks against the Wang thesis: the peak HRR is 2565.5 kW at 240 s in CLC-I-R (Wang: 2565 kW at 240 s) and 3372.0 kW at 380 s in CLC-II-R (Wang: 3372 kW at 385 s). In BK-R the file has a maximum of 3035.3 kW at 1160 s, and 2959.4 kW at 1150 s, where Wang gives a peak of 3067 kW at 1150 s; in CMP-R the maximum is 3208.3 kW at 710 s, where Wang gives "about 3200 kW at about 650 s". Tyson states that the instruments recorded at intervals of 5 s to 10 s. How the records were brought to the uniform 10 s interval in these files (sampling, interpolation or averaging) is not documented.

## Layer files: *_Fire_Room_HGL.csv, *_Vestibule_HGL.csv

`Time` (s), `Height` (m), `T_lower` (°C) and `T_upper` (°C) of the hot gas layer, from t = 0 at 10 s intervals, written with two decimals. They were computed from the test records with the FDS layer-reduction method (the integral method used by `fds/Utilities/Python/scripts/layer_height.py`), using the same parameters as the `*_HGL.input` files that reduce the FDS output in the `out` repository:

- Fire room: the 13-thermocouple tree (`Slot 18` at 0.62 m up to `Slot 5` at 2.95 m) and a ceiling height of 3.6 m.
- Vestibule: the lobby doorway tree (`Slot 25` at 0.35 m up to `Slot 21` at 2.05 m) and a height of 2.1 m.

This was checked by repeating the reduction for all four tests: every value agrees with the files to within 0.01. With a ceiling height of 3.3 m instead, the fire-room upper-layer temperatures would be up to about 5 °C lower. `T_lower` is the lowest thermocouple of each tree.

The fire-room files were added on Sep 14, 2015 ("Add layer calculation for NRCC_Smoke_Tower") and the vestibule files on Sep 25, 2015. Only `T_upper` is plotted in the FDS Validation Guide.

## Notes

- Tyson gives the ceiling height of the ground and first (fire) floor apartments as 3300 mm, and the FDS Validation Guide gives the first two floors as 3.4 m slab to slab. The reason for the 3.6 m used in the fire-room layer reduction, for both the measurements and FDS, is not recorded.
- On Sep 10, 2015 ("Rework NRCC_Smoke_Tower input files") the `HRR` column of `CLC-II-R.csv` was replaced; no other column of any file changed. In the earlier version the rise to the 3372 kW peak occurred about 150 s later and some intermediate values were different. The commit message does not explain the change; the present timing agrees with Wang's peak at 385 s.
- On Jun 15, 2016, the line endings of the four test records were normalized ("normalize line endings").
- Floor numbering: the comments in the FDS inputs call the fire floor "Floor 2" and the floor below it "Ground Floor"; Tyson calls the fire floor the first floor.
- The Google Drive file `NRCC_Smoke_Tower_Yang_Masters_Thesis_2008.pdf` is the thesis of Yan Wang; "Yang" in the file name is not the author's name.
