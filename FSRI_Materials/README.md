# FSRI Materials and Products Database: Cone Calorimeter Data

These data are derived from the following database:

> M. McKinnon, C. Weinschenk, N. Dow, M. DiDomizio, and D. Madrzykowski. Materials and Products Database (Version 1.0.0). Fire Safety Research Institute, UL Research Institutes, Columbia, Maryland, 2023. Grant No. 2019-DU-BX-0018.

The test methods are described in the database User Guide and Technical Reference Guide (McKinnon, Weinschenk, and Madrzykowski, FSRI, 2023, doi:10.54206/102376/rnnp3809). The raw data are in the FSRI GitHub repository `ulfsri/fsri_materials_database`, folder `01_Data/<Material>/Cone/`.

None of the CSV files here is a measurement. Each `FSRI_<Material>-<HF>.csv` file is the mean heat release rate per unit area (HRRPUA) of the replicate cone calorimeter tests of one material at one heat flux, computed from the raw cone records by `process_fsri_database.py`, which is in this folder. `fsri_spec_file.csv` is a table of material properties written by the same script.

## Files

- `FSRI_<Material>-<HF>.csv`: 167 files for 54 materials. `<HF>` is the heat flux of the cone heater (kW/m²), taken from the `HEAT FLUX` entry of each test's Scalar file. Most materials have 25, 50, and 75 kW/m². The exceptions are `PMMA-15`, `Cotton_Raw` (25, 35, 75), `EPDM_Membrane-35`, `Overstuffed_Chair_Assembly-35`, `Rubber_Band` (25, 35, 50, 75, 100), and `High_Temperature_SCBA_Facepiece` (50, 75, 100). The PMMA 15 kW/m² tests were run without the spark igniter (`HF15-noSpark` in the raw file names).
- Columns: `Time` (s) and `HRRPUA` (kW/m², rounded to 0.1 kW/m²). *t* = 0 is the start of the cone record. The first two rows are (0, 0) and (0.98 *t*<sub>ign</sub>, 0). The averaged curve starts at *t*<sub>ign</sub> and has a uniform time step, which differs from file to file.
- `fsri_spec_file.csv`: one row per material (54 rows), described below.
- `process_fsri_database.py`: the processing script.

## Processing (`process_fsri_database.py`)

According to its header comment, the script runs on a clone of `ulfsri/fsri_materials_database` placed next to `fds` and `exp`, after FSRI's `02_Scripts/Utilities/collect_thermophysical_properties.py` has been run. The commit of the FSRI database that was used is not recorded.

The inputs for each test are the Scan file `<Material>_Cone_HF<HF>Scan_<date>_R<n>.csv`, which is the instrument record at a 0.25 s scan interval, and the matching Scalar file, which holds the test metadata (`HEAT FLUX`, `SPECIMEN MASS`, `C FACTOR`, `SCAN TIME`, `TIME TO IGN`, `PRE TEST CMT`). The thermal properties come from `<Material>_Ignition_Temp_Properties.csv`, which FSRI's script writes.

1. **Materials.** The script uses every material folder that contains cone data, except a hard-coded ignore list: Cotton_Sheet, Face_Shield, Overstuffed_Chair_Polyester_Fabric, Fiberglass_Insulation_R13_Paper_Faced, Fiberglass_Insulation_R30, Fiberglass_Insulation_R30_Paper_Faced, Hemp_Sheet, House_Wrap, Mineral_Wool_Insulation, and Window_Screen.
2. **Excluded replicates.** The script drops some tests. The reasons are recorded only as comments in the script:
   - HDPE: R4 to R6. R5 and R6 used a 60 mm spacing, unlike R1 to R4, and R4 warped and touched the spark igniter.
   - EPDM_Membrane: only R3 to R5 are kept at 25 kW/m², and R4 is dropped at 50 and 75 kW/m². No reason is given.
   - Nylon: R4 at 25 kW/m², which used a retaining frame.
   - PET: R4 and R5 at 25 kW/m², which used a 60 mm spacing.
   - Polyisocyanurate_Foam_Board: R1, which had the foil left on the sample. The foil was removed in R2 to R4.
   - Vinyl_Tile: R4, which had different test conditions from R1 to R3.
3. **Heat release rate.** A code comment says the calculation is copied from FSRI's processing scripts. The script uses oxygen consumption based on the O₂ reading only:
   - Exhaust mass flow: *ṁ*<sub>e</sub> = *C* √(Δ*p* / *T*<sub>e</sub>). *C* is the `C FACTOR`, Δ*p* is `Exh Press`, and *T*<sub>e</sub> is `Stack TC` + 273.15.
   - Oxygen depletion factor: ODF = (*X*⁰ − *X*) / (1.105 − 1.5 *X*). *X* is the `O2 Meter` reading divided by 100, and *X*⁰ is its value in the `Baseline` row of the record.
   - Heat release rate: *Q̇* = 1.10 × 13 100 kJ/kg × *ṁ*<sub>e</sub> × ODF.

   A CO/CO₂-corrected HRR is also computed but is not used. The script does not shift the analyzer signals in time.
4. **Exposed area.** HRRPUA = *Q̇* / *A*. *A* is 0.01 m² by default.
   - If the pre-test comment contains `Dimensions:`, *A* is the product of the first two numbers that follow it (mm²), and the third number is taken as the thickness (mm).
   - If the comment contains the word `frame`, or the file name contains `-Frame`, *A* is 0.008836 m².
5. **Ignition time of each replicate.** For each heat flux, each replicate is interpolated onto a 0.1 s grid, and negative values are set to 0.
   - A 101-point (10.1 s) moving average is computed. It is used only for the next two steps.
   - Where the moving average is below 10 kW/m², the HRRPUA is set to 0.
   - The ignition time of the replicate is the time at which the cumulative energy of the moving average reaches 1 % of its total.
   - Hard-coded per-material changes to these settings are listed in the table below.
6. **Averaging.** Each replicate is shifted so that its ignition time is at *t* = 0. The curves are then averaged with `nanmean`, so after the shorter tests end, the mean is taken over the tests that remain. The mean is smoothed with a moving average of 31 to 101 points (3.1 s to 10.1 s), with the width depending on the test duration. *t*<sub>ign</sub> is the median of the replicate ignition times.
7. **Output.** The mean curve is resampled at a uniform step.
   - The step starts at 15 s and is reduced by 10 % at a time until the integrated energy is within 0.1 % and the peak is within 1 % of the 0.1 s curve. The step is never reduced below 0.1 s.
   - The resampled curve is shifted by *t*<sub>ign</sub>, and the points (0, 0) and (0.98 *t*<sub>ign</sub>, 0) are added in front.
   - Negative values are set to 0, and HRRPUA is rounded to 0.1 kW/m².

Per-material settings hard-coded in step 5 (defaults: energy threshold 1 %, cut-off 10 kW/m², no truncation):

| Material | Heat flux (kW/m²) | Change |
|---|---|---|
| Luan_Panel | all | energy threshold 0.5 % |
| Overstuffed_Chair_Polyester_Batting | 25 / 50 / 75 | energy threshold 3 % / 3 % / 2 %; cut-off 50 kW/m² at 25 |
| Lightweight_Gypsum_Wallboard | 25 | energy threshold 5 % |
| MDF | 50 | HRRPUA set to 0 after 1000 s |
| Nylon_Carpet_High_Pile | 25 | energy threshold 8 % |
| PETG | 25 | energy threshold 2 % |
| Pine_Siding | 75 | HRRPUA set to 0 after 700 s |
| PlasticB | 25 / others | energy threshold 1.1 % / 0.1 % |
| Plastic_Laminate_Countertop | 25 | energy threshold 2 % |
| Polyester_Bed_Skirt | 25 | energy threshold 2 % |
| PVC, Roof_Felt, Vinyl_Siding | 25 | cut-off 20 kW/m² |

## `fsri_spec_file.csv`

This is the specification table that the 2023 version of the FDS case generator read (see Notes).

- `Density` (kg/m³), `Conductivity` (W/(m·K)), and `SpecificHeat` (kJ/(kg·K)) come from `<Material>_Ignition_Temp_Properties.csv`. The heat capacity there is in J/(kg·K) and is divided by 1000. If that file is missing, the script uses *k* = 0.2 W/(m·K), *c* = 1.0 kJ/(kg·K), and the mean density of the cone specimens.
- `Emissivity` is set to 1. This value is assumed, not measured.
- `Thickness` (m) is the median over heat fluxes of the median specimen thickness. The specimen thickness comes from the `Dimensions:` comment, or else is calculated as mass / (density × area).
- `ReferenceExposure` is 50 kW/m², or the available heat flux closest to it. `IgnitionTemperature` is the keyword `Calculate`. The remaining columns are file paths and column names.

The script writes `fsri_spec_file.csv` in the directory it is run from, and the data files to `../../exp/FSRI_Materials/` relative to that directory.

## Notes

- The files were added on May 13, 2023 (commits `7420f7e20` and `3f4f6dcc1`, the second reducing the precision). They were regenerated with the present script on June 1, 2023 (`9c9fb5387`, "Update FSRI_Materials process with improved data processing").
- **Spot check.** `FSRI_PMMA-50.csv` was recomputed from the three FSRI Scan and Scalar files (R1 to R3, August 26, 2021) by following steps 3 to 6.
  - Ignition time: the replicate ignition times are 37.0 s, 38.0 s, and 37.2 s. Their median, 37.21 s, matches the file.
  - Peak: the smoothed mean has a peak of 1257 kW/m², against 1252.1 kW/m² in the file after resampling.
  - The Scalar files report `TIME TO IGN` = 30 s to 30.75 s. The ignition time in these files is the later, energy-based time from step 5.
- **Area of the PMMA tests.** The pre-test comment of these PMMA tests is "no retainer frame or grid". It contains the word `frame`, so step 4 normalizes them by 0.008836 m², not 0.01 m². HRRPUA is therefore 13 % higher than with a 0.01 m² area: the peak would be about 1111 kW/m². The same rule is in FSRI's own processing script, and in the script that produced the copies in `../Scaling_Pyrolysis`. Other materials with similar comments were not checked.
- The FDS Validation Guide (section "FSRI/NIJ Materials") gives 134 materials in the database, with multi-flux cone data for 54 of them. That count matches this folder.
- **Current use.** The 2023 version of `generate_scaling_pyrolysis_cases.py` (fds commit `988ad57cf4`, `scaling_pyrolysis_cone_cases.csv`) read these files.
  - Since fds commit `85ce019ff0` (February 2024), the validation reads `../Scaling_Pyrolysis/FSRI_*.csv` instead.
  - Those files were produced from the same database by a different script, so they differ from the files here. That script covers 75 materials at 25, 50, and 75 kW/m² only, excludes no replicates, and uses a different ignition criterion. For PMMA at 50 kW/m², the ignition time there is 27.75 s, against 37.21 s here. See `../Scaling_Pyrolysis/README.md`.
