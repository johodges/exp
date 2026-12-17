# USFS/Catchpole Wind Tunnel Fire Spread Experiments

These data are taken from the following paper:

> W.R. Catchpole, E.A. Catchpole, B.W. Butler, R.C. Rothermel, G.A. Morris and D.J. Latham. Rate of Spread of Free-Burning Fires in Woody Fuels in a Wind Tunnel. Combustion Science and Technology, 131:1–37, 1998.

Fires spread along beds of excelsior, pine needles and pine sticks in a 1 m wide, 8 m long tray in the 3 m by 3 m wind tunnel of the Intermountain Fire Sciences Laboratory, Missoula, Montana (Validation Guide). The paper reports a single rate of spread for each fire. None of the files is a measured fire front trajectory: each of the 354 files turns the reported rate of spread of one fire into a straight line.

## Rate of spread files

There is one file per fire, `<Test>.csv`, where `<Test>` is the fire identifier. The prefix identifies the fuel: `EXMC` regular excelsior, `EXSC` coarse excelsior, `PPMC` pine needles and `MF` pine heartwood sticks (Validation Guide, Table "Material properties for the USFS/Catchpole experiments"). The table does not list the `EX` prefix. `fds/Validation/USFS_Catchpole/FDS_Input_Files/generate_files.py` treats `EX` fires as regular excelsior. The folder holds 100 `EXMC`, 6 `EX`, 141 `EXSC`, 85 `PPMC` and 22 `MF` files.

Each file has a header row `Time,Distance`, a units row `s,m`, and two data rows:

- (0 s, 0 m)
- (1000 s, 1000 *R* m), where *R* is the rate of spread in m/s.

The slope of the line is the rate of spread. The time of 1000 s has no physical meaning. The distance is written to 0.1 m, so *R* is held to 0.0001 m/s.

The rates, with the other parameters of each fire (surface-to-volume ratio `s`, packing ratio `beta`, fuel depth `delta`, wind speed `U`, moisture content `M`, rate of spread `R`), are also in `fds/Validation/USFS_Catchpole/FDS_Input_Files/Test_Matrix.csv`. The README in that folder states that these are the 354 experiments listed in the test matrix in the Appendix of the paper. The slope of every file in this folder agrees with `R` in `Test_Matrix.csv`.

All 354 files were added in one commit (`ee21927e6`, May 16, 2019, "USFS/Catchpole experimental data"), the same day as the FDS input files.

## Notes

- The Validation Guide counts 357 fires: 108 regular excelsior, 85 pine needle, 144 coarse excelsior and 20 pine stick fires. The repository has 354. In `Test_Matrix.csv`, `MF23` and `MF30` have *s* = 7596 1/m, the value for regular excelsior; the other 20 `MF` fires have 630 1/m. If these two are regular excelsior fires, the counts are 108, 85, 141 and 20, and the three missing fires are coarse excelsior fires. This is inferred from the counts. The repositories do not record whether `MF23` and `MF30` are mislabeled in the source or in the test matrix.
- The validation plots show each rate of spread as a straight black line. The rate of spread of each simulation is fitted to the fire position between 2 m and 7 m from the ignition line (Validation Guide).
