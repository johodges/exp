# Sandia Methane Burner Experiments

These data are taken from the following report:

> T. Blanchat, P. Helmick, R. Jensen, A. Luketa, R. Deola, J. Suo-Anttila, J. Mercier, T. Miller, A. Ricks, R. Simpson, B. Demosthenous, S. Tieszen and M. Hightower. The Phoenix Series Large Scale LNG Pool Fire Experiments. SAND2010-8676, Sandia National Laboratories, Albuquerque, New Mexico, December 2011.

The report is in the FDS validation test reports folder on Google Drive as `Phoenix_LNG_Fires_and_Sandia_Methane_Burner_Test_Report.pdf`. Chapter 3 of the report, "Reduced Scale (Gas Burner) Tests", describes these experiments. The rest of the report covers the Phoenix LNG fires (see `../Phoenix_LNG_Fires`).

Five methane burner experiments in April and May 2008 in the Sandia FLAME facility used a 3 m diameter burner. They produced 28 data sets, each a 30 s steady interval at a fixed fuel flow rate, listed in Table 4 of the report. `Test 1` to `Test 28` in the files are those data sets in the order of Table 4. All four files hold reduced values: one value per data set and height. There are no time histories.

## Flame height (`Flame_Height.csv`)

`Test N` is the median flame height (m) of the data set, taken from Table 4 of the report. The report defines it as the highest point at which flame is visible at least 50 % of the time. The file has two rows, at `Time` = 0 s and 30 s, with identical values. The 30 s matches the length of the averaging interval.

Table 4 has no flame height for six data sets. At the highest flow rate (Test 13) the flame was too tall for the camera. At the lowest flow rates (Tests 17, 19, 20, 27, 28) the flame did not stay contiguous. For these six tests the file has 7.75, 0.03, 0.03, 0.22, 0.13 and 0.03 m. These values are not in the report, and their origin is not documented. The first version of the file (July 2021) had 0.00 for these tests. Two commits in August 2021 ("Edits to Sandia_Methane_Burner", "Minor edits") changed them, first to 7, 0.4, 0.05, 0.5, 0.5, 0.05 m and then to the present values. The first version also had an `HRRPUL` (kW/m) independent column, later replaced by `Time`.

## Plume temperature and heat flux (`Plume_Temperature.csv`, `Wide_Angle_Heat_Flux.csv`, `Narrow_Angle_Heat_Flux.csv`)

`Height` is the height (m) above the burner. `Test N` is the value for that data set: thermocouple temperature (°C) on the fire centerline, or heat flux (kW/m²) from the wide-angle total heat flux gauges and the narrow-angle (5°) radiometers. The report describes these instruments:

- 20 sheathed Type K thermocouples without radiation shields, from 0.1 m to 7.5 m above the burner. The report notes that they give thermocouple temperatures, not gas temperatures. The report puts one thermocouple at 75 cm; the file lists it at 0.8 m.
- Eight pairs of narrow-angle and wide-angle gauges, about 9 m from the fire center. The report says they were at heights of about 0.5 m to 4.0 m, 0.5 m apart. The files list 0.3 m as the lowest height.

The report does not tabulate these profiles, and the origin of the three files is not documented. The values have two decimals and include small negative narrow-angle fluxes at low flow rates. This suggests averages of the digital records over the 30 s intervals of Table 4 (inferred). The wide-angle flux at 1.0 m agrees with the "Flux at 1m WV" column of Table 4 to within 0.1 kW/m² for 25 of the 28 data sets. The exceptions are Tests 1, 11 and 12 (2.46, 3.94 and 4.58 kW/m² here against 2.3, 4.1 and 4.7 kW/m² in the report).

## Notes

- All four files were added in July 2021 (commit "Add Loughborough and Sandia Methane data"). Only `Flame_Height.csv` has been changed since.
- Section 3.1.1 of A. Luketa, Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2), SAND2026-19311, Sandia National Laboratories, April 2026, includes these tests. It numbers them 1 to 28 in the same order and gives the methane mass flux of each (its Table 3-3). The six tests without a flame height in Table 4 are the one with the highest mass flux (Test 13) and the five with the lowest (Tests 17, 19, 20, 27, 28).
