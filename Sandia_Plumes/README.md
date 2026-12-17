# Sandia 1 m Helium Plume, Methane and Hydrogen Pool Fires

These data were measured in the FLAME facility at Sandia National Laboratories. The FDS Validation Guide cites the following papers:

> T.J. O'Hern, E.J. Weckman, A.L. Gerhart, S.R. Tieszen and R.W. Schefer. Experimental study of a turbulent buoyant helium plume. Journal of Fluid Mechanics, 544:143–171, 2005.

> S.R. Tieszen, T.J. O'Hern, R.W. Schefer, E.J. Weckman and T.K. Blanchat. Experimental Study of the Flow Field In and Around a One Meter Diameter Methane Fire. Combustion and Flame, 129:378–391, 2002.

> S.R. Tieszen, T.J. O'Hern, E.J. Weckman and R.W. Schefer. Experimental Study of the Effect of Fuel Mass Flux on a 1-m-Diameter Methane Fire and Comparison with a Hydrogen Fire. Combustion and Flame, 139:126–141, 2004.

None of the papers is in the FDS validation test reports folder on Google Drive, and they could not be checked for this review. The files hold reduced data: mean and rms profiles across the plume at fixed heights, plus one velocity time history. Where they came from is not documented. The commit messages say only that experimental data were added. The files were added in 2010 and 2011, before the MaCFP database existed, so they were not taken from it.

The plume source is 1 m in diameter. `x` or `R` is the horizontal distance (m) from the plume centerline, and runs across the whole plume, from about −0.54 m to +0.54 m.

## Helium plume (`Sandia_He_1m_*`)

O'Hern et al. measured the helium plume with combined PIV and PLIF, giving Favre-averaged statistics (Validation Guide). The "helium" was a mixture of helium, acetone and oxygen, called the plume fluid. The profiles are at z = 0.2, 0.4 and 0.6 m above the source (`zp2`/`p2`, `zp4`/`p4`, `zp6`/`p6`), with 115 points each.

- `Sandia_He_1m_U_zpN.csv`, `_W_zpN.csv`: mean radial (`U`) and vertical (`W`) velocity (m/s) against `R` (m).
- `Sandia_He_1m_YHe_zpN.csv`: mean mass fraction of plume fluid.
- `Sandia_He_1m_Urms_pN.csv`, `_Wrms_pN.csv`: rms radial and vertical velocity (m/s) and their squares (m²/s²) against `x` (m). The last column, `y (m)`, is the height. The vertical component is labeled `v rms` and `vv`.
- `Sandia_He_1m_Yrms_pN.csv`: rms plume-fluid mass fraction and its square.
- `Sandia_He_1m_TKE_zpN.csv`: turbulent kinetic energy (m²/s²). The values agree closely with ½(2 u′² + w′²) computed from the rms files. In other words, the unmeasured horizontal component appears to have been taken equal to the radial one (inferred). Dataplot does not use these files.

## Methane and hydrogen pool fires (`Sandia_CH4_1m_TestNN_*`, `Sandia_H2_1m_Test35_*`)

The Validation Guide states that these velocities were measured directly by PIV and are ensemble averages. The test numbers are those used by Tieszen et al. The Validation Guide calls methane Test 14 the low flow rate, Test 24 the medium flow rate and Test 17 the high flow rate. Test 35 is the hydrogen fire.

- `_U_zpN.csv`, `_W_zpN.csv`: mean horizontal (`U`) and vertical (`W`) velocity (m/s) at z ≈ 0.3, 0.5 and 0.9 m (`zp3`, `zp5`, `zp9`). The `W` headers give the exact heights: 0.305, 0.505 (0.502 for Test 24) and 0.905 m.
- `Sandia_CH4_1m_Test24_TKE_pN.csv`, `Sandia_H2_1m_Test35_TKE_pN.csv`: turbulent kinetic energy (m²/s², units inferred) against `x`. The third column, `y(m)`, is the height.
- `T24_velocities_at_x_of_000mm_y_of_502mm.csv`: time history of the horizontal (`U`) and vertical (`V`) velocity (m/s) on the centerline at 0.502 m height in Test 24. It covers 4.275 s at 0.005 s intervals. The header notes that its zero time is 3.07 s after the test's zero time. No script or dataplot entry uses this file.

Unlike the helium profiles, every methane and hydrogen profile is exactly symmetric about x = 0. `W` and TKE are mirror images on the two sides. `U` is equal and opposite, and zero at x = 0. The profiles therefore appear to have been symmetrized, or one half reflected onto the other (inferred from the data). How this was done is not documented.

## History

The commits that added or changed data before 2025 are by rmcdermo.

- February 2010: the helium profiles were added as `W2.csv`, `U2.csv`, `YHe2.csv`, `TKE2.csv` and so on. They were renamed in March 2010.
- February 2010: methane Test 17 profiles were added. On March 5, 2010, they were replaced by different values (commit "updates to methane pool fire experimental data") under the `Test17` names.
- April 2010: Tests 14, 24 and 35 and the Test 24 time history were added.
- March 2011: the helium rms files and the Test 24 and Test 35 TKE files were added.
- August 2016: the folder moved from `fds/Validation/Sandia_Plumes/Experimental_Data` to this repo.
- February 2020: the Pyrosim files were moved to the cad repo. The `Pyrosim` folder that remains holds only a `.gitignore`.
- October 2025: commit "File format issues" (mcgratta) changed the files:
  - Quotes were removed from the headers, and `x(m)` became `x (m)`.
  - The `U` headers were shortened to z = .3, .5 and .9 m.
  - The header of `Sandia_CH4_1m_Test14_U_zp3.csv`, which wrongly read `Time Avg W`, was corrected to `U`.
  - Trailing commas were removed from `Sandia_H2_1m_Test35_W_zp9.csv`.

  No data values changed.
