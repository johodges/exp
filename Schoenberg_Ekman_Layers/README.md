# Schoenberg Ekman Layers

The directories in this folder contain data from

Pontus von Schoenberg. Development of a Large-Eddy Simulation code for
atmospheric boundary layer. Swedish Defence Research Agency,
FOI-R--1533--SE, December, 2004.

The numbers prepending the filenames represent the figure numbers in the report.

The report is not in the FDS validation test reports folder on Google Drive.

These data are not measurements. They are results of large-eddy simulations of neutral, stable and unstable atmospheric Ekman (boundary) layers, digitized from the figures of the report. The FDS Verification Guide (section on the Ekman layers) compares FDS with "the simulation results of Schoenberg". The files were added by R. McDermott on Feb 14, 2019 ("EXP: add Schoenberg data").

## Folders and files

Each file holds one curve of one figure. The file name is the figure number followed by the curve label in the figure legend; the column headers repeat the axis label and the curve label. Labels include `FOAM`, `Andren95`, `Andren_Moeng`, `Mason_Brown_bsct` and `Mason_Brown_nbsct`, `Nieuwstadt`, `Schumann_Graf`, `theoretical value`, and `SGS part`, `resolved part` and `total` for the sub-grid, resolved and total contributions to a second moment.

- `NeutralCase`: Figures 4.1 to 4.4. Mean wind components U and V, horizontal wind speed and wind direction versus height z (m/s, degrees, m) (4.1); the non-dimensional wind shear φ_m (4.2), velocity variances u², v², w² (4.3) and momentum fluxes uw, vw (4.4), normalized by u*² and plotted against zf/u*.
- `UnstableCase`: Figures 4.5 to 4.9. Wind components, speed and direction (4.5); potential temperature θ (K) and three curves headed `?w/?w0` (θw/θw₀) labeled U wind, V wind and horizontal wind (4.6); φ_m (4.7); momentum fluxes (4.8) and velocity variances (4.9), each as SGS, resolved and total contributions, versus z (m).
- `StableCase`: Figures 4.10 to 4.15. Wind components, speed and direction (4.10); φ_m and potential temperature (4.11); eddy viscosity K_m/(u* h) (4.12); `N` (4.13); velocity variances (4.14) and fluxes headed `t/u*2` (4.15), versus z/h.
- `RefinedNeutralCase`: Figures 4.16 to 4.19. Normalized flux profiles (4.16), and variances, uw flux and φ_m at grid resolutions labeled 40³, 60³ and 80³ (4.17 to 4.19).

A second header row with units is present in the files of Figures 4.1, 4.5 to 4.9 and 4.10 and in `StableCase/4.11_potential_temperature.csv`; in the files of Figures 4.6 (heat flux) to 4.9 it gives only the unit of z (m). The other files have no units row (their axes are non-dimensional), and their second row is data. Greek letters in the original headers (φ, θ) appear as `?`.

The points were digitized: the values are irregular and carry nine or ten significant figures, small values such as 2.08E-17 appear where a curve meets an axis, and the heights are not in order (the curves were traced, not sampled at fixed heights). How the digitizing was done is not recorded.

## Wind component files used by FDS

Only these three files are read by the FDS plotting scripts (`fds/Utilities/Python/FDS_verification_dataplot_inputs.csv`, columns `U-z`/`U-wind` and `V-z`/`V-wind`):

- `NeutralCase/4.1_wind_components_neutral.csv`
- `UnstableCase/4.5_wind_components_unstable.csv`
- `StableCase/4.10_wind_components_stable.csv`

They were made by R. McDermott on Nov 9, 2021 ("EXP: combine U and V data for Schoenberg") by putting the `U_wind` and `V_wind` files of the same figure side by side, padding the shorter one with empty cells. This was checked: the U columns of all three, and the V columns of the stable and unstable cases, are identical to the separate files. The V column of the neutral case holds the same 447 points as `4.1_V_wind.csv` sorted by height; the separate file is in the order digitized.

## Notes

- On Feb 19, 2019, the headers of `StableCase/4.10_V_wind.csv` and `UnstableCase/4.5_V_wind.csv` were corrected to `V-wind,z` ("fix headers"), and carriage returns were removed from all files ("remove ^M"). No values were changed.
- The file name `StableCase/4.10_drection_degrees.csv` and the header `Drection` in it and in `UnstableCase/4.5_direction_degrees.csv` are misspelled in the repository.
- The FDS input files are in `fds/Validation/Schoenberg_Ekman_Layers`, although the comparison is published in the FDS Verification Guide.
