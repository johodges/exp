# LNG Dispersion Experiments (Burro, Coyote, Falcon, Maplin Sands)

These data are taken from the LNG Model Validation Database, Version 12, which is described in the following reports:

> J.R. Stewart, S. Coldrick, C.J. Lea, S.E. Gant and M.J. Ivings. Validation Database for Evaluating Vapor Dispersion Models for Safety Analysis of LNG Facilities: Guide to the LNG Model Validation Database Version 12. MSU/2016/12, Health and Safety Laboratory, Buxton, Derbyshire, UK, September 2016.

> M.J. Ivings, S.E. Gant, S.F. Jagger, C.J. Lea, J.R. Stewart and D.M. Webber. Evaluating Vapor Dispersion Models for Safety Analysis of LNG Facilities, 2nd edition. MSU/2016/27, Health and Safety Laboratory, Buxton, Derbyshire, UK, September 2016.

The reports are in the FDS validation test reports folder on Google Drive as `LNG_Dispersion_Validation_Database.pdf` and `LNG_Dispersion_Model_MEP.pdf`. The Database itself is an Excel spreadsheet that is not in the Drive. The subfolder `LNG_Dispersion_Test_Reports` holds the original data reports cited by the Database: Burro (Koopman et al., UCID-19075, Vols 1 and 2, scanned), Coyote (Goldwire et al., UCID-19953, Vols 1 and 2, scanned), Falcon (Brown et al., GRI-89/0138, 1990), and the Shell data digests for Maplin Sands Trials 27, 34 and 35 (Colenbrander, Evans and Puttock, TNER.84.028, .030, .031).

The repo holds 13 tests: Burro 3, 7, 8, 9; Coyote 3, 5, 6; Falcon 1, 3, 4; Maplin Sands 27, 34, 35, plus upwind profiles for Falcon 2 and 5. All files are short tables of reduced values transcribed from the Database or from the reports; there are no time histories. The `_exp.csv` files were added in December 2016 and the `_profile.csv` files in January 2017; gaps in the profiles were filled in December 2025 (see below).

## Maximum arc-wise concentrations (`<Test>_exp.csv`)

- `x` is the distance (m) of a sensor arc downwind of the spill point. `X_CH4` is the maximum gas concentration (% by volume) measured on that arc.
- The FDS Validation Guide (Wind chapter) states that the values are short-time (1 s to 3 s) averages and that the maximum over the sensors on each arc is chosen. The Database guide (Section 3.4.7) gives the short averaging time as 1 s for Burro, Coyote and Falcon and 3 s for Maplin Sands, and defines the maximum arc-wise concentration as the maximum of the point-wise concentrations on the arc (Section 3.4.2). From Version 12 on, the point-wise values include sensors at all heights (1 m, 3 m and 8 m for Burro and Coyote), not only the lowest.
- The values match the Version 12 short time-averaged values quoted in the Database guide where it gives them: Burro 7, 140 m, 7.3 %; Burro 8, 140 m and 400 m, 18.1 % and 6.1 %; Coyote 5, 200 m and 400 m, 7.8 % and 2.1 %. The arcs present also match the guide: no 57 m arc for Burro 9 (sensors affected by rapid phase transitions), eight arcs for Maplin Sands 27, and the arcs added in Version 12 (400 m and 500 m for Coyote 3, 500 m for Coyote 6). The remaining values could not be checked because the spreadsheet is not in the Drive.
- The Database excludes Coyote data after the vapor cloud was ignited (99.7 s, 132.7 s and 108 s in Coyote 3, 5 and 6).
- The Maplin Sands concentrations in the Database were taken from figures in the Shell data digests (Database guide, Section 5.4).

## Upwind velocity and temperature profiles (`<Test>_profile.csv`)

`z` is the height (m), `u` the mean wind speed (m/s), and `T` the air temperature (°C) upwind of the spill. The measured values come from:

- Burro: Table 11 of the Database guide, which takes them from the Burro data report. Wind speed at 1, 3 and 8 m; temperature at 1, 2, 5, 10 and 15 m.
- Coyote: Table 12 of the Database guide, from the Coyote data report. Wind speed at 1, 3 and 8 m; temperature at 0.5, 1, 2 and 4 m.
- Falcon: Table 7 (Falcon Series boundary layer data) of the Falcon data report, which is also Table 17 of the Database guide for Tests 1, 3 and 4. Wind speed at 1, 4 and 16 m, measured at station G24 and averaged over 3 min; temperature at 1, 2, 4, 8 and 16 m. Falcon 2 and 5 are not in the Database, and their profiles come only from the Falcon report.
- Maplin Sands: Table 7 of the Database guide, which takes them from the Shell data digests and rounds them to 0.1 m/s or 0.05 °C. Wind speed at 1, 3 and 10 m; temperature at 2, 4, 7 and 10 m. The digests give the 10 m wind speed and the fractional deficits at 3 m and 1 m, and the 2 m temperature with differences at 4, 7 and 10 m. The speeds at 1 m and 3 m are derived from these.

Every height in the file has values for both `u` and `T`, but only the heights listed above were measured for each quantity. As committed in 2016–2017 the files had `NaN` at the other heights. The commits "LNG_Dispersion: Remove NaNs" and "Maplin Sands: Remove NaNs" (December 2025) replaced them with filled values. By comparison with the earlier versions:

- The filled values lie between the neighbouring measurements. Above the highest measurement they repeat it: Burro `u` at 10 m and 15 m equals `u` at 8 m to rounding, and Coyote `T` at 8 m is close to or equal to `T` at 4 m. Coyote `u` at 0.5 m is extrapolated below the 1 m measurement.
- For Maplin Sands the rows were also changed. The 2017 files had `T` at 1.9 m (14.95 °C, 15.25 °C and 16.15 °C for Trials 27, 34 and 35), which is not in Table 7, and `T` at 4, 7 and 10 m to two decimals. The 2025 files have heights 1, 2, 3, 4, 7 and 10 m with the rounded Table 7 values. The source of the 1.9 m values is not documented.
- The filling method is not recorded in the commit messages.

The profiles are used only by `Utilities/Python/scripts/LNG_wind_profiles.py` in the fds repo, which plots them with the Monin-Obukhov profiles and the FDS results. The script takes the first row of each file as the reference temperature at a fixed height `z_r`: 1 m for Burro and Falcon, 0.5 m for Coyote, and 1.9 m for Maplin Sands. Since 2025 the first Maplin Sands row is at 1 m and its temperature is a filled value. The Validation Guide states that, for some tests, the Monin-Obukhov parameters used in FDS were refitted to these profiles. The Falcon 1, 3 and 4 values of u*, θ* and L in the script are those in Table 7 of the Falcon report.

## Notes

- Burro 7 at 800 m is 0.01 %. This value could not be checked. `LNG_Dispersion.py` also writes 0.01 % as the floor of the predicted value.
- Maplin Sands 35: the Shell digest gives a wind speed deficit of 0.06 at 3 m, or 9.2 m/s for a 10 m speed of 9.8 m/s. The file has this value. Table 7 of the Database guide lists 9.5 m/s at 3 m. The file's 9.5 m/s at 4 m is a filled value.
- The FDS Validation Guide table of test parameters (fuel mass, spill duration, ambient conditions, Monin-Obukhov parameters) is not stored in this folder.
