# Restivo Compartment Air Flow Experiment

These data are associated with the following report:

> A. Restivo. Turbulent Flow in Ventilated Rooms. University of London, Department of Mechanical Engineering, 1979.

The report is not in the FDS validation test reports folder on Google Drive, and the data were not checked against it.

The origin of `Restivo.csv` is not documented. It was added in April 2009 with the commit message "Add Restivo Experiment". The irregular spacing of the points and the three significant figures suggest that the profiles were digitized from figures (inferred).

## Experiment

As stated in the FDS Validation Guide, air entered a 9 m × 3 m × 3 m high room at 0.455 m/s through a 16.8 cm slot along the ceiling, and left through a passive exhaust near the floor on the opposite wall. The lengthwise velocity component was measured with hot-wire anemometers along vertical lines on the room centerline 3 m and 6 m from the inlet, and along horizontal lines 8.4 cm above the floor and 8.4 cm below the ceiling.

## Velocity profiles

`Restivo.csv` holds four profiles, each in its own pair of columns:

- `x (floor)`, `u (floor)` and `x (ceiling)`, `u (ceiling)`: horizontal profiles 8.4 cm above the floor and 8.4 cm below the ceiling, 27 points each. `x` (m) is the position along the length of the room.
- `z (3 m)`, `u (3 m)` and `z (6 m)`, `u (6 m)`: vertical profiles 3 m and 6 m from the inlet, 24 points each, padded with NaN to the length of the other columns. `z` (m) is the height.
- `u` is the lengthwise velocity (m/s).

The file has no units row. The units above are those used by the validation plots, which read the columns without scaling. Values are written in E-notation. The validation plots use all four profiles.

## Notes

- Blank cells were replaced with NaN in June 2009 (commit message "Add NaNs to experimental files").
- The Validation Guide notes that hot-wire systems are typically limited at velocities below about 0.1 m/s. Many of the values in this file are below that.
