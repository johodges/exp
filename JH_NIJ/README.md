# Jensen Hughes / NIJ Material Property Tests: Cone Calorimeter Data

These data are taken from the following report:

> B.Y. Lattimer. Determination of Material Property Input Data for Fire Modeling. DOJ-255666, U.S. Department of Justice, Washington, DC, November 2020. https://www.ojp.gov/pdffiles1/nij/grants/255666.pdf

Jensen Hughes ran these tests under NIJ grant 2016-DN-BX-0185. Seven materials were tested: black PMMA, fiberglass reinforced plastic (FRP), MDF, white pine, white spruce, cardboard, and OSB. According to the report, each material had TGA tests at three heating rates and cone calorimeter tests at three exposures. The cone tests at 25 and 70 kW/m² were used to estimate properties, and the test at 50 kW/m² was used for validation. The report is a short summary. It shows cone data only as plots of the 50 kW/m² tests against simulations (its Figures 2 and 3), and it gives no tabulated cone data.

The files here hold cone calorimeter heat release rate curves. They are not the raw instrument records. The time base was resampled in the repository, and one file was resampled incorrectly (see Notes).

## Cone calorimeter HRRPUA (`JH_NIJ_materials_<material>_cone.csv`)

- Materials in the file names: `BlackPMMA`, `cardboard`, `frp`, `mdf`, `osb`, `whitePine`, `whiteSpruce`.
- Columns: `Time` (s), and `25`, `50`, `70`, the heat release rate per unit area (kW/m²) at cone heat fluxes of 25, 50, and 70 kW/m². All three columns share one time column, so *t* = 0 is the start of each test.
- Time step: 7.5 s, except `cardboard` (0.9375 s, with times rounded to 0.1 s) and `whiteSpruce` (10 s).
- After a test ends, its column holds 0.
- The repository does not record how the curves were produced from the cone records. This includes whether each column is a single test or an average of replicates, and why the step is 7.5 s. The report describes one test at each exposure.

### History in this repository

- `aa367b3b2` (April 27, 2023), "Add JH_NIJ material data": the original files. They have a 7.5 s step (0.9375 s for cardboard), full precision, and empty values after each test ends.
- `a6130c5d5`, "Reduce size of JH_FRA and JH_NIJ experiment data": all files were resampled to a 10 s step.
- `51af06311`, "Fix entries near end which were affected by averaging": the values after each test ended were changed.
- `a3f928865`, "Fix resolution of time averaged files": BlackPMMA, FRP, MDF, OSB, and white pine were returned to the original 7.5 s step, with HRRPUA rounded to 0.1 kW/m².
- The current cardboard file is the original with times rounded to 0.1 s and HRRPUA rounded to 0.1 kW/m².
- White spruce was not restored. It keeps the 10 s version, with two decimals.
- `878e3e9a4` (April 28, 2023): FRP, MDF, and OSB were renamed to lower case.

## Notes

- **`JH_NIJ_materials_whiteSpruce_cone.csv` has a time-base error** after 1990 s, in the 25 and 50 kW/m² columns.
  - Up to 1980 s, each 10 s value is the mean of the original 7.5 s samples within ±5 s.
  - From 1990 s on, the row at 1990 + 10*k* s holds the original sample at 1995 + 15*k* s. This holds for all 71 rows. Every second original sample has been placed on a 10 s grid, so this part of the curve is compressed in time by a factor of 2/3.
  - In the original file, the 25 kW/m² test runs to 3060 s; here it ends at 2690 s. The 50 kW/m² test runs to 2250 s in the original and ends at about 2150 s here.
  - The 70 kW/m² test ended at 1972.5 s and is not affected.
  - The original values are in commit `aa367b3b2`. The same file is copied to `../Scaling_Pyrolysis/JH_NIJ_materials_whiteSpruce_cone.csv`, which the SPyro validation cases use.
- The FDS Validation Guide (section "JH/NIJ Materials") describes the test program: TGA at three heating rates, cone calorimeter tests at three exposures to ASTM E1354, and MCC tests at four oxygen concentrations to ASTM D7309-13. Its table of SPyro properties lists the thicknesses, for example 37.2 mm for white spruce and 9.2 mm for black PMMA. Those property values were not checked against the report.
- The files in this folder are identical to `../Scaling_Pyrolysis/JH_NIJ_materials_*_cone.csv`. The 2023 SPyro case list in fds (`scaling_pyrolysis_cone_cases.csv`, removed in February 2024) read this folder. The current validation reads the copies in `../Scaling_Pyrolysis`.
