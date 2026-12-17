# NIST Structure Separation Experiments: Burner Verification Tests

These data are associated with the following reports:

> A. Maranghides, S. Nazare, E. Link, K. Prasad, M. Hoehler, M. Bundy, S. Hawks, F. Bigelow, W. Mell, A. Bova, D. McNamara, T. Milac, D. Gorham, F. Hedayati, B. Raymer, F. Frievalt, and W. Walton. Structure Separation Experiments Phase 1 Preliminary Test Plan. NIST Technical Note 2161, National Institute of Standards and Technology, Gaithersburg, Maryland, May 2021.

> A. Maranghides, S. Nazare, E. Link, M. Hoehler, M. Bundy, F. Hedayati, D. Gorham, X. Monroy, M. Morrison, W. Mell, A. Bova, T. Milac, D. McNamara, S. Hawks, F. Bigelow, B. Raymer, F. Frievalt, and W. Walton. Structure Separation Experiments: Shed Burns without Wind. NIST Technical Note 2235, National Institute of Standards and Technology, Gaithersburg, Maryland, September 2022.

Neither report is in the FDS validation test reports folder on Google Drive. Nothing below was checked against them.

These are the heat flux verification tests of the structure separation project, as described in the FDS Validation Guide. The 8 MW NFRL natural gas calibration burner stood on a raised platform under the medium-scale hood in NFRL. Three heat flux gauge towers stood 2 m, 3 m, and 4 m from the burner center (1 m, 2 m, and 3 m from its edge). The files are instrument records. They were committed in August 2022 (commit "EXP: add NIST Structure Separation verification data"). The commit history does not record who supplied them or how they were extracted.

## Data files

- `GasBurner-4MW_Data.csv` and `GasBurner-4MWb_Data.csv` are tests with a maximum heat release rate of about 4 MW.
- `GasBurner-8MWb_Data.csv` is a test with a maximum of about 8 MW.

The first row holds the units and the second row the column names, the reverse of most files in this repository. Each file ends with an empty row containing only a comma.

- `time` (s) has a 1 s interval, from 0 s to 1600 s (1400 s for `4MWb`). The time origin is not documented.
- `time10` (s) is `time` divided by 10. It is not in the `4MWb` file. It is a derived column that matches the FDS inputs, in which the burner ramp is compressed in time by a factor of 10 (FDS Validation Guide). The validation plots use `time10`.
- `HRR` is the calorimetry heat release rate and `HRR_burner` the heat release rate of the burner (kW).
- `HF1` to `HF6` are gauge heat fluxes (kW/m²). The Validation Guide figure captions place them as follows:
  - `HF1`, `HF3`, and `HF5` are at burner level (1 m above the floor), 2 m, 3 m, and 4 m from the burner center.
  - `HF2`, `HF4`, and `HF6` are 2 m higher (3 m above the floor), at the same distances.
  - An fds commit of August 30, 2022, records that, per Matt Hoehler of NIST, the gauges measure total, not radiant, heat flux.
- `TCAmb` is the ambient temperature (°C).

## Notes

- `GasBurner-4MWb_Data.csv` is not used in the validation plots.
- Peak values: `HRR` 4440 kW and `HRR_burner` 4165 kW in `4MW`, 4044 kW and 3902 kW in `4MWb`, and 8104 kW and 7946 kW in `8MWb`.
- `HRR_burner` reads 170 kW to 270 kW at *t* = 0 in the two 4 MW files, while `HRR` is near zero.
- The burner was run in steps. In `GasBurner-4MW_Data.csv`, the 100 s means of `HRR_burner` sit at about 210 kW, 394 kW, 1031 kW, 2051 kW, and 3950 kW to 4045 kW, and the burner is off after about 1400 s. The step values match the burner ramp in the FDS input `SSE_Verification_4MW.fds`, whose times are the experimental times divided by 10.
