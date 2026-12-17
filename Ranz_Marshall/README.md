# Ranz and Marshall Droplet Evaporation Experiments

These data are taken from the following paper:

> W.E. Ranz and W.R. Marshall. Evaporation from Drops, Part II. *Chemical Engineering Progress*, 48(4):173–180, March 1952.

The paper is not in the Google Drive folder, and none of the values were checked against it.

Ranz and Marshall measured the evaporation of single drops of water and benzene suspended in still or moving dry air. The files hold the evaporation rates of the tests in Tables 1 to 4 of the paper and the diameter history of the drop in Fig. 8. J. Floyd added all five files on February 18, 2020 (commit `dc47b1cef`, "Add Ranz-Marshall data"). The commit records nothing about how the values were obtained.

## Tables 1–4: `Ranz_Marshall_Table_1.csv` to `Ranz_Marshall_Table_4.csv`

Each file has two columns:

- `Test`: the test number within Table N of the paper. Tables 1 to 4 have 19, 9, 9 and 13 tests.
- `dD2dt`: the evaporation rate expressed as the rate of decrease of the squared drop diameter, in m²/s.

The units are not stated in the files. They are inferred from the FDS quantity the values are compared with (`dD2/dt`, m²/s) and from the plot label "Evaporation Rate (dD²/dt)".

The test conditions are not in these files. They are listed in the Validation Guide, in the table "Summary of Ranz and Marshall droplet evaporation experiments", and in the FDS inputs. The conditions are:

- Table 1: water drops in air near room temperature. Test 19 is in still air.
- Table 2: water drops in warm air, below boiling.
- Table 3: water drops in hot air, above boiling.
- Table 4: benzene drops in air near room temperature.

The Validation Guide says the simulated rate is computed from the time the drop takes to shrink to 350 µm, which it calls the minimum reported diameter. Whether the measured values were transcribed from rates tabulated in the paper, or computed from other tabulated quantities, is not documented. Values have two or three significant figures. Tests 5 to 8 of Table 3 are written in decimal notation (for example 0.000000053) and the others in exponent notation.

## Figure 8: `Ranz_Marshall_Time_Dep.csv`

This file gives the diameter (m) of a water drop evaporating in still dry air at 24.9 °C and 98 792 Pa (Validation Guide), against time (s). It has 24 points from 0 s to 712 s.

- **Header order.** The first row is the units row (`s,m`) and the second row holds the column names (`Time`, ` Diameter`, with a leading space). This is the reverse of the usual order. The dataplot configuration reads the names from row 2 and the data from row 3.
- **Digitizing.** The times are irregular and given to 7 to 10 significant figures, which suggests the curve was digitized from Fig. 8.
- **First point.** The first diameter, 1.048809 mm, is √1.1 mm to seven digits, which suggests the curve was read as D² and converted to D. The Validation Guide and the FDS input give the initial diameter as 1043 µm, 0.6 % smaller than this first point.
