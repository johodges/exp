# BRE Spray Test for Radiation Attenuation

These data are taken from the following paper:

> J.V. Murrell, D. Crowhurst and P. Rock. Experimental Study of the Thermal Radiation Attenuation of Sprays from Selected Hydraulic Nozzles. In *Proceedings of the Halon Options Technical Working Conference*, pp. 369–378, University of New Mexico, Albuquerque, 1995. Also issued as Building Research Establishment PD 120/95.

The paper is not in the Google Drive folder. A copy is posted by NIST at <https://www.nist.gov/document/r0000237pdf>.

The Fire Research Station of BRE measured how much the spray from four hydraulic nozzles (A, B, C and D) attenuated the thermal radiation from a 1 m square gas-fired radiant panel. The panel ran at its normal setting, which the paper describes as approximately a black body at 900 °C. The heat flux meter was 4 m from the panel, and each nozzle was run at 1 bar to 8 bar. `BRE_Spray_Test.csv` is transcribed from Table 2 of the paper for nozzles A, B and D. `BRE_spray_Input_creator.xlsm` is the spreadsheet that was used to write the FDS input files. It holds no further measurements.

## `BRE_Spray_Test.csv`

The first row holds units and the second holds column names. There is one row per case, 24 in all.

- `case`: 1 to 24.
- `Nozzle`: 1, 2 and 3 are nozzles A, B and D of the paper. The plotting script `Utilities/Python/scripts/BRE_LEMTA_Sprays.py` in the fds repository uses this mapping (`Nozzle = ['A','B','D']`), and the values match the A, B and D blocks of Table 2. The hollow-cone nozzle C is not included. The reason is not recorded, and the Validation Guide only says that results from nozzles A, B and D are used.
- `Pressure` (bar): the operating pressure, 1 to 8 bar. Table 2 gives it in bar gauge.
- `Attenuation` (%): the percentage reduction of the measured radiation, (q₀ − q_s)/q₀ according to the Validation Guide. The paper says repeat measurements were made and the mean radiation was determined for each condition.
- `Flow` (L/min): the water flow rate. Table 2 gives it in ml/min, for example 350 ml/min is stored as 0.35.
- `dv_50` (µm): the volume median drop diameter, D_v0.5, measured with the Fire Research Station's Phase Doppler Analyser (PDA).
- `Speed` (m/s): the vertical component of the drop velocity, measured by PDA.

The paper does not say where in the spray the PDA measurements were made. The Validation Guide puts them 0.7 m below the nozzle.

All 24 rows agree with Table 2 of the paper. Table 2 is printed as one list for all four nozzles, and its flow, size and velocity columns are offset by one line from the pressure column in the extracted text. Read row by row, it gives exactly the values in the file (for example, nozzle A at 1 bar: 2.8 %, 350 ml/min, 268 µm, 1.2 m/s).

The file has not changed since it was added on March 16, 2010 (commit `cfd5d824d`, S. Hostikka), apart from an SVN property change in 2012 and the move from `Validation/BRE_Spray/Experimental_Data/` in August 2016.

`BRE_LEMTA_Sprays.py` reads the file without its two header rows. At plot time it plots `dv_50` and `Speed` against pressure for each nozzle, and plots the predicted attenuation against `Attenuation` on a scatter plot shared with the LEMTA data (`../LEMTA_Spray/LEMTA_Spray_Test.csv`).

## `BRE_spray_Input_creator.xlsm`

This is a VTT "Probabilistic Fire Simulator" Excel workbook. Its `Help` sheet gives the version as "Under development, December 2010", and its `Setup` sheet sets the project to `BRE_Spray` with 24 iterations, writing one FDS input per case. Sheet `Worksheet_B` lists the following for each case:

- the pressure and a K-factor, from which the flow rate is computed as K√p, reproducing the `Flow` column of the CSV;
- the spray angle;
- the parameters of the assumed power-law dependence of drop speed and diameter on pressure, including d = d(1 bar)·p^(−1/3).

Worksheet_B also has columns named `Speed` and `Diam`. These are not the Table 2 values: case 1, for example, has 1 m/s and 353 µm against 1.2 m/s and 268 µm in Table 2. Their origin is not documented. A short notes block on the sheet records sensitivity trials on spray angle and nozzle A speed.

The workbook was added on July 24, 2012 (commit `634b731e7`, "Fixing the input problems in BRE spray cases (Issue 1654)") and updated on May 10, 2013. Its binary content was stripped from the early history and put back on August 24, 2016 (commit `0281cfe1a`).

In November 2026 the workbook was replaced in the fds repository by `Validation/BRE_Spray/generate_bre_spray.py` (fds commit `dd6e39481b`). The `CONFIG["experiments"]` list in that script repeats the 24 rows of `BRE_Spray_Test.csv` exactly. Its nozzle parameters (`speed_F`, `speed_n`, `angle_deg`, `diameter_1bar_um`) are model inputs, not measurements.
