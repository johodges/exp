# Crown Fires

These data are taken from the following paper:

> M.E. Alexander and M.G. Cruz. Evaluating a model for predicting active crown fire rate of spread using wildfire observations. Canadian Journal of Forest Research, 36:3015–3028, 2006.

Alexander and Cruz compiled observations of 57 crown fires that occurred in the U.S. and Canada between 1965 and 2003 (Validation Guide). `Alexander_and_Cruz_2006.csv` has one row for each of the 57 fires. These are wildfire observations and estimates, not instrument records.

## `Alexander_and_Cruz_2006.csv`

The columns are listed below. The descriptions of which values were reported and which were estimated follow the Validation Guide.

- `T_amb` (°C): ambient temperature, reported.
- `RH` (%): relative humidity, reported.
- `M` (%): moisture content of the vegetation, estimated.
- `CBD` (kg/m³): canopy bulk density, estimated.
- `U_10` (km/h): open 10 m wind speed, estimated.
- `ROS` (m/min): observed rate of spread.

The values appear to be transcribed from the tabulated data of the paper, since the file has one row per fire with values rounded as in a table. The table number is not recorded. Two fires have `NaN` for `T_amb` and `RH`. The file was added on November 1, 2019 (`ba9a1737f`, "Crown Fires: Experimental data").

The validation plot uses only `U_10` and `ROS`. The FDS simulations do not use the conditions of individual fires: they use generic tree maps (Validation Guide).
