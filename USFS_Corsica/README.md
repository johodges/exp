# USFS/Corsica Pine Needle Fire Spread Experiments

These data are taken from the following paper:

> Y. Perez-Ramirez, P.A. Santoni, J.B. Tramoni, F. Bosseur and W.E. Mell. Examination of WFDS in Modeling Spreading Fires in a Furniture Calorimeter. Fire Technology, 53:1795–1832, 2017.

Six fires spread over a 1 m wide by 2 m long bed of *Pinus pinaster* needles, and their heat release rates were measured in a furniture calorimeter (Validation Guide). The files are named `Case_<n>_<slope>`, where `<n>` = 1, 2, 3 is the dry fuel loading of 0.6, 0.9 or 1.2 kg/m² and `<slope>` is the bed slope, 0° or 20° (Validation Guide, Table "Test matrix for the USFS/Corsica Experiments"). The `_hrr` files are heat release rate histories. Each `_ros` file holds a single rate of spread written as a straight line. The repositories do not record where in the paper, or in which data set, the values came from.

## Heat release rate

`Case_<n>_<slope>_hrr.csv` has columns `Time` (s) and `HRR` (kW), every 5 s from t = 0. The HRR is written to 0.1 kW. It starts at 0 kW (1 kW in `Case_1_20`) and returns to nearly zero at the end of the file (495 s to 700 s). The peak values are 48.8, 100.4 and 155.4 kW on the flat bed and 100.2, 269.0 and 344.6 kW on the 20° slope, for Cases 1, 2 and 3. The time base (what t = 0 marks) is not documented. The uniform 5 s spacing does not show whether the values were resampled from the calorimeter records or digitized from figures.

The first version of each file (`0acbccc12`, June 26, 2019) held a five-point placeholder ramp, for example 0, 50, 40, 50 and 3 kW at 0, 10, 50, 500 and 600 s for `Case_1_0`. The current 5 s data replaced it on September 11, 2019 (`a639921e2`, "USFS_Corsica: Add HRR data").

## Rate of spread

`Case_<n>_<slope>_ros.csv` has columns `Time` (s) and `Front` (m) and two rows, (0 s, 0 m) and (1000 s, *X* m). The line therefore describes a constant rate of spread of *X* mm/s:

| Case | 0° slope | 20° slope |
|---|---|---|
| 1 | 3.7 mm/s | 10.1 mm/s |
| 2 | 4.7 mm/s | 14.8 mm/s |
| 3 | 5.6 mm/s | 16.2 mm/s |

The line is not a measured front trajectory. It runs past the 2 m length of the bed. The validation plots show only 0 s to 600 s and 0 m to 2 m. The files were added on September 10, 2019 (`350ef5dfb`, "USFS/Corsica RoS measurements").
