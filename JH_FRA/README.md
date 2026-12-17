# JH/FRA Rail Car Experiments

The scaled compartment experiments (`JH_FRA_compartment_*`) are described in the following report:

> J.L. Hodges, M. DiDomizio, A. Kapahi and B.Y. Lattimer. Validation of Scaling Laws for Fully-Developed Passenger Rail Car Fires. Report DOT/FRA/ORD-22/23, Federal Railroad Administration, U.S. Department of Transportation, Washington, DC, June 2022.

The FDS Validation Guide attributes the material tests (cone calorimeter and NFPA 286 room-corner tests, `JH_FRA_materials_*` and `JH_FRA_nfpa286_*`) to:

> C. Luo, S. Kraft, M. DiDomizio, M. McKinnon, J.L. Hodges, S. Yazdani and B.Y. Lattimer. Heat Release Rate Requirements for Railcar Interior Finish. Report DOT/FRA/ORD-19/39, Federal Railroad Administration, U.S. Department of Transportation, Washington, DC, December 2019.

Neither report is in the FDS validation test reports folder on Google Drive. The Validation Guide also cites Yang et al., DOT/FRA/ORD-20/32 (2020), for the optimized material properties. No file here comes from that report.

All files were added by J. Hodges between February 2022 and April 2023. The compartment files are 10 s time histories derived from the instrument records, which are not in the repository. The `*_HGL.csv` files are reduced from the compartment files. The cone and NFPA 286 files are heat release rate curves, rounded to one decimal; the NFPA 286 curves appear to be digitized.

## Compartment tests: JH_FRA_compartment_NN.csv

The file number is not the test number of the report. It is the code used for the FDS input files (`fds/Validation/JH_FRA/FDS_Input_Files`): 0x is 1:4 scale, 1x is 1:2 and 2x is 1:1. The test numbers below come from the dataplot titles and the Validation Guide figure captions. They agree with the peak heat release rates in the Validation Guide test matrix.

| File | Test | Scale | Lining | Ventilation |
|---|---|---|---|---|
| `01` | 1 | 1:4 | non-combustible | door |
| `02` | 2 | 1:4 | non-combustible | door and window |
| `03` | 3 | 1:4 | plywood | door |
| `03A` | 3A | 1:4 | plywood, full lining configuration | door |
| `04` | 4 | 1:4 | FRP | door |
| `11` | 6 | 1:2 | non-combustible | door |
| `12` | 7 | 1:2 | non-combustible | door and window |
| `13` | 8 | 1:2 | plywood | door |
| `14` | 9 | 1:2 | FRP | door |
| `21` | 11 | 1:1 | non-combustible | door |
| `22` | 12 | 1:1 | non-combustible | door and window |
| `23` | 13 | 1:1 | plywood | door |
| `24` | 14 | 1:1 | FRP | door |

There are no files for Tests 5 and 10, the JP-5 pool fires.

The first row gives the column names and the second the units. `Time` (s) runs from 0 at 10 s intervals, to between 720 s and 1140 s. The columns are:

- `HFG_WALL`, `HFG_FLOOR`, `HFG_CEILING`, `HFG_BURNER`: heat flux (kW/m²).
- `HFG_TC_1` to `HFG_TC_4` (°C): only in files `22`, `23` and `24`. What these thermocouples measure is not documented.
- `TC_TREE_1_1` to `TC_TREE_1_6` and `TC_TREE_2_1` to `TC_TREE_2_6` (°C): two thermocouple trees, in the northeast and southeast corners (Validation Guide, HGL chapter). Thermocouple `_1` is the highest and `_6` the lowest. The heights are given by the layer-reduction inputs (see below) and by the FDS devices `NE-Corner-Temp-01`…`06` and `SE-Corner-Temp-01`…`06`. At full scale they are 2.0828, 1.6764, 1.5240, 1.3716, 1.2192 and 0.9144 m, and the 1:2 and 1:4 heights are scaled from these.
- `BDVP_DOOR_VEL_1` to `BDVP_DOOR_VEL_6` (m/s): bidirectional probes in the doorway, `_1` at the top (the dataplot legends run from "Higher" for `_1` to "Lower" for `_5`).
  - Sign: at the time of peak heat release rate, `_1` is negative and `_6` positive in every file except `24`. So outflow is negative (inferred).
  - `BDVP_WINDOW_VEL_1`, `BDVP_WINDOW_VEL_2` (m/s): only in the window tests `02`, `12` and `22`.
- `HRR` (kW).

Processing recorded in the git history:

- Feb 23, 2022: the first version of `01` had 47 channels at about 0.1 s intervals from −60 s to 920 s. Besides the present columns it held wall and ceiling thermocouples, doorway and window gas temperatures, smoke extinction (1/m) and CO₂, CO and soot mass fractions (g/g).
- Oct 11, 2022 ("Add JH FRA experimental data, NC and plywood"): `01` was replaced by a 10 s version, and `02`, `03`, `11`, `12`, `13`, `21`, `22` and `23` were added.
  - For `01`, the 10 s values are close to the means of the 0.1 s data over the preceding 10 s, but do not match exactly. The median difference is 0.03 °C for the tree thermocouples, with a maximum of 1.3 °C. The exact procedure is not recorded.
  - The door velocities changed sign relative to the February 2022 version.
- Apr 27, 2023 ("Updated JH_FRA datasets"): `03A`, `04`, `14` and `24` were added, and `21`, `22` and `23` revised. On the same day:
  - "Reduce size …": the files were cut to the present columns and rounded to 0.1.
  - "Fix velocity resolution": the velocities were restored to two decimals.
- Apr 28, 2023 ("Fix velocity directions"): the signs of the door velocities in `23` were reversed.
- Sep 25, 2025: the `²` and `°` in the units rows were replaced by plain ASCII ("remove Latin-1/CP1252 encoded characters").

Spot checks of the peak `HRR` against the Validation Guide test matrix (from the Hodges et al. report):

| Test (file) | File peak (kW) | Matrix (kW) |
|---|---|---|
| 3A (`03A`) | 245.8 | 246 |
| 13 (`23`) | 5541 | 5500 |
| 14 (`24`) | 4552 | 4500 |
| 3 (`03`) | 107.3 | 113 |
| 8 (`13`) | 451.2 | 466 |
| 9 (`14`) | 387.7 | 400 |
| 4 (`04`) | 82.6 | 87 |

For Test 4 the peak is taken before the end of the record; see Notes. For Test 1 the file gives 20.1 kW and 40.2 kW in the two burner stages, against the matrix values of 20 kW and 40 kW.

## Layer files: JH_FRA_compartment_NN_HGL.csv

`Time` (s), `Height` (m), `T_lower` (°C) and `T_upper` (°C), written with six decimals, at the times of the compartment file. They were computed from the tree thermocouples with the FDS layer-reduction method (the integral method of `fds/Utilities/Python/scripts/layer_height.py`). The two trees are averaged with equal weights at each height, as the Validation Guide states. The parameters are the same as in the `*_cat_HGL.input` files that reduce the FDS output in the `out` repository:

- the six tree heights listed above;
- a ceiling height of 0.6 m, 1.2 m and 2.4 m at 1:4, 1:2 and 1:1 scale.

`T_lower` is the mean of the two lowest thermocouples.

This was checked by repeating the reduction from the present compartment files for all 13 tests. Every value agrees within 0.001 °C and 0.001 m, except at t = 0. There the nearly uniform temperatures make the layer height ill-conditioned, and the differences reach 0.54 m in height and 0.04 °C in `T_upper`. With the full-scale compartment height of 2.44 m given in the Validation Guide (scaled for the smaller compartments), the maximum `T_upper` would be 3 °C to 6 °C higher, depending on the test.

The layer files were first added with the compartment files. On Apr 29, 2023, they were removed and added back recomputed ("Remove HGL files", "Add JH_FRA HGL files back"). `T_upper` and `Height` are plotted in the Validation Guide; the dataplot lines for files `04`, `14`, `23` and `24` are switched off.

## JH_FRA_compartment_01_line.csv

The Oct 11, 2022, version of Test 1 with all 47 channels, written in fixed-width columns with two decimals. The values are identical to that version of `JH_FRA_compartment_01.csv`, except that the door and window velocities have the opposite sign. The file was first added on Apr 4, 2022 ("Line output initial commit") as a copy of the 0.1 s data. Its purpose is not recorded, and no dataplot line uses it.

## Cone calorimeter: JH_FRA_materials_*_cone.csv

Heat release rate per unit area (kW/m²) against `Time` (s). Each column is named by the cone irradiance in kW/m². There is one header row and no units row. The units are those of the dataplot labels ("Exp (25 kW/m²)", axis "Heat Release Rate (kW/m²)").

The file names correspond to the seven materials in the Validation Guide table of the Luo et al. report (correspondence inferred from the names):

- `pvc_blend` (Sample 1)
- `cps_plywood_facesheet` (Sample 2, plywood composite)
- `cps_balsa_facesheet` (Sample 3, balsa composite)
- `acrylic` (Sample 4)
- `pc_blend` (Sample 5)
- `vinyl_ester_resin_frp` (Sample 6)
- `phenolic_resin_fiberglass_composite` (Sample 7)

`JH_FRA_materials_plywood_cone.csv` is bare plywood, at 9, 11, 13, 15, 20, 25, 50 and 75 kW/m². It is not one of the seven samples, and its source is not documented. The dataplot title for it is "Plywood 6.3 mm".

Time bases:

- 7.5 s: `acrylic`, `pc_blend`, `vinyl_ester_resin_frp`.
- 3.75 s, with times written to 0.1 s: `phenolic_resin_fiberglass_composite`, `pvc_blend`.
- 1 s: `cps_balsa_facesheet`, `cps_plywood_facesheet`.
- `plywood`: a 15 s grid with a few extra points.

The files were added on Apr 27, 2023, with up to ten significant digits. The same day they were put onto a 10 s grid and then restored ("Fix entries near end which were affected by averaging", "Fix resolution of time averaged files"). The present values are the original ones rounded to 0.1, at the original times; this was checked for all eight files. The units row of the plywood file was dropped in that process, and a file `cps_balsa_with_facesheet` was added and deleted. Whether each curve is a single test or an average of replicates is not recorded.

Identical copies of these eight files are in `exp/Scaling_Pyrolysis`. `FDS_validation_dataplot_inputs.csv` reads those copies, not the files here.

## NFPA 286 room-corner tests: JH_FRA_nfpa286_*.csv

`Time (sec)` and `HRR (kW)` for five materials: acrylic, CPS balsa, CPS plywood, phenolic resin fiberglass composite and vinyl ester resin FRP. There are no files for the PVC and PC blends. The Validation Guide states that NFPA 286 samples 1 and 5 are excluded because of material deformation and detachment. The files do not say whether the burner output is included.

Each file has 31 to 72 points at irregular intervals. In the version added on Apr 27, 2023, the times and values were given to six significant figures (e.g. 15.1184 s, 8.83714 kW). That suggests the curves were digitized from plots (inferred); the source figures are not recorded. On the same day the files were averaged onto a 10 s grid and then restored ("Fix times of nfpa 286 measurements after averaging"). The present values are the original ones rounded to 0.1 s and 0.1 kW. In the phenolic file the times are rounded to whole seconds, which leaves 373 s twice. The dataplot lines for these files are switched off.

## Notes

- The file numbers of the 1:2 and 1:1 scale compartment tests differ from the test numbers in the Hodges et al. report and the Validation Guide; for example, `JH_FRA_compartment_11` is Test 6, and Test 11 is `JH_FRA_compartment_21`.
- `JH_FRA_compartment_04.csv`: the `HRR` falls to about 2 kW by 920 s and then jumps to 335.3, 935.3 and 945.3 kW in the last three rows (930–950 s). These values are more than ten times the test's peak of 82.6 kW and are present since the file was added. The dataplot lines for Test 4 are switched off.
- `JH_FRA_compartment_24.csv`: at the time of peak heat release rate the door velocities have the opposite sign to all other tests (`BDVP_DOOR_VEL_1` = +10.14 m/s, `BDVP_DOOR_VEL_6` = −1.74 m/s). The same reversal in file `23` was corrected on Apr 28, 2023.
- `JH_FRA_compartment_01.csv` ends with a row that has no time and holds only the six door velocities. It appeared on Apr 27, 2023 ("Fix velocity resolution"). `JH_FRA_compartment_01_HGL.csv` correspondingly ends with a row of `NaN`.
- The Validation Guide omits the FRP-lined tests (Tests 4, 9 and 14) from validation, because the FRP in these tests was 3.5 mm thick and bench-scale data exist only for 7.0 mm. It models the 1:1 plywood test (Test 13) with 12.7 mm plywood, although the test plan gives 6.35 mm.
