# Montoir 35 m LNG Pool Fire Experiments

The FDS Validation Guide cites the following paper for these experiments:

> D. Nedelka, J. Moorhouse and R.F. Tucker. The Montoir 35 m Diameter LNG Pool Fire Experiments. Proceedings of the 9th International Congress and Exposition on Liquefied Natural Gas (LNG9), Nice, 17–20 October 1989, Vol. 2, Institute of Gas Technology, Chicago, 1990.

The paper is in the FDS validation test reports folder on Google Drive as `Montoir_LNG_Fires_Paper.pdf`. It describes the tests but does not tabulate the radiometer readings or the flame geometry. The radiometer averages are tabulated in Appendix A of the following report, which reproduces data from the Montoir test reports with the permission of DNV and Shell:

> A. Luketa. Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2). SAND2026-19311, Sandia National Laboratories, Albuquerque, New Mexico, April 2026.

This report is not in the Drive folder. It is available from OSTI.

Three 35 m diameter LNG pool fires were run at Montoir-de-Bretagne. The paper explains that each steady burning period was split into shorter "averaging periods" with nearly constant wind, nine periods in all, 13 s to 40 s long. The repo has one set of values per averaging period: two for Test 1 (60–100 s, 130–170 s), four for Test 2 (35–50 s, 65–85 s, 100–130 s, 165–185 s) and three for Test 3 (57–70 s, 90–120 s, 130–160 s). All files hold period averages transcribed from tables. There are no time histories.

The files were added in August 2021 (commits "Add Montoir_LNG_Fires", "Add Flame Height and Tilt for Montoir", "Montoir Flame Drag"). That is before SAND2026-19311 was issued, and the source used at the time is not documented. The first commit has no author name.

## Incident heat flux (`Montoir0N.csv`)

The wide-angle radiometers stood along eight radial lines from the pool center, at 0°, 33°, 61°, 90°, 120°, 225°, 270° and 315°. Each line has a column group:

- `r_<angle>`: the distance (m) from the pool center.
- `HF_pK_<angle>`: the average incident heat flux (kW/m²) over period K.

The first header row gives the units. `NaN` pads the shorter columns and marks missing readings.

- The heat fluxes agree with Tables A-6 (Test 1), A-7 (Test 2) and A-8 (Test 3) of SAND2026-19311, checked for every value. Those tables also give standard deviations and averages over all periods, which are not stored here. A `NaN` inside a column is a dash in the table.
- The report numbers the radiometers by line and position (11–17 on the 0° line, 21–24 on the 33° line, and so on). The rows here follow that order. The distances come from the x, y coordinates in Figures A-1 (Test 1) and A-2 (Tests 2 and 3) of the report.
- Two distances differ from those figures. Radiometer 17 (0° line) is at 227.5 m in the figures and at 224.5 m here. Radiometer 48 (90° line) is at 280 m in the figures and at 275 m here. The FDS inputs place their devices at the same distances as this file. The FDS domain ends at y = 225 m and x = 275 m, so the two distances appear to have been moved to fit inside it (inferred).

## Flame geometry (`Montoir0N_Flame_Height.csv`, `_Flame_Tilt.csv`, `_Flame_Drag.csv`)

Each file has two rows, at `Time` = 0 s and 1000 s, with identical values. The time column is not a measurement. Columns `P1`, `P2`, … are the averaging periods.

- `Flame_Height`: flame length (m).
- `Flame_Tilt`: tilt from vertical (degrees).
- `Flame_Drag`: flame drag ratio, the flame base length in the wind direction divided by the pool diameter.

SAND2026-19311 lists the average flame height, tilt and drag ratio during steady state among its validation measurements, but it gives the values only in its spreadsheet, not in the report. The source of these values is not documented. They are consistent with the ranges stated in the paper: drag ratios from 1.05 to 1.29 (1.05–1.29 here), and a maximum flame length typically 2.2 pool diameters, about 77 m (68–89 m here). The paper defines the maximum flame length as the distance from the center of the flame base (including drag) to the tip of the visible flame, and notes that tilt decreases with height, so a single tilt value is hard to assign.

## Notes

- `Montoir02.csv` has an empty field instead of `NaN` for `HF_p1_90` at r = 245 m. Table A-7 has a dash there (radiometer 47, period 1).
- Two Test 3 values in Table A-8 do not fit the all-period average in the same table, and both are copied here: radiometer 72, period 3, is 28.4 kW/m² (17.8 in period 2, all-period average 18.3), and radiometer 63, period 1, is 1.2 kW/m² (3.1 in period 2, all-period average 3.1). Both may be typing errors in the source.
