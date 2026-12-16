# Pool Fires

This folder holds reference values for several liquid pool fire and evaporation cases. They come from three sources. The FDS Validation Guide ("Pool Fires" section) cites them as follows.

The burning rates of six liquid fuels are a compilation:

> D.T. Gottuk and D.A. White. Liquid Fuel Fires. In SFPE Handbook of Fire Protection Engineering, 5th edition, Springer, New York, 2016.

The water evaporation measurement in the ASTM E2058 fire propagation apparatus is reported in:

> M.M. Khan, A. Tewarson, and M. Chaos. Combustion Characteristics of Materials and Generation of Fire Products. In SFPE Handbook of Fire Protection Engineering, 5th edition, Springer, New York, 2016.

The two VTT heptane pool fires are described in:

> T. Sikanen and S. Hostikka. Modeling and simulation of liquid pool fires with in-depth radiation absorption and heat transfer. Fire Safety Journal, 80:95–109, 2016.

The VTT heptane fires were also run as the hall tests of the following report:

> S. Hostikka, M. Kokkala, and J. Vaari. Experimental Study of the Localized Room Fires, NFSC2 Test Series. VTT Research Notes 2104, Technical Research Centre of Finland, Espoo, 2001.

That report is in the FDS validation test reports folder on Google Drive as `VTT_Large_Hall_Test_Report.pdf`.

Boiling temperatures at 1 atm taken from [NIST webbook](https://webbook.nist.gov/)

`Pool_Fires_Exp.csv` and `Pool_Fires_Tboil.csv` are reference values from a handbook and from the WebBook, written as constant lines. `ASTM_E2058_Water_Evap.csv` appears to be digitized from a figure. `VTT_Heptane_MLR.csv` is a reduced experimental record.

## Burning rates of liquid fuels

`Pool_Fires_Exp.csv` holds one constant burning rate per fuel, in kg/(m²·s), for acetone, benzene, butane, ethanol, heptane, and methanol. Each value is written at two times, 200 s and 400 s, so that it plots as a horizontal line against the FDS mass loss rate.

The Validation Guide attributes the values to Gottuk and White. It notes that the pan sizes behind them are not given, which is why the FDS simulations assume a 1 m square pan.

The file was added in 2011. In November 2014 (commit `78a9869df`, "New results for Pool Fires") three values were changed:

- acetone from 0.035 to 0.040
- benzene from 0.079 to 0.087
- butane from 0.073 to 0.078

The time span was also changed from 60–600 s to 200–400 s. The reason for the new values is not recorded.

## Boiling temperatures

`Pool_Fires_Tboil.csv` holds the boiling temperature (°C) of each fuel, from the NIST Chemistry WebBook. The values are written at 200 s and 1000 s. The validation plots compare them with the FDS pool surface temperature, including that of the VTT heptane cases.

Butane is listed as 0.00 °C, the same value as the fuel property table in the Validation Guide.

The file was added in August 2018. In May 2021 its end time was extended from 400 s to 1000 s ("extend time for Tboil curve").

## Water evaporation in the ASTM E2058 apparatus

`ASTM_E2058_Water_Evap.csv` holds the evaporation rate of water under a 50 kW/m² external heat flux:

- `Time` (s) runs from 9.8 s to 1123 s.
- `MLRPUA` is the evaporation rate per unit area. The units are not stated in the file. They are kg/(m²·s), inferred from the magnitude (about 0.019 at steady state) and from the FDS output it is compared with.
- `Sat Temp` is 100 °C in every row. The validation plots use it as the reference for the water surface temperature.

The time values are irregular and have up to six significant figures, which indicates that the curve was digitized from a figure. The source figure is not identified beyond the Validation Guide citation of Khan, Tewarson, and Chaos. The file was added by R. McDermott in September 2019.

## VTT heptane pool fires

`VTT_Heptane_MLR.csv` holds the mass loss rate per unit pool area, in kg/(m²·s), of two heptane pool fires:

- `MLR BE1` is a 1.17 m diameter pool (1.07 m²).
- `MLR BE2` is a 1.6 m diameter pool (2.0 m²).

The pool areas are taken from the plot labels in `FDS_validation_dataplot_inputs.csv` and the Validation Guide. Row 1 of the file holds units and row 2 the column names. The time step is 15 s, from 0 s to 525 s.

The file was added by S. Hostikka in September 2018 with the message "Add VTT hall test heptane burning rates". The Validation Guide states that the measured rates are averages of two or three individual experiments.

The VTT report says the hall tests used 1.07 m² pools in Tests 1–2 (fire type 1) and 2.0 m² pools in Tests 3–5 (fire type 2). Figure 29a of the report plots the average burning rate (kg/s) of each fire type, so the columns appear to be these averages divided by the pool area. The report gives a 1 s measurement interval, so the 15 s values have been resampled or averaged, by a method that is not documented. The labels `BE1` and `BE2` are not explained.

## Notes

- Spot check against Figure 29a of the VTT report:
  - `BE1` × 1.07 m² gives 0.046–0.049 kg/s over most of the burn, ending near 420 s. Fire type 1 in the figure is about 0.047–0.049 kg/s and ends at about the same time.
  - `BE2` × 2.0 m² gives 0.082–0.086 kg/s, ending near 390 s. Fire type 2 in the figure is about 0.08–0.085 kg/s.
- `MLR BE2` is slightly negative (−0.0013) at 405 s and is 0 from 480 s. These values at burnout are left as they are.
- This folder is not related to the former `NIST_Pool_Fires` and `Hamins_Methanol` folders. Their data were moved to the MaCFP database in 2019 (commits `7a925c635` and `f037433c5`).
