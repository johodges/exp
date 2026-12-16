# Bryant Doorway Velocity Measurements

These data are associated with the following papers:

> R.A. Bryant. A comparison of gas velocity measurements in a full-scale enclosure fire. Fire Safety Journal, 44:793–800, 2009. doi:10.1016/j.firesaf.2009.03.010

> R.A. Bryant. The application of stereoscopic particle image velocimetry to measure the flow of air into an enclosure containing fire. Experiments in Fluids, 47:295–308, 2009.

> R.A. Bryant. Evaluating practical measurements of fire-induced vent flows with stereoscopic PIV. Proceedings of the Combustion Institute, 2010.

None of the papers is in the FDS validation test reports folder on Google Drive, and the data were not checked against them.

The file names `EiF_Fig7.csv` and `FSJ_Fig6.csv` refer to figures in the Experiments in Fluids and Fire Safety Journal papers. The origin of `Bryant_Doorway_Experiment.csv` is not documented.

## Experiments

As stated in the FDS Validation Guide:

- The velocity was measured in the doorway of a standard ISO 9705 compartment for fires of 34 kW to 511 kW. The doorway was the only vent. The top of the doorway is 1.96 m above the compartment floor.
- Velocities were measured with bi-directional probes (BDP) and with particle image velocimetry (PIV). The PIV measurements cover only the lower two-thirds of the doorway, because the hot outflow could not be seeded well. The BDP measurements were up to 20 % greater than the PIV measurements in parts of the flow, so only the PIV data are compared with the model.

## Doorway velocity profiles

`EiF_Fig7.csv` was added in September 2009 with the commit message "Add Bryant experimental data".

- `Height` (m) runs from 0.02 m to 1.513 m on a regular 0.0196 m grid.
- `34kW`, `65kW`, `96kW`, `129kW`, `160kW`, `320kW` and `511kW` are the doorway centerline velocities (m/s, to 0.001 m/s) for each fire. Values are positive in the lower doorway and negative in the upper doorway, so inflow is positive (inferred). Heights above the measured range are NaN.

`FSJ_Fig6.csv` was added two days later with the commit message "Add Bryant FSJ data".

- `Height` (m) runs from 0.14 m to 1.82 m in steps of 0.14 m.
- `<HRR> BDP` and `<HRR> PIV` are the velocities (m/s, to 0.01 m/s) from the probes and from PIV for each of the seven fires. PIV values in the upper doorway are NaN.
- This file is not used in the validation plots.

`Bryant_Doorway_Experiment.csv` was added in April 2011 with the commit message "Misc commits."

- `Height` (m) runs from 0.02 m to 0.884 m on the same 0.0196 m grid as `EiF_Fig7.csv`, then from 0.891 m to 1.957 m in steps of 0.015 m.
- `34kW`, `65kW`, `129kW`, `160kW` and `320kW` are velocities (m/s) over the full height of the doorway, with no NaN. The value at 1.957 m is 0.

The validation plots use `Bryant_Doorway_Experiment.csv` for the 34 kW, 65 kW, 129 kW, 160 kW and 320 kW fires, and `EiF_Fig7.csv` for the 96 kW and 511 kW fires.

## Notes

- `Bryant_Doorway_Experiment.csv` and `EiF_Fig7.csv` agree only in the first 8 rows. Above that, the values differ slightly. For example, at 0.177 m in the 160 kW fire, `Bryant_Doorway_Experiment.csv` gives 1.023 m/s and `EiF_Fig7.csv` gives 0.998 m/s.
- `Bryant_Doorway_Experiment.csv` extends over the upper third of the doorway, above the range of the PIV data. The Validation Guide says only PIV data are used, so the source of these upper values is unclear.
