# UMD Line Burner

The experimental data for UMD Line Burner is stored in the macfp-db submodule.  It can be found here:

`../../Submodules/Extinction/UMD_Line_Burner/Experimental_Data/`

Relative to the root of the exp repository, that folder is `Submodules/macfp-db/Extinction/UMD_Line_Burner/Experimental_Data/`. The FDS validation plots read the measurements from there. The FDS Validation Guide cites the facility description:

> J.P. White, E.D. Link, A.C. Trouvé, P.B. Sunderland, A.W. Marshall, J.A. Sheffel, M.L. Corn, M.B. Colket, M. Chaos, and H.-Z. Yu. Radiative Emissions Measurements from a Buoyant, Turbulent Line Flame under Oxidizer-Dilution Quenching Conditions. Fire Safety Journal, 76:74–84, 2015.

The paper is in the FDS validation test reports folder on Google Drive as `UMD_Line_Burner_Paper.pdf`.

The only data file in this folder, `X_O2.csv`, is not a measurement.

## X_O2.csv

`X_O2.csv` holds an oxygen volume fraction (`X_O2`) as a function of `Time` (s). The values fall linearly from 0.2078 at 0 s to 0.100 at 60 s, at intervals of 6.67 s. These are the values the oxidizer stream should have if nitrogen is ramped into it linearly. They are not measured values.

R. McDermott added the file in September 2017 with the message "add expected X_O2.csv file". The fds repository commit of the same day (`3729a34dd3`, "add N2 ramp check for UMD line burner to dataplot") used it to check the oxygen volume fraction of the oxidizer in the FDS cases `methane_XO2_ramp_*` and `propane_XO2_ramp_*`. The FDS cases were reworked in March 2018 and now use a different nitrogen ramp, with a hold at 18 % oxygen. `FDS_validation_dataplot_inputs.csv` no longer refers to `X_O2.csv`.

## Notes

- From September 2015 to January 2016 this series had its own measured data in `Validation/UMD_Line_Burner/Experimental_Data/`: `Exp_O2_p18_O2_z_p125m.csv`, `Exp_O2_p18_O2_z_p250m.csv`, `Exp_O2_p18_T_z_p125m.csv`, `Exp_O2_p18_T_z_p250m.csv`, and `O2_vs_Xr_CH4_no_anchor.csv`. They were deleted in commit `c21269ca3` ("remove UMD_Line_Burner/Experimental_Data dir"), and the note above about the macfp-db submodule was added the next day.
- The relative path in the first paragraph above does not resolve from this folder: it has one `..` too many and lacks `macfp-db`. The README was written in January 2016, when it was in `Validation/UMD_Line_Burner/Experimental_Data/`. Use the path from the root of the exp repository given above.
