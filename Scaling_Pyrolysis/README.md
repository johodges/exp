# Scaling Pyrolysis (SPyro) Validation Data

These files are the measured cone calorimeter curves that the SPyro validation cases in `fds/Validation/Scaling_Pyrolysis` are compared against. The model and the data sets are described in:

> J.L. Hodges, B.Y. Lattimer, A. Kapahi, and J.E. Floyd. An Engineering Model for the Pyrolysis of Materials. Fire Safety Journal, 141:103980, 2023. doi:10.1016/j.firesaf.2023.103980

The folder brings together six sources. The original measurements are cited in the sections below.

None of the files here is a raw measurement. Most are averages of replicate tests computed by J. Hodges's scripts. Some are copies of other folders in `exp`. A few are of undocumented origin.

## How the folder was built

The files were copied here by `fds/Validation/Scaling_Pyrolysis/FDS_Input_Files/Build_Input_Files/generate_scaling_pyrolysis_cases.py`.

1. The script clones J. Hodges's public repository `github.com/johodges/materials` and runs its `scripts/initialize.py`. That runs, in order: `fsri_collect_thermophysical_properties.py`, `fsri_collect_cone_data.py`, `process_fsri_database.py`, `process_faa_data.py`, `process_fpl_data.py`, and `process_rise_database.py`.
2. Unless `--donotcopy` is given, it copies the CSV files from these materials-repository folders: `data/aalto_materials`, `data/faa_materials`, `data/fpl_materials_processed`, `data/fsri_materials_processed/scaling_pyrolysis`, `data/jh_materials`, and `data/rise_materials_processed`.

History in this repository:

- `e6f98beea` (June 13, 2023): a first set of 293 files with different names. They were removed in `44177c703` (February 6, 2024).
- February 2024 (`bbf7a5431`, `d92d54aba`, `26805a1e7`, `ae452cd30`, `5377b7aaf`, `7c9fb9843`, `48ee8078f`): the present sets were added.
- `703dac8a6` (February 17, 2024): an update, mostly renaming RISE files.
- `9dfb9c017` (January 6, 2025, J. Floyd): `FSRI_Feather_Pillow_Feathers-25.csv` replaced (see Notes).

The fds validation has used this folder since fds commit `85ce019ff0` (February 19, 2024). Before that, it read `../FSRI_Materials`, `../FPL_Materials`, `../RISE_Materials`, `../JH_NIJ`, `../JH_FRA`, `../Aalto_Woods`, and `../FAA_Polymers`.

490 data files, by prefix:

| Prefix | Files | Content |
|---|---|---|
| `AALTO_` | 6 | Pine and spruce, flaming, 25/35/50 kW/m² |
| `FAA_` | 8 | HDPE, HIPS, PMMA, PBT, PBT-GF, PC, PEEK, PVC |
| `FPL_` | 31 | Eight FPL wood products, 20/35/50/65 kW/m² |
| `FSRI_` | 225 | 75 FSRI materials, 25/50/75 kW/m² |
| `JH_` | 15 | 8 JH/FRA and 7 JH/NIJ materials |
| `RISE_` | 205 | 64 RISE material/thickness combinations, 15 to 75 kW/m² |

Unless stated otherwise, the files have the columns `Time` (s) and `HRRPUA` (kW/m²), where HRRPUA is the heat release rate per unit area. *t* = 0 is the start of the test, and the curve is zero up to the ignition time.

## AALTO

`AALTO_{pine,spruce}_flaming_{25,35,50}kW.csv` are identical to `../Aalto_Woods/{pine,spruce}_flaming_*kW.csv` with the units row removed. The source is A. Rinta-Paavola, D. Sukhomlinov, and S. Hostikka, Fire Technology 59(5):2751–2786, 2023. See `../Aalto_Woods`.

## FAA

All values are in kW/m². In the multi-curve files, the column names are `Time_<thickness mm>_<heat flux kW/m²>` and `HRR_<thickness>_<flux>`.

- `FAA_pc.csv` and `FAA_pvc.csv` are identical to `../FAA_Polymers/PC.csv` and `PVC.csv`.
- `FAA_peek.csv` combines `../FAA_Polymers/PEEK_50.csv`, `PEEK_70.csv`, and `PEEK_90.csv` (columns `Time_4_50` etc.), with identical values.
- `FAA_pbt.csv` and `FAA_pbtgf.csv` are `../FAA_Polymers/PBT_35/50/70.csv` and `PBTGF_35/50/70.csv`. Those files hold cone mass loss rates. Here each rate is multiplied by 19 500 kJ/kg (a heat of combustion of 19.5 MJ/kg) to give HRRPUA. I verified this to 1e-13.
- `FAA_hdpe.csv`, `FAA_hips.csv`, and `FAA_pmma.csv` hold cone HRRPUA for 3, 8, and 27 mm samples.
  - The columns are `_3_25`, `_8_24`, `_27_23`, `_3_50`, `_8_49`, `_27_46`, `_3_75`, `_8_73`, and `_27_69`. These are the heat fluxes recorded for each thickness.
  - The time points are irregular (for example 8.7, 18.6, 31.4 s), which suggests the curves were digitized from plots.
  - They were added to the materials repository in commit `357ad42d` ("add faa materials csvs", February 6, 2024). Their origin is not documented.
  - The Validation Guide's FAA property table cites Stoliarov et al. (Combustion and Flame 156, 2009) and Stoliarov et al. (Fire and Materials, 2012) for these materials, and gives the thicknesses as 3.2, 8.1, and 27.0 mm.

## FPL

`FPL_<material>-<HF>.csv` are identical (to 1e-13) to the first version of `../FPL_Materials` (exp commit `4c5756d77`, May 2023). They were produced by the materials repository's `process_fpl_data.py`. The source is the US Forest Products Laboratory cone calorimeter data set. `../FPL_Materials/README.md` describes the processing and a spot check.

They are not the same as the current `../FPL_Materials` files, which were reprocessed in June 2023. Those have ignition times 16.5 s to 33 s later.

## FSRI

The source is the FSRI Materials and Products Database:

> M. McKinnon, C. Weinschenk, N. Dow, M. DiDomizio, and D. Madrzykowski. Materials and Products Database (Version 1.0.0). Fire Safety Research Institute, UL Research Institutes, 2023.

The raw files come from FSRI's GitHub repository. The materials repository includes it as a submodule, J. Hodges's fork of `ulfsri/fsri_materials_database`. In January 2024 the submodule was pinned at FSRI commit `e7251cf8` (December 14, 2023).

`FSRI_<Material>-<HF>.csv` were produced in two steps.

1. `fsri_collect_cone_data.py` computes HRRPUA for every test from its Scan and Scalar files.
   - It uses the same oxygen-consumption formula as FSRI's scripts: O₂ only, 13.1 MJ/kg O₂, and a factor of 1.10.
   - The area is 0.01 m², or the area given in a `Dimensions:` comment, or 0.008836 m² if the pre-test comment contains `frame`.
   - It sets the HRRPUA to 0 before the Scalar `TIME TO IGN`, and sets negative values and NaN to 0.
2. `process_fsri_database.py` (the February 2024 version) averages the tests for 25, 50, and 75 kW/m² only.
   - It interpolates each test onto a 0.25 s grid and applies a 41-point (10 s) moving average.
   - It sets the ignition time of each test to the time at which the cumulative energy reaches 0.01 % of the total. *t*<sub>ign</sub> is the median.
   - It shifts each test to its own ignition time and takes the plain mean.
   - It resamples with a step that starts at 15 s and is reduced by 10 % at a time until the energy is within 0.001 %, or the step reaches 1 s.
   - It prepends (0, 0) and (0.9 *t*<sub>ign</sub>, 0). HRRPUA is not rounded.

**Spot check.** These steps were applied to the FSRI PMMA 50 kW/m² tests (R1 to R3, August 26, 2021).
- The replicate ignition times are 27.25, 28.5, and 27.75 s, so *t*<sub>ign</sub> = 27.75 s, which matches the file.
- The mean peak is 1251.1 kW/m², against 1250.7 kW/m² in the file.

These files are not the same as `../FSRI_Materials`, which were produced by a different script in June 2023. The differences:
- This folder covers 75 materials, including ABS, HIPS, Particleboard, Plywood, and Excelsior. It has no 15, 35, or 100 kW/m² files.
- No replicates are excluded.
- The ignition criterion differs. For example, PMMA at 50 kW/m² has *t*<sub>ign</sub> = 27.75 s here and 37.21 s there.

## JH

- `JH_FRA_materials_<material>_cone.csv` (8 files) are identical to `../JH_FRA`.
- `JH_NIJ_materials_<material>_cone.csv` (7 files) are identical to `../JH_NIJ`.
- Columns: `Time` (s) and one HRRPUA column (kW/m²) per heat flux, named by the flux (for example `25,50,70` or `35,50,75`).
- See the README files in those folders.

## RISE

`RISE_<material>-<thickness>mm-<HF>.csv` were produced by the materials repository's `process_rise_database.py` from RISE Fire Database exports (RISE Research Institutes of Sweden). That script and a spot check are described in `../RISE_Materials/README.md`.

- The material names are lower case. If a name is longer than 40 characters, its longest word is shortened one letter at a time until it fits, which gives names such as `RISE_plast_faced_steel_sheet_miner_wool--25.csv`.
- Both columns are rounded to 0.1.
- 149 of these files are byte-identical to files in `../RISE_Materials`, under different names.

## Notes

- **`JH_NIJ_materials_whiteSpruce_cone.csv` has a time-base error.** From 1990 s on, the 25 and 50 kW/m² curves are compressed in time by a factor of 2/3. The 25 kW/m² test ends at 2690 s instead of 3060 s. Details are in `../JH_NIJ/README.md`.
- **Area of some FSRI tests.** If an FSRI pre-test comment contains the word `frame`, the HRRPUA is normalized by 0.008836 m², even when the comment says the opposite. For example, the PMMA 50 kW/m² tests read "no retainer frame or grid". This makes `FSRI_PMMA-50.csv` about 13 % higher than with 0.01 m². The rule comes from FSRI's own scripts. Other materials were not checked.
- **RISE ignition time.** *t*<sub>ign</sub> is the reported `tig` of the last replicate read, not the mean of the replicates as the code means to compute.
- **RISE exclusions.** `process_rise_database.py` has a list of seven material/thickness names to exclude. The names are written with capitals, but the material names are lower-cased before the comparison. Only `polyester_fabric-00mm` is actually excluded. Files for the other six, such as `RISE_fr_particle_board-12mm-*.csv` and `RISE_carpet_glue_aluminu_plate_2_mm-05mm-*.csv`, are present, and some of them are used in the validation.
- **FPL plywood (FRT Douglas fir) at 20 kW/m².** The ignition time in `FPL_plywood_douglas_fir_frt_12mm-20.csv` is 6 s. It was triggered by pre-ignition noise of about 0.5 kW/m², but the HRRPUA does not exceed 5 kW/m² until about 396 s.
- **Feather pillow.** J. Floyd replaced `FSRI_Feather_Pillow_Feathers-25.csv` in commit `9dfb9c017` ("Fix pillow data").
  - The earlier file averaged four FSRI replicates. Only R1 burned: it has a peak of 235 kW/m², while R2 to R4 have peaks below 10 kW/m² and `TIME TO IGN` = 0. The average had a peak of 58 kW/m².
  - The replacement runs from 0 to 50 s at a 0.25 s step, with a peak of 208.6 kW/m² at 19.5 s. It has no ignition delay: the HRRPUA is already above zero at 0.25 s. It has CRLF line endings and 12 trailing rows with empty values.
  - It resembles R1 shifted earlier by about 15 s, but it does not reproduce R1 exactly. Its origin is not documented.
- **Unused files.** 69 of the 490 data files are not referenced by `fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`. They include:
  - FSRI: Fiberglass_Insulation_R13_Paper_Faced, Fiberglass_Insulation_R30, House_Wrap, Mineral_Wool_Insulation, Window_Screen, Gypsum_Wallboard-25, and one PC file.
  - RISE: all `RISE_pvc_*`, `RISE_rppvc_xlpe-*`, `RISE_zhpolyolefin_xlpe-13mm`, `RISE_polyolefin_pa-02mm`, `RISE_plast_faced_steel_sheet_miner_wool--*`, `RISE_mineral_wool_faced_combust_face-30m-*`, and `RISE_fabric_vandaliz_protected_foam-42mm-*` files.
  - fds commit `f5f9c179bc` (J. Floyd, January 2025) removed some of these from the validation as "non-burning items".
- `generate_scaling_pyrolysis_cases.py` lists file-name endings to skip when copying (`-29mm-15.csv` to `-29mm-75.csv`). The test compares the function `os.path.basename`, which is never called, with that list, so nothing is skipped. No `-29mm-` files are present here.
