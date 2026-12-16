# CERTEC Diesel Pool Fires

The FDS Validation Guide cites the following papers for these experiments:

> M. Muñoz, E. Planas, F. Ferrero and J. Casal. Predicting the emissive power of hydrocarbon pool fires. Journal of Hazardous Materials, 144:725–729, 2007.

> B. Rengel, C. Mata, E. Pastor, J. Casal and E. Planas. A priori validation of CFD modelling of hydrocarbon pool fires. Journal of Loss Prevention in the Process Industries, 56:18–31, 2018.

The tests are also described in Section 4.1.4 of the following report, which documents the Sandia model validation database (a spreadsheet) for fires at LNG facilities:

> A. Luketa. Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2). SAND2026-19311, Sandia National Laboratories, Albuquerque, New Mexico, April 2026.

None of these documents is in the FDS validation test reports folder on Google Drive. The two papers could not be obtained for this review, so the values have not been checked against them. SAND2026-19311 describes the tests but tabulates no temperature, heat flux or flame length data. Where the values were taken from is not documented. All files hold steady averages. There are no time histories.

The Centre for Studies on Technological Risk (CERTEC) burned diesel oil in concentric circular pools at the Can Padró training center near Barcelona. The repo has the five diesel tests in the Validation Guide table. In the file names, `NN_DM` is the test number and the pool diameter in m: 01_D3, 04_D3, 14_D4, 10_D5 and 07_D6. The wind speeds, ambient temperatures and radiometer distances are in that table.

## Centerline temperature (`CERTEC_NN_DM.csv`)

`z` is the height (m) and `T` the temperature (°C) on the pool centerline. The second header row gives the units. SAND2026-19311 describes five thermocouples on a vertical rake at the center of the plume. The heights 2.84, 3.96, 5.53, 6.96 and 11.01 m are the same in every test.

In `FDS_validation_dataplot_inputs.csv` the rows for these files are switched off (`s`). They are not plotted in the Validation Guide.

## Heat flux and flame length (`CERTEC_NN_DM_rad.csv`)

- `HF_wide`: heat flux (kW/m²) at a single wide-angle radiometer.
- `L_F`: flame length (m).

The second header row gives the units. The file has two rows, at `Time` = 20 s and 30 s, with identical values. The time column is not a measurement.

SAND2026-19311 adds the following:

- The radiometer's view angle was not reported.
- Its database takes the heat flux from Figure 8(c) of Rengel et al. It does not use Figure 6(b) of that paper, whose values are derived rather than measured.
- The flame length came from the infrared camera, with 330 °C taken as the flame boundary.

Whether the values here were taken from the same figure is not documented.

## History

All files were added in June 2026 (commit "CERTEC Pool Fires").

## Notes

- In `CERTEC_10_D5.csv` the temperature at 11.01 m (83.6 °C) equals the value at 2.84 m, while the values in between fall to 43.0 °C. This may be a copying error.
- In `CERTEC_01_D3.csv` all temperatures are below 28 °C, and the value at 6.96 m (9.6 °C) is below the ambient temperature of 12 °C given in the Validation Guide table. Test 01_D3 had the highest wind speed (2.39 m/s).
