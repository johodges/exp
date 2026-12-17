# Backward Facing Step

These data are taken from the following report:

> S. Jovic and D.M. Driver. Backward-Facing Step Measurements at Low Reynolds Number, Re_h = 5000. NASA Technical Memorandum 108807, NASA Ames Research Center, Moffett Field, California, February 1994.

The report is not in the FDS validation test reports folder on Google Drive.

The measurements are of turbulent flow over a rearward-facing step of height h = 9.8 mm at a free-stream velocity U_o = 7.72 m/s (Re_h = 5000). `Expt_data.txt` is the ASCII data file distributed by D. Driver (cover letter dated May 25, 1994), which states that its tables replicate those of the NASA report. `backward_facing_step_data.csv` is transcribed from that file for use with FDS.

## Expt_data.txt

The file contains a cover letter, a sketch of the geometry, the flow conditions, and ten tables:

- Table 1: integral boundary-layer parameters at six stations
- Table 2: skin friction coefficient, Cf, along the bottom wall
- Tables 3 and 4: pressure coefficient, Cp, along the bottom and top walls, referenced to the wall static pressure at x/h = −5.2 (the flow conditions section gives −5.1)
- Tables 5 to 10: profiles of U, V (m/s) and the Reynolds stresses uu, vv, −uv (m²/s²) versus distance from the wall, y (mm), at x/h = −3.12, 4, 6, 10, 15 and 19

x is measured from the step; the reference velocity is measured at x/h = −3.05.

## backward_facing_step_data.csv

The columns are copied from Tables 2, 3 and 5 to 8 of `Expt_data.txt`, with the values unchanged. Each group has its own abscissa, and shorter columns are padded with empty cells.

- `Cf-x/h`, `Cf`: Table 2, all 18 points.
- `Cp-x/h`, `Cp`: Table 3, the bottom wall, all 30 points. The top-wall values (Table 4) are not included.
- `z X`, `U X`, `W X`, `uu X`, `ww X`, `uw X`: the profile at x/h = X, for X = −3, 4, 6 and 10 (Tables 5 to 8). `z` is the table's y (mm), `W` is V (m/s), `ww` is vv and `uw` is −uv (m²/s²); that is, the column named `uw` holds the positive quantity −uv as tabulated. The profile labeled −3 is Table 5, at x/h = −3.12.

Tables 1, 4, 9 and 10 (x/h = 15 and 19) are not used.

The values were checked against `Expt_data.txt` for all four profile stations and the Cf and Cp columns; they agree exactly.

## Notes

- In Tables 5 and 6 the last two y values are 29.10 mm and 28.80 mm, which are out of order; Tables 7 to 10 have 38.80 mm (or 38.75 mm) in the last row. The csv file keeps 28.8 as given in the source.
- The plotting script `fds/Utilities/Python/scripts/Backward_Facing_Step.py` converts `z` from mm to m, adds the step height to `z` for the x/h = −3 profile (which is measured upstream of the step), normalizes velocities by U_o = 7.72 m/s and stresses by U_o², multiplies the FDS `uw` by −1 to compare with −uv, and shifts the FDS Cp curve so that its last point matches the last measured Cp. It draws error bars of ±0.0005 on Cf. These operations are applied at plot time and are not stored in the file.
- The FDS Validation Guide describes the flow as Re = 5100 at a free-stream velocity of 7.2 m/s; the data file gives Re_h = 5000 and U_o = 7.72 m/s.
- The files were added by R. McDermott in October and November 2013 (`Expt_data.txt` on Oct 25, 2013, the csv file on Nov 6, 2013, "add organized experimental data").
