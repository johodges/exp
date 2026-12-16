# UL/NIJ House Experiments

These data are associated with the following report:

> D. Madrzykowski and C. Weinschenk. Impact of Fixed Ventilation on Fire Damage Patterns in Full-Scale Structures. UL Firefighter Safety Research Institute, Columbia, Maryland, April 2019.

The report is not in the FDS validation test reports folder on Google Drive. Nothing below was checked against it.

The FDS Validation Guide describes the experiments. UL FSRI, with support from the National Institute of Justice, burned a 0.6 m × 0.6 m natural gas burner in two unfurnished houses as doors and windows were opened and closed: a single-storey ranch house (250 kW) and a two-storey colonial house (500 kW). The files are:

- `Single_Story_Gas_Burner_1.csv` to `_5.csv` for the ranch house;
- `Two_Story_Gas_Burner_1.csv` to `_8.csv` for the colonial house;
- `_HGL.csv` files for the tests used in the Validation Guide: single-storey Tests 1, 2, and 5, and two-storey Tests 1, 4, and 6.

The time histories are instrument records supplied to the repository in 2017 and 2019. The commit history does not record how they were extracted. The HGL files are reduced from them.

## Time histories

- The first row holds the units and the second row the channel names. Data start on row 3. A September 2017 commit ("fix header row") swapped the two rows into this order.
- `Time` is in whole seconds. The steps are 15 s or 16 s (single-storey) and 13 s or 14 s (two-storey). Records start at 0 s or 1 s.
- The Validation Guide lists door and window opening and burner-off times for the six tests used. The files do not state the time origin.

Channel names begin with the number of the measurement location. The location tables of the Validation Guide give, for example, `4TC` in the hallway and `8TC` in the center of the family room.

- `nTCk` is thermocouple *k* of tree *n* (°C).
- `nBDPkV` and `nBDPkT` are the velocity (m/s) and temperature (°C) at bidirectional probe *k* in opening *n*.
- `nPTkV` is the pressure (Pa) at tap *k* of location *n*.

## HGL files

- Columns: `Time` (s), `Height` (m), `T_lower`, and `T_upper` (°C).
- The files were added in June 2019 by M. McKinnon (commit "Add files via upload", "Included HGL csv files for Validation Guide").
- They were recomputed here with the method of `Utilities/Python/scripts/layer_height.py` (Janssens and Tran), with start time 0.

**Single-storey.**

- Trees `4TC` and `5TC`, weights 0.5 each.
- Thermocouples `8` to `1` at 0.255 m, 0.56 m, …, 2.39 m.
- Ceiling at 2.4 m.

These are the inputs of `out/UL_NIJ_Houses/Single_Story_Gas_N_HGL.input`, which are used for the FDS results. The recomputation agrees to within 0.013 m and 0.022 °C.

**Two-storey.**

- Three trees: `7TC` (family room, west corner), `8TC` (family room, center), and `12TC` (foyer), with weights 0.333, 0.334, and 0.333.
- Thermocouples `16` to `1` at 1.02 m, 1.32 m, …, 5.59 m.
- Ceiling at 5.6 m.

The recomputation agrees to within 0.006 m and 0.002 °C. None of `7TC`, `8TC`, or `12TC` alone reproduces the files.

## Changes made in this repository

- **March 2017.** The single-storey files were added.
- **August 2017.** The single-storey files were replaced by versions that include pressure and velocity, and the two-storey files were added.
- **September 2017.** The header rows were swapped.
- **June 2019.** The HGL files were added.
- **July 2019** (commit "updated UL/NIJ experimental data", M. McKinnon). The commit message gives no explanation for these changes.
  - In the single-storey files, the twelve pressure columns of locations 1 to 4 were multiplied by 0.2, to within 0.015 Pa. Other columns changed by at most 0.01.
  - In the two-storey files, most pressure columns and many velocity columns changed by amounts that are not a single factor. Temperatures did not change.
  - The time column of `Two_Story_Gas_Burner_7.csv` was renamed from `Elapsed Time` to `Time`.
  - All two-storey HGL heights were lowered by exactly 0.1 m.
- **July 2019** (commit "Flip some velocity columns"). The signs of `1BDP2V`, `1BDP4V`, `1BDP5V`, and `6BDP1V` were reversed in `Single_Story_Gas_Burner_1.csv` and `_2.csv` only.

## Notes

- The Validation Guide states that the two-storey HGL was calculated from the single family-room tree `8TC`, and the FDS HGL inputs (`out/UL_NIJ_Houses/Two_Story_Gas_N_HGL.input`) use only `8TC`. The experimental HGL files average three trees, as shown above.
- The Validation Guide excludes the velocity data from the summary scatter plot because they are too noisy.
- Single-storey Tests 3 and 4 and two-storey Tests 2, 3, 5, 7, and 8 are not used in the validation plots.
