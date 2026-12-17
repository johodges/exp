# USFS Deep Fuel Beds Experiments

This directory contains experimental parameters, for  a python script in the fds repository to build fds input files.

The experiments are not described or cited in the FDS Validation Guide or in the FDS bibliography. The origin of the values in this folder is not documented. The repositories record only the history of the files (see below). The input-file generator `build_input_files.py` says it is based on a MATLAB script of the same purpose by Ruddy Mell.

`exp_params.csv` holds one row per burn. The three `DFB_*_data.csv` files are derived from it.

## Mass Producing Input Files from a Template

The python script `build_input_files.py` reads `exp_params.csv`, wich contains the paramaters for the 108 experamental burns and converts them into paramaters to be inserted into `Template.fds`, making the file `paramfile.csv`. `build_input_files.py` then calls `swaps.py` from the fds Utilties directory, wich uses `Template.fds` and `paramfile.csv` to generate the fds input files and then moves these files up one level to FDS_Input_Files.

`build_input_files.py` is run from the fds repository, in `FDS_Input_Files/Build_Input_Files/`

## Burn parameters: `exp_params.csv`

The file has 110 rows, one for each burn number from 28 to 140 (some numbers are absent). The units are those used by `build_input_files.py` when it converts the values:

- `RUN_NO`: row number, 1 to 110.
- `BURN_NO`: burn number.
- `SPACING` (in): spacing between the fuel rods along the bed.
- `SLOPE` (°): slope of the bed.
- `DEPTH` (in): depth of the fuel bed.
- `MOISTURE_CONTENT` (%): fuel moisture content.
- `DX1`, `DX2`: not measurements. These are model resolution parameters. `build_input_files.py` uses `DX1` for the fuel platform spacing and `DX2` for the mesh dimensions. They are 0.10 and 30 in every row.
- `TMPA` (°F): ambient temperature, converted to °C for the input files.
- `HUMIDITY` (%): ambient relative humidity.
- `SPREAD`: 1 if the fire spread, 0 if it did not.
- `BURN_PERCENT` (%): called the "spread percentage" in `build_input_files.py`. The plot script labels it "Measured Fuel Consumption".

History: the file was created in the fds repository on June 14, 2022, as `Validation/Deep_Fuel_Beds/FDS_Input_Files/experiments.csv` (fds commit `28ebc85d2a`) without a header row. The header was added and the file renamed `exp_params.csv` the same day. It was moved to this repository on August 4, 2022 (`df8628f67`).

At plot time, `fds/Utilities/Python/scripts/USFS_Deep_Fuel_Beds.py` compares `BURN_PERCENT` with the fraction of the fuel energy released in each FDS simulation. The script multiplies `SPACING` and `DEPTH` by 2.5 only to build the case names.

## Effective spacing and depth: `DFB_goodburn_data.csv`, `DFB_margburn_data.csv`, `DFB_noburn_data.csv`

Columns: `BurnNumber`, `Eff_Spacing` (cm) and `Eff_Depth` (cm). Together the three files list all 110 burns of `exp_params.csv`, each burn once. The values are calculated from `exp_params.csv`, not measured. For every burn, to within 5×10⁻⁵ cm:

- `Eff_Spacing` = 2.54 × `SPACING` × cos(`SLOPE`), the horizontal spacing of the rods;
- `Eff_Depth` = 2.54 × (`DEPTH` + `SPACING` × sin(`SLOPE`)).

The relation was found by comparing the files. It is not documented.

The three files group the burns by outcome:

- `goodburn`: the 51 burns with `SPREAD` = 1. All have `BURN_PERCENT` = 100.
- `margburn`: 31 burns with `SPREAD` = 0 and `BURN_PERCENT` from 0 to 91.
- `noburn`: 28 burns with `SPREAD` = 0 and `BURN_PERCENT` = 0, except burn 53 (42 %).

The rule that separates marginal burns from burns without spread is not documented. `BURN_PERCENT` alone does not decide it: burns 103 and 104 are marginal with 0 %, and burn 53 is a no-burn with 42 %. The files were added on June 27, 2022 (`c758e0490`, "Validation: USFS Deep Fuel Beds, added exp csv files"). No script in the fds repository reads them.

## Notes

- Burn 131 has `MOISTURE_CONTENT` = 57. Every other burn is between 7.1 % and 20 %. The value has not been checked against a source.
