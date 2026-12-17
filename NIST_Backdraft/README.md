# NIST Backdraft experiments

Two zone initialization file provided by [Ryan Falkenstein-Smith](https://github.com/rlfalken/Backdraft_Modeling/blob/main/Backdraft_Two_Zone.csv).

Boundary between zones is taken at 39.25cm height.

## Source

The data come from methane and propane backdraft experiments in a compartment. The FDS Validation Guide has no section on them, and the FDS bibliography has no entry for a test report. The only source in this folder is the file below. It was copied from the GitHub repository `rlfalken/Backdraft_Modeling` and committed here in August 2022 (commit "NIST Backdraft : Add Two Zone initialization file").

The file is not a measurement record. It holds the pre-opening state of the compartment for each test condition, already reduced to two uniform zones.

## Backdraft_Two_Zone_init.csv

There are ten rows, one per test condition:

- `Fuel` is methane or propane.
- `Fire_Size_kW` is 16.7 kW, 25 kW, or 37.5 kW.
- `Fuel_Flow_Time_s` is the duration of the fuel flow (s).

For each zone there is a temperature, `Upper_Temperature_C` and `Lower_Temperature_C` (°C), and volume fractions of fuel, O2, CO2, CO, H2O, and N2, `Upper_X_*` and `Lower_X_*`. The values are given to as many as 10 significant figures, as computed.

A description file in the source repository, `Backdraft_Two_Zone_CSV_Description.txt`, states that the zone temperatures and gas fractions are averages taken before the door is opened. It does not say which instruments were averaged, over what time window, or how the zone boundary was chosen. None of this is recorded in this repository either.

The file matches the version of `Backdraft_Two_Zone.csv` added to the source repository on July 26, 2022 (commit `d685fb6`, "Added Two Zone Data"). It was checked against the fuel, fire size, flow time, temperature, and fuel fraction columns of all ten rows.

## Use in FDS

`Validation/NIST_Backdraft/FDS_Input_Files/Build_Input_Files/build_input_files.py` in the fds repository reads this file. It writes the zone temperatures and volume fractions into `&INIT` lines of the input files. The upper zone spans 0.3925 m to 0.99 m and the lower zone 0 m to 0.3925 m. The N2 columns are not used.

## Notes

- The source file has been revised several times since July 2022, with commit messages such as "Found and corrected error" (November 2022) and "Found Error in CSV FIle" (January 2023). The current version gives different values for several conditions than the copy here. For example, for methane at 25 kW and 360 s the upper-zone temperature is 141.56 °C there and 150.50 °C here, and the upper-zone fuel fraction is 0.0953 there and 0.161 here. This copy has not been updated.
- The current source file also lists ignition times, backdraft probabilities, gravity current velocities and heights, flame exit times, and total heat release for each condition. None of these are in this folder.
