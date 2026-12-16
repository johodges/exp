# NIST Reduced-Scale Enclosure (RSE) Experiments, 1994

These data are taken from the following report:

> N.P. Bryner, E.L. Johnsson, and W.M. Pitts. Carbon Monoxide Production in Compartment Fires: Reduced-Scale Enclosure Test Facility. NISTIR 5568, National Institute of Standards and Technology, Gaithersburg, Maryland, December 1994.

The report is in the FDS validation test reports folder on Google Drive as `NIST_RSE_1994_Test_Report.pdf`. It is a scanned document with no text layer. Page numbers below are the printed page numbers. Printed page *n* is page *n* + 13 of the PDF.

The experiments were natural gas fires of 25 kW to 600 kW in a 40 % scale ISO 9705 room. The only file, `NIST_RSE_1994.csv`, holds steady-state upper-layer gas concentrations and temperatures as a function of heat release rate. No time histories are in the repository. The concentrations were digitized from figures in the report. The origin of the temperatures is not recorded.

## Gas concentrations

`Front_X` and `Rear_X` are the volume fractions of species X (CO, CO2, O2, H2O) at the front and rear sampling probes, 10 cm below the ceiling. Each concentration column has its own heat release rate column (kW): `HRR_F_X` for the front values and `HRR_R_X` for the rear values. Each pair of columns is one set of points from a scatter plot. The columns have different lengths, and the shorter ones are padded with `NaN`.

- The points come from Figures 61 to 64 of the report (pages 95 to 98), which plot front and rear CO, CO2, O2 and H2O against heat release rate. The report states that each point is the average concentration recorded between 300 s and 900 s after ignition.
- The report gives percentages. The file holds volume fractions (percent divided by 100).
- The axis of Figure 61 is labelled CO concentration in vol. % (wet).
- The caption of Figure 64 describes the water concentrations as calculated, not measured.

The digitization is inferred from the irregular, non-monotonic heat release rates. A spot check against Figure 61 confirms the source. The largest front CO value in the file, 0.0363 at 408.5 kW, and the largest rear value, 0.0300 at 564.3 kW, match points in the figure.

The commit history shows that the CO and CO2 points were added in March 2009, the O2 points in April 2009, and the H2O points in November 2012.

## Temperatures

`Front_TC` and `Rear_TC` are gas temperatures (°C) at the front and rear of the enclosure. They are given against `HRR_F_TC` and `HRR_R_TC` for fires of 50 kW, 100 kW, 200 kW, 400 kW, 500 kW, and 600 kW. The rest of these columns are `NaN`.

The source of these values is not documented. The report has thermocouple tree profiles for the front and rear of the enclosure at these heat release rates (Figures 70 to 87). The 50 kW values, 412.5 °C at the front and 356.8 °C at the rear, are consistent with the 80 cm thermocouples in Figures 72 and 73. The FDS input files place the matching devices 0.80 m above the floor.

## Notes

- The temperature columns were replaced in July 2012 (commit "New input files for NIST RSE cases to include 3 resolution indexes"). The earlier version, added in March 2012, had only a rear temperature, for fires of 25 kW to 600 kW (235.6 °C to 914.7 °C). Those values agree with the steady temperatures in Figure 88, which shows the 80 cm thermocouple temperatures for fires of 25 kW to 600 kW. The reason for the change is not recorded.
- `Utilities/Python/scripts/NIST_RSE.py` in the fds repository reads only FDS output. It takes the last row of each simulation's device file to build an FDS table against heat release rate. It does not change the experimental data.
