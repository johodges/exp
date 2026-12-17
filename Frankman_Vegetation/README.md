# Frankman Vegetation Experiments

These data are taken from the following paper:

> D. Frankman, B.W. Webb, B.W. Butler and D.J. Latham. Fine Fuel Heating by Radiant Flux. Combustion Science and Technology, 182:215–230, 2010.

At Brigham Young University, small samples of excelsior and pine needles were suspended 15 cm, 25 cm, 35 cm and 45 cm from a 23 cm by 15 cm ceramic burner (radiative heat flux about 37 kW/m²). Small thermocouples measured their steady-state temperatures (Validation Guide). `frankman.csv` holds one steady-state value per sample type and distance, not a time history. The repositories do not record where in the paper the values came from.

## `frankman.csv`

The columns are `Time` (s) and twelve value columns named `<fuel><d>`, where `<d>` is the distance from the burner in cm and `<fuel>` is `SmEx` (small excelsior), `LgEx` (large excelsior) or `Pine` (Ponderosa pine needles). The fuel names are inferred from the column names and the sample types listed in the Validation Guide.

The values are whole degrees. The units row reads `C`, and the validation plots label them as the temperature rise (°C), which fits their range of 9 °C to 98 °C. Each value is written twice, at t = 0 and t = 100 s, so that it plots as a horizontal line against the simulated temperature history.

The validation plots use the `SmEx` and `LgEx` columns. The `Pine` columns are not used.

The file was added on May 1, 2018, in a folder named `Vegetation` (`0788151c5`). The folder was renamed `Frankman_Vegetation` on April 25, 2022. On December 11, 2025, the quote marks around the column names were removed (`74792c765`). The values have not changed.
