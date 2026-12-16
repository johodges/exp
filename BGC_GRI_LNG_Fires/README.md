# BGC/GRI LNG Trench Fire Experiments

These data are taken from the following report:

> P.A. Croce, K.S. Mudan and J. Moorhouse. Thermal Radiation from LNG Trench Fires, Volume I – Main Report. GRI 84/0151.1 (Arthur D. Little Reference No. 88682), Gas Research Institute, Chicago, Illinois, September 1984.

The report is in the FDS validation test reports folder on Google Drive as `BGC_GRI_LNG_Fires_Vol_1.pdf`. Volume II (Data, GRI 84/0151.2) and Volume III (Movie Script, GRI 84/0151.3) are there as `BGC_GRI_LNG_Fires_Vol_2.pdf` and `BGC_GRI_LNG_Fires_Vol_3.pdf`.

British Gas Corporation conducted the 13 LNG trench fire tests in 1982 and 1983 for the Gas Research Institute. All 13 tests are in the repo. Every value in the files is a time-averaged result transcribed from a table in Volume I. The repo has no time histories.

## Heat flux and flame geometry (`Croce_NN_HF.csv`)

Each file has two rows, at `Time` = 0 s and 100 s, with identical values. The time column is not a measurement. It lets the constant averages be plotted against the time-averaged FDS device output.

- `P1`, `P2`, … are the average incident radiation (kW/m²) at the radiometer positions numbered in the report, transcribed from the Thermal Radiation Data tables (Table 3.1 for Test 1 through Table 3.13 for Test 13). Each value in the report is an average over a stated period (e.g. 400 s to 900 s for the Land radiometers in Test 1), with a standard deviation. Only the mean is stored.
- Where a Barnes (fast-response) and a Land (slow-response) radiometer share a position, both are kept, with the suffix `B` or `L`, e.g. `P11B` and `P11L` in Tests 1, 2, 3 and 5.
- `NaN` marks a position with no reading in the report, either because it has a dash in the table (e.g. Test 1, position 2) or because no radiometer was placed there (e.g. Test 13, positions 3 and 7).
- `L_F` and `L_F_max` are the average and maximum flame length (m), `drag` is the flame drag ratio, and `tilt` is the flame tilt (degrees from vertical). They come from Table 3.18 (Mean Flame Geometry Data). The lengths are those measured looking along the bund minor axis. For Tests 1–3 the report took them from the downwind cine camera, marked with an asterisk. For Tests 10 and 13 the report also gives downwind-camera values, and the repo uses the other row. The drag ratio is the one measured looking along the bund major axis. The minor-axis drag ratio is 1.0 in every test. Uncertainties are not stored.

The values agree with the test-parameter table in the FDS Validation Guide. The plots use `L_F`, `tilt` and the `P` columns. `L_F_max` and `drag` are not plotted.

## Radial heat flux profiles (`Croce_NN_HF2.csv`)

These files repeat the incident radiation values of `Croce_NN_HF.csv` for the radiometers on three lines through the trench center: upwind, lateral (along the trench axis) and downwind. Two header rows give units and names: `r-up`, `r-lat`, `r-down` are distances (m) and `Upwind`, `Lateral`, `Downwind` the heat fluxes (kW/m²). Radiometers that lie off these lines in a given test (e.g. positions 4 and 5 in Tests 1 and 2) are left out. `NaN` pads the shorter columns.

The report gives distances from the bund edge. The distances in these files are measured from the trench center. They equal the report distance plus half the trench width (upwind, downwind) or half the trench length (lateral), to within about 0.1 m. Their two-decimal values (e.g. 12.9968 → 13.00) are identical to the coordinates FDS writes for the line devices in `out/BGC_GRI_LNG_Fires/Croce_NN_line.csv`, so they appear to have been copied from the FDS output rather than computed from the report (inferred). Two radiometers at one position therefore get slightly different distances, e.g. 26.95 m and 26.96 m in Test 1. In Test 5 only the Land value (1.52 kW/m²) at position 11 is in the downwind profile, while in Tests 1–3 both values are listed.

## History

The data were first committed as `LNG_Fires/Croce_NN_HF.csv` in February 2021, with columns named after the instruments (`B1`–`B5` for Barnes, `L1`–`L8` for Land). In July 2021 the folder was renamed `BGC_GRI_LNG_Fires`. In August 2021 the columns were reordered and renamed by position (`P1`–`P13`), the `HF2` files were added, and the flame length, maximum flame length, drag ratio and tilt columns were added. The values are unchanged.

## Notes

- The FDS Validation Guide cites the report by the Arthur D. Little reference number, 88682. The GRI report number is 84/0151.
- Spot checks: every value in Tests 1 and 13 matches Tables 3.1 and 3.13. The flame length, maximum length, drag ratio and tilt of all 13 tests match Table 3.18.
