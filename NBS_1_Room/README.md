# NBS Single Room Tests with Furniture

The CFAST Validation Guide gives the sources of these data as:

> V. Babrauskas. Upholstered Furniture Room Fires—Measurements, Comparison with Furniture Calorimeter Data, and Flashover Predictions. Journal of Fire Sciences, 2(1):5–19, January 1984.

> B.T. Lee. Effect of Wall and Room Surfaces on the Rates of Heat, Smoke, and Carbon Monoxide Production in a Park Lodging Bedroom Fire. NBSIR 85-2998, National Bureau of Standards, 1985.

Neither source is in the FDS validation test reports folder on Google Drive or in the FDS bibliography.

`1Room1.csv` and `1Room6.csv` are from the upholstered furniture tests (Babrauskas); CFAST labels them Tests 1 and 6. `1RWall1.csv` and `1RWall2.csv` are from the bedroom tests with wall burning (Lee); CFAST labels them Wall Burning Tests 1 and 2. The files are time histories of all recorded channels, including several reduced quantities computed by the laboratory. They were added on January 12, 2018, by R. Peacock for CFAST verification and validation (commit `268fb1b`). The commit does not say where the data came from, and the files do not name the original test numbers. Only CFAST uses them.

## Layout

Each file has four header rows:

1. Column labels `C1`, `C2`, … (column numbers, with one number skipped before the last block of columns)
2. Short channel type, e.g. `TEMP`, `HRR`, `INTRFACE`, `O2DOOR`, `TIME`
3. Channel description, e.g. `Height of the hot/cold interface;STRING A`, `CO2 METER IN DOOR, 175 MM BELOW TOP, 20 %, SERIAL 8312`
4. Units: K, °C (`C`), m, m/s, kg, kg/s, W, Pa, %, or `mol frac`; blank for some channels

Data start on row 5. Time is the `TIME` channel (`Time from start of ignition source`, s): `C87` in `1Room1.csv` and `1Room6.csv`, `C83` in `1RWall1.csv`, and `C105` in `1RWall2.csv`. The nominal interval is 10 s, but some rows are missing (for example 120 s, 350 s, and 360 s in `1Room1.csv`). In `1RWall1.csv` the times after 600 s fall on a 6 s grid with gaps (612, 618, 630, 642, …). The records end at 2070 s, 1800 s, 1800 s, and 600 s.

Most temperatures are in K. The layer temperatures computed by the laboratory, `TEMPUP` for strings A and B in the furniture tests and `UPPER LAYER TEMPERATURE` in the wall tests, are in °C. Layer interface heights (`INTRFACE` for strings A and B, or `INTERROOM`) are in m. CFAST uses these columns:

- HGL temperature: `C85` and `C86` (furniture), `C82` (`1RWall1.csv`), and `C104` (`1RWall2.csv`)
- HGL height: `C11` and `C12` (furniture) and `C8` (wall)
- Door oxygen: `C21` and `C22` (furniture)
- Room pressure: `C32` (wall)

The files do not say how the layer quantities were computed.

## Last six columns

The last six columns are headed `NORMAL / Time` and `Compartment 1 / Upper Layer Temp`, `Layer Height`, `Pressure`, `Upper O2`, and `Upper CO2`. Their time is in minutes. At `t` = 0 they hold round initial values (for example, 22 °C, 2.43976 m, 20.4488 % O₂ in `1RWall1.csv`), and in `1RWall1.csv` the upper-layer temperature is exactly 22 °C in the first three rows. They appear to be model results placed next to the measurements, not measured data. Their origin is not documented, and CFAST does not plot them.

## Notes

- The units row of `1RWall2.csv` gives K for `C104` (`UPPER LAYER TEMPERATURE`), but the values are in °C (23.37 at `t` = 0). In `1RWall1.csv`, the same channel (`C82`) is labeled `C`.
- In `1Room1.csv`, some K-unit channels contain exactly 273.15 (for example `C73`, lower-layer temperature string A, at `t` = 0 and 20 s, and `C1`, stack temperature, at the end). These are zeros in °C that were converted to K. They are placeholders, not measurements.
- The radiometer channels (`RADFURN`, `RADFLOOR`) have unit W and negative values before ignition. Their calibration is not documented.
