# UL/NIST Vent Experiments

These data are associated with the following thesis:

> K.M. Opert. Assessment of Natural Vertical Ventilation for Smoke and Hot Gas Layer Control in a Residential Scale Structure. M.S. thesis, University of Maryland, College Park, 2012.

The thesis is in the FDS validation test reports folder on Google Drive as `UL_NIST_Vents_Opert_Masters_Thesis.pdf`.

The four files are the time records of the four fires, with column names changed and a hot gas layer reduction added. The thesis does not tabulate the time records; its Appendix B gives steady-state averages. The files were added in March 2013 (commit message "Add UL_NIST_Vents"); their origin is not documented.

## Experiments

As stated in the FDS Validation Guide:

- In 2012, NIST ran four natural gas burner fires at Underwriters Laboratories, Northbrook, Illinois, in a 6.1 m × 4.3 m × 2.4 m compartment with one door and one or two 1.2 m square ceiling vents.
- The vents were opened and closed during each fire, giving 31 quasi-steady intervals ("experiments"). The guide's table `UL_NIST_Table` lists the end time, heat release rate and number of open vents of each interval.
- The compartment had two vertical thermocouple arrays. The door and vents had thermocouples and bi-directional velocity probes. Only the thermocouple data are used in the validation study.

## Test records

`UL_NIST_Vents_Test_1.csv` to `UL_NIST_Vents_Test_4.csv` each hold one fire.

- Row 1 is the header. There is no units row. The units below are not stated in the files; they are inferred from the magnitudes and the original column names.
- `Time` (s) runs every 15 s. Test 1 ends at 4650 s.
- `T1-1` to `T1-8` and `T2-1` to `T2-8` are gas temperatures (°C) in the two thermocouple arrays. The original column names gave the depths below the ceiling: 25 mm, 305 mm, 610 mm, 915 mm, 1220 mm, 1520 mm, 1830 mm and 2130 mm for thermocouples 1 to 8.
- `Door_TC1` to `Door_TC10` and `Vent_TC1` to `Vent_TC10` are temperatures (°C) in the door and vent.
- `Door_V1` to `Door_V10` and `Vent_V1` to `Vent_V10` are velocities (m/s) in the door and vent. The original names had the prefix "Zero".
- `BFLCEIL`, `B3FTCEIL`, `B3FTFIRE`, `FLCEIL`, `DR3FTCEIL` and `DR3FTFIRE` are heat fluxes (kW/m²). The FDS input files use these names for heat flux gauges. The original names had the prefix "Smooth".
- `HRR` is the heat release rate (kW). The original name was "Heat Release Rate".
- `Height` (m), `T_lower` (°C) and `T_upper` (°C) are the hot gas layer height and temperatures.

## Hot gas layer

`Height`, `T_lower` and `T_upper` were added in March 2013 (commit message "More UL_NIST_Vents results"). They are reproduced, to 0.01 m and within 1 °C, by the method of Janssens described in the Validation Guide, applied to the average of arrays T1 and T2, with a ceiling height of 2.4 m and the thermocouple depths above (inferred).

The validation plots compare `T1-2`, `T2-2`, `T_upper` and `Height` averaged over the 60 s before the end of each interval. This averaging is done when the plots are made; it is not applied to the files.

## Notes

- In Test 1, `Vent_TC8` is NaN throughout, and `T1-5` to `T1-8` (1220 mm to 2130 mm below the ceiling) are NaN from 4410 s on. These values were removed in March 2013. The original values included overflow markers (`*******`) and readings such as −345.65 °C.
- Array T1 is the array near the burner. The thesis gives steady-state temperatures 0.03 m, 0.3 m and 0.6 m below the ceiling near the burner in its Appendix B, Tables 1-2, 1-3 and 1-4. The 120 s averages of `T1-1`, `T1-2` and `T1-3` before the end of each interval in Experiments 1 to 8 agree with these within 6 °C, except Experiment 8 at 0.03 m (643 °C in the file, 607 °C in the thesis) and at 0.3 m (542 °C and 531 °C).
- The thesis text layer misaligns the standard deviation columns of these tables, so the comparison used only the mean values.
