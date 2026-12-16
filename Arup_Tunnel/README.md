# ArupFire Tunnel Fire Experiments

These data are associated with the following paper:

> G. Vigne and J. Jönsson. Experimental Research – Large-Scale Tunnel Fire Tests and the use of CFD modelling to predict Heat Flux and Thermal Behavior. International Congress on Fire Protection and Life Safety in Buildings and Transportation Systems, Santander, Spain, October 2009.

The paper is in the FDS validation test reports folder on Google Drive as `Arup_Tunnel_Fire_Test_Report.pdf`. The title printed on the paper ends "to predict Thermal Behaviour".

The paper shows ceiling temperatures only as profiles along the tunnel at 60 s, 120 s, 180 s, 240 s and 300 s. It does not contain the time histories in this folder. The origin of `FSB2009_Test_1.csv` to `FSB2009_Test_5.csv` is not documented. They were added in March 2011 with the commit message "Commit Arup_Tunnel."

## Experiments

As stated in the paper:

- After three preliminary tests, five tests were run in April 2009 in a tunnel of 50 m² cross section at La Ribera del Folgoso, Spain.
- The fuel was heptane in a 1 m × 2 m pan. The heat release rate was calculated from the load-cell mass loss with a heat of combustion of 44.3 MJ/kg. The average peak was 5.3 MW.
- There were 15 thermocouples at ceiling height, spaced every 2 m from the fire, and plate thermometers 4 m from the fire at heights of 2.5 m and 3.5 m.

## Ceiling temperatures

`FSB2009_Test_1.csv` to `FSB2009_Test_5.csv` each hold one test.

- Row 1 gives the distance (m) of each column from the fire: −8, −6, −4, −2, 0, 2, 4, 6, 8. Row 2 is the header. There is no units row.
- `time` (s) runs every 10 s from 0 to 500 s (Test 1), 350 s (Test 2), 360 s (Test 3) and 510 s (Tests 4 and 5).
- `Tl01` to `Tl09` are the ceiling gas temperatures (°C, to 0.1 °C) at these distances, in order.

The validation plots use only Test 5. They pair the columns at equal distances on either side of the fire: `Tl04`/`Tl06` at 2 m, `Tl03`/`Tl07` at 4 m, `Tl02`/`Tl08` at 6 m and `Tl01`/`Tl09` at 8 m.

## Notes

- The paper labels its five tests "Test n.3" to "Test n.7". The 60 s profiles in Fig. 13 of the paper are consistent with `FSB2009_Test_k` being Test n.(k+2). For example, the Test n.7 curve peaks at about 285 °C at the fire, where `FSB2009_Test_5.csv` gives 271.5 °C at 60 s. This correspondence is inferred, not documented.
- Column `Tl05` (0 m) of `FSB2009_Test_2.csv` is identical to `Tl05` of `FSB2009_Test_1.csv` at all 36 times from 0 s to 350 s. No other column is repeated between the files. The files have been this way since they were added. The correct values for Test 2 are not available. Test 2 is not used in the validation plots.
- The paper lists 15 thermocouples; the files have 9 columns. The plate thermometer data are not in this folder.
