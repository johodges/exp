# TUS Facade Experiments and JIS A 1310 Facade Calibration Test

This folder holds two separate sets of data:

- `TUS_facade_*`: facade fire tests at the Tokyo University of Science (TUS), following ISO 13785-2.
- `Sun_FAM_2024_*`: the JIS A 1310 facade calibration test, described in the section "JIS A 1310 façade calibration test experimental Data Files" below.

## TUS facade tests

These data are from the experiments described in the following paper:

> H. Yoshioka, Y. Ohmiya, M. Noaki, and M. Yoshida. Large-scale Facade Fire Tests Conducted Based on ISO 13785-2 with Noncombustible Facade Specimens. Fire Science and Technology, 31(1):1–22, 2012.

The paper is not in the FDS validation test reports folder on Google Drive and was not available for this README, so no values have been checked against it. According to the FDS Validation Guide, the compartment dimensions given in the paper are incorrect (the actual dimensions are 4.0 m × 4.0 m × 1.7 m). The fuel was city gas. The tests were run in three series, I, 1 and 2, each with several 5 min fires separated by 10 min of cooling, with changes in ventilation and HRR between fires.

The files were added in July 2015 ("Add validation files for Tokyo University of Science facade tests"). They had one row per second. In December 2015 they were replaced by the present 10 s files ("TUS_facades updates"). Where the 1 s records came from is not documented.

### Temperature and heat flux records

`TUS_facade_I-1-2.csv`, `TUS_facade_1-1-2-3.csv`, `TUS_facade_2-1-2-3.csv`

- A header row and a units row (`sec` or `second`, `C`, `kW/m2`).
- `Time` (s): 0 s to 1800 s (`I-1-2`) or 0 s to 2700 s (the other two), every 10 s. Each file covers two or three consecutive fires of one series, 900 s apart (inferred from the record lengths and the 900 s windows used by the validation plots).
- `T-1` to `T-23`: gas temperatures (°C) in front of the facade.
- `q-1` to `q-10`: heat flux to the facade (kW/m²).
- `T-28` to `T-37`: gas temperatures (°C) inside the compartment, on two vertical thermocouple trees of five (`T-28` to `T-32` and `T-33` to `T-37`, from top to bottom).
- There are no channels `T-24` to `T-27`.

The positions are not given in the files. The positions used in the FDS model are in `fds/Validation/TUS_Facade/FDS_Input_Files/TUS_devices.txt`.

Processing (checked against the July 2015 version of the files): each value at time *t* is the average of the 1 s samples from *t* − 29 s to *t*, that is, a trailing 30 s average (for *t* < 30 s, the samples from 0 s to *t*). The values are rounded to about five significant figures. This reproduces all values in the three files to within 0.05.

In `TUS_facade_I-1-2.csv` the temperatures at *t* = 0 are already well above ambient (for example, 135.5 °C for `T-22` and 126.2 °C for `T-28`). The other two files start near ambient.

### Hot gas layer

`TUS_facade_I-1-2_HGL.csv`, `TUS_facade_1-1-2-3_HGL.csv`, `TUS_facade_2-1-2-3_HGL.csv`, and the corresponding `_HGL.input` files

Added in January 2025 ("HGL files for TUS_Facade"). Each `.input` file gives the parameters of the reduction: two thermocouple trees, with five thermocouples at 0.220 m, 0.430 m, 0.855 m, 1.280 m and 1.490 m above the floor (columns 39 to 35 and 44 to 40 of the data file, that is, `T-32` to `T-28` and `T-37` to `T-33`), weights 0.5 and 0.5, data starting on row 3, ceiling height 1.7 m, and start time 0 s. This is the input format read by `fds/Utilities/Python/scripts/layer_height.py`.

The `_HGL.csv` files hold `Time` (s), `Height` (layer height, m), `T_lower` and `T_upper` (°C). Recomputing them from the 10 s temperature files with the method of `layer_height.py` (the method described in the HGL chapter of the FDS Validation Guide) reproduces the values to within 0.001. The values are written with six decimals.

## JIS A 1310 façade calibration test experimental Data Files

In this section, `Mean_temperature.csv` and `Mean_heat_flux.csv` refer to `Sun_FAM_2024_mean_temperature.csv` and `Sun_FAM_2024_mean_heat_flux.csv`. These files were added in August 2025 ("EXP: add Sun Fire and Materials 2024 data for JIS A 1310 facade"). The FDS Validation Guide describes them under "JIS Facade Experiments". The validation plots read the JIS facade data from the MaCFP repository (`Submodules/macfp-db/Wall_Fires/JIS_Facade/Experimental_Data/`), not from this folder.

#### Mean_temperature.csv
* The file contains the mean temperature measured at different HRR(600kW, 750kW, 900kW).
  X, Y and Z indicate the location of thermocouples.
  X is the distance from the facade surface (m).
  Y is the distance from the center of the opening parallel to the facade surface (m).
  Z is the distance from the upper edge of the opening in vertical direction (m).

The columns are `X(m)`, `Z(m)`, and `<HRR>kW(Y=<y>)` for the three HRRs and Y = 0, 0.2275 and 0.405 m, in °C.

#### Mean_heat_flux.csv
* The file contains the mean heat flux on the facade surface measured at different HRR (600kW, 750kW, 900kW).
  Heat flux meters were located on the center line of the facade.
  Z is the distance from the upper edge of the opening in vertical direction (m).

The columns are `Z(m)` (0.9 m, 1.5 m, 2.0 m and 2.5 m) and `<HRR>kW(kW/m2)`.

#### Notes
The experiments were conducted three times by shifting the position of the thermocouples (Y=0, 0.2275, 0.405). In each experiment, the gas flow rate was increased every 5 minutes (0-5 minutes: 600 kW, 5-10 minutes: 750 kW, 10-15 minutes: 900 kW).  The temperature was measured using a two-thermocouple probe, and the **reported data is corrected for radiation**. The experimental data shows the mean value for the last 3 minutes of each 5 minute period at each gas flow rate. The heat flux value is the mean value of the three experiments.

#### References
1. Sun, X., Yoshioka, H., Noguchi, T., Nishio, Y., Ohmiya, Y., Hayakawa, T., Zhou, B., Large eddy simulations fire modeling of JIS A 1310 façade calibration test with respect to sidewall, Fire & Materials  48 (2024) 411-425.
