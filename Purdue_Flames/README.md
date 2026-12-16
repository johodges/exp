# Purdue Flames

The FDS Validation Guide cites the following sources for these data:

> Y. Xin, J.P. Gore, K.B. McGrattan, R.G. Rehm, and H.R. Baum. Fire dynamics simulation of a turbulent buoyant flame using a mixture-fraction-based combustion model. Combustion and Flame, 141:329–335, 2005.

> Y. Xin. A theoretical and experimental study of buoyant turbulent flames with emphasis on soot and radiation. PhD thesis, Purdue University, West Lafayette, 2002.

> X.C. Zhou and J.P. Gore. Experimental estimation of thermal expansion and vorticity distribution in a buoyant diffusion flame. Twenty-Seventh Symposium (International) on Combustion, Combustion Institute, Pittsburgh, 1998.

> X.C. Zhou. An experimental and theoretical investigation of flows induced by buoyant diffusion flames. PhD thesis, Purdue University, West Lafayette, 1999.

None of these is in this repository, and the repository does not record which figure or table each file came from.

The experiment is a 4.2 kW methane flame on a 7.1 cm diameter diffuser burner. The data are time-averaged radial profiles at several heights. Most files appear to be digitized from figures (see below). None is an instrument record.

## Files

The file names follow the pattern `7p1_cm_CH4_<quantity>_zd_<Z/D>.csv`. Here `7p1_cm` is the 7.1 cm burner, and `<Z/D>` is the height above the burner divided by the burner diameter, with `p` for the decimal point (for example `p07` = 0.07 and `1p41` = 1.41). Each file has one header row and two columns, radial position and value.

- `T`: mean temperature (°C) at Z/D = 0.07, 0.14, 0.70, and 1.41. Radius in m. The Validation Guide states that the mean temperatures were inferred from measured species concentrations by assuming an adiabatic flame, so they are a derived quantity, not a thermocouple measurement.
- `f`: mean mixture fraction at Z/D = 0.07, 0.14, 0.70, and 1.41, with radius in m. Also at Z/D = 0.21 and 0.28, but those two files have the radius in cm and different column headers (`Radial Distance (cm)`, `Mixture Fraction`).
- `u` and `w`: mean horizontal and vertical velocity (m/s) at Z/D = 0.28 to 0.85, along a diameter from −0.04 m to 0.04 m. That `u` is horizontal and `w` vertical is inferred from the FDS quantities they are compared with (`U_mean` and `W_mean`).
- `u`, `v`, `w`, `RMS_u`, `RMS_v`, and `RMS_w` at Z/D = 0.5: mean and root-mean-square velocity components (m/s) along a diameter from −0.034 m to 0.035 m.

## Processing

- The files were committed by R. McDermott (temperature and velocity, April 2013) and by a contributor named Ashish (mixture fraction and the Z/D = 0.5 velocity files, April–May 2013).
- The temperatures were first committed in K, with radius in cm. In April 2013 the radius was converted to m ("Changed units for temperature files from cm to m"). The temperatures were converted to °C by subtracting 273.15 ("Changed the experimental temperature data to degrees Celsius").
- In the original `T_zd_p07` file the header read "Z/D = 0.14", the same as the `T_zd_p14` file. The header was changed to 0.07 in the °C conversion commit.
- In May 2013 the sign of every value in `v_zd_p50.csv` was reversed (commit `44fcf084e`, "Purdue flames, experimental data"). The reason is not recorded.
- The Z/D = 0.5 velocity files were added with the message "Added data radial profiles of mean and RMS of velocity from 3D PIV data". Their regular radial spacing of about 2.4 mm is consistent with a PIV vector grid. Their source publication is not recorded.

## Notes

- Several files appear to be digitized from figures. This is inferred from the data:
  - In `T_zd_p07` the original values in K are multiples of 1000/61 K (for example 311.4754 = 19 000/61).
  - The values in `u_zd_p28` are multiples of about 0.0065 m/s.
  - In both of these files the radial positions are round numbers (1 mm to 5 mm steps).
  - The `f_zd_p21` and `f_zd_p28` files have irregular radial positions with six significant figures.

  This pattern is typical of a curve read off a plot. Which figures were used is not documented.
- The FDS validation plots use the `T`, `f`, `u`, and `w` files at Z/D = 0.07 to 1.41, and `RMS_u` and `RMS_w` at Z/D = 0.5. They do not use `f_zd_p21`, `f_zd_p28`, `u_zd_p50`, `v_zd_p50`, `w_zd_p50`, or `RMS_v_zd_p50`.
