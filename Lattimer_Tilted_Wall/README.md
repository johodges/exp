# Lattimer Tilted Wall

No report or paper is cited for these data. The FDS Validation Guide describes the experiments without a reference: Lattimer measured the heat flux and gas temperature from a propane fire against a tilted wall, in work sponsored by Fire Science Solutions, LLC, and conducted at Virginia Tech. The wall was 1.5 m high and 0.60 m wide, with a 0.30 m square sand burner centered at its base. Fires of 20 kW to 75 kW were used, heat flux and gas temperature were measured every 0.15 m along the vertical centerline, and the wall was tilted by a linear actuator, in most tests during the exposure.

The Validation Guide table "Summary of Lattimer Tilted Wall Experiments" lists five tests: Tests 1, 2 and 3 at 35 kW, 50 kW and 75 kW with the wall moved from 0° to 67°; Test 4 at 50 kW, held for about 5 min at each of 0°, 11°, 23°, 35°, 49° and 67°; and Test 5 at 20 kW with angles of 0°, 10° and 20°. The files in this folder come from different times and people. Their origin is documented only as far as described below.

## Tests 1 to 4: centerline profiles

`test1.csv`, `test2.csv`, `test3.csv`, `test4.csv`

- `Wall Length` (m): distance along the wall from its base, 0.15 m to 1.35 m in 0.15 m steps.
- `X<θ>deg`, `Z<θ>deg` (m): horizontal and vertical coordinates of each measuring point with the wall tilted by θ, X = −L sin θ and Z = L cos θ (checked).
- `<Q>kW<θ>deg-TC` (°C) and `<Q>kW<θ>deg-GHF` (kW/m²): temperature and gauge heat flux at each point, for HRR *Q* and angle θ. The Validation Guide calls the temperatures gas temperatures. It also states that the gauge heat fluxes are based on adiabatic surface temperature measurements, corrected to a reference temperature of 20 °C with a heat transfer coefficient of 15 W/(m²·K).

`test4.csv` was added in June 2023 ("Add lattimer_tilted_wall test4 data."). All 108 of its TC and GHF values equal the values in `tilt4_averaged.xlsx` (in `fds/Validation/Lattimer_Tilted_Wall/FDS_Input_Files/Build_Input_Files`, added there in March 2025) rounded to 0.1. The sheets of that workbook are named by the actual angles, 0°, 11°, 22.6°, 34.9°, 48.7° and 67.3°, which the column names round to 0, 11, 23, 35, 49 and 67. The coordinates in `test4.csv` use the rounded angles. The workbook holds values only, so how they were averaged is not recorded. In March 2025 ("add other tilted wall test data") the `Wall Length` and coordinate columns of `test4.csv` were corrected: the first version had wall lengths of 0.05 m and 0.15 m in the first two rows and coordinates that did not match the angles. The measured values were not changed.

`test1.csv`, `test2.csv` and `test3.csv` (35 kW, 50 kW and 75 kW) were added in the same March 2025 commit. They give the profiles at the start (0°) and end (`68deg`) of the tilt. The coordinates of the `68deg` columns correspond to 68.75°. The same value is the maximum of an unlabeled column in the sheets `tilt1_angle`, `tilt2_angle` and `tilt3_angle` of `cord.xlsx`, in the same `Build_Input_Files` folder. The Validation Guide gives the final angle of these tests as 67°. The values are given to 0.01. The period over which they were averaged is not documented.

## Test 5: 20 kW, 0°, 10° and 20°

`surfTCs0.csv`, `surfTCs10.csv`, `surfTCs20.csv`, `TempCL_0.csv`, `TempCL_10.csv`, `TempCL_20.csv`

These files hold a 20 kW fire with the wall at 0°, 10° and 20°. They are identified with Test 5 of the Validation Guide table by the HRR and the angles. The files were added in February 2012 ("FDS Validation: add Lattimer experimental data", "… add Lattimer centerline temperature experimental data"), without further description. Matlab scripts deleted from the repository in January 2012, `Validation/Lattimer_Tilted_Wall/Lattimer_20_kW_<0|10|20>_degree.m`, only generate the FDS geometry for these cases (titled "Surface temperature on slopped wall, 20 kW propane fire"). They do not process the data.

### surfTCs

`Time` (s) and `TC1`, `TC2`, `TC3` (°C). The thermocouple positions are not documented in this repository. Processing, recorded in the git history:

1. The first version (February 2012) had one row per second. The 0° file covered 0 s to 1361 s, with an extra column `FDS Time` = `Time` − 362 s. The 10° and 20° files covered 0 s to 962 s and 0 s to 963 s.
2. In April 2013 ("FDS Validation: reduced Lattimer experimental data") each record was cut to 480 rows, 0 s to 479 s. The new t = 0 is the old 81 s. The record is continuous up to 348 s (0°) or 399 s (10° and 20°), and then jumps: the remaining 131 rows (0°) or 80 rows (10° and 20°) are the end of the original record (from 1211 s or 883 s/884 s onward), renumbered to follow on without a gap. In all three files the temperatures begin to fall about 400 s to 410 s after the new t = 0. The reason for the cut is not recorded.
3. Six days later ("FDS Validation: more edits to Lattimer exp data") only every fifth row was kept (0 s, 5 s, …, 475 s).

In `surfTCs0.csv` the t = 0 row (24.163049, 22.386769, 22.199944 °C) is identical to the t = 0 row of `surfTCs10.csv`. It was changed to these values in step 3. In the April 2013 version this row of the 0° file was 33.684977, 26.011327 and 24.284432 °C. The reason is not recorded.

### TempCL

`Z (m)` and `TEMP (C)`: a temperature profile along the centerline of the wall. The measurement method and the time are not documented. The (switched off) plotting input pairs it with an FDS output named `TIR`.

1. The first version (February 2012) had points every 2.16 mm (0°) or 2.13 mm (10° and 20°), from 0 m to 0.913 m or 0.915 m (423 to 431 points). The uniform spacing suggests that the profile was extracted from an image (inferred).
2. In April 2013 ("more edits to Lattimer exp data") the points above about 0.80 m were removed.
3. The next day ("FDS Validation: edits to Lattimer data on centerline temperature") the profile was thinned: every point near the base, then every second or third point, and every fifth point above 0.043 m, leaving 83 to 85 points.

The z = 0 point of the 0° profile was dropped in step 3, and `TempCL_20.csv` has a duplicated row at z = 0.04255814 m.

## Notes

- The `surfTCs` and `TempCL` files are switched off in the validation plotting input (`s` in the first column), and `test2.csv` is not plotted.
