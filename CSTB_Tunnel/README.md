# CSTB Tunnel Experiments

These experiments are described in the following references:

> R. Meyrand. Étude sur l'usage de brouillards d'eau en milieu tunnel – Travail en réduction d'échelle. PhD thesis, École Nationale Supérieure de Mécanique et d'Aérotechnique, Poitiers, France, 2009.

> E. Blanchard, P. Fromy, P. Carlotti, P. Boulet, S. Desanghere, J.P. Vantelon and J.P. Garo. Experimental and Numerical Study of the Interaction Between Water Mist and Fire in an Intermediate Test Tunnel. Fire Technology, 50:565–587, 2014. doi:10.1007/s10694-013-0323-z

Neither reference is in the FDS validation test reports folder on Google Drive, and neither was checked against the data.

The two files hold the measured records of Tests 2 and 27. The data were first committed in 2011 by Elizabeth Blanchard of CSTB. The current files were added in 2020 with the commit message "Add CSTB_Tunnel data"; the origin of this second version is not documented.

## Experiments

As stated in the FDS Validation Guide:

- The tunnel was 43 m long with a semi-circular cross section of about 4 m². The fire was 17.5 m from the upstream opening.
- Tests 2 and 27 were chosen because neither had back-layering. The longitudinal velocity was about 2.2 m/s in Test 2 and 3.1 m/s in Test 27.
- Both tests used a 0.5 m² heptane pool. The heat release rate was deduced from the mass loss rate in Test 2, and from both the mass loss rate and oxygen consumption calorimetry in Test 27. The heat release rate is not in these files.
- In Test 27, a water mist system was activated manually 300 s after ignition.

## Test records

`CSTB_Tunnel_Test_2_EXP.csv` and `CSTB_Tunnel_Test_27_EXP.csv`:

- Row 1 is units (`s`, `C`, `kW/m2`). Row 2 is the header.
- `Time` (s) runs every 20 s, from 0 to 620 s (Test 2) and 0 to 660 s (Test 27).
- `TmDDNN` and `TpDDNN` are gas temperatures (°C) upstream (`m`) and downstream (`p`) of the fire. `DD` is the distance from the fire (m) and `NN` identifies the thermocouple within the array at that position. The Validation Guide gives this convention with the older labels, for example `T+2411`.
- `FM-07NN` and `FM+07NN` are heat fluxes (kW/m²). By the same convention they are 7 m upstream and downstream of the fire (inferred). Test 2 has eight gauges and Test 27 has seven. The Validation Guide lists radiative heat flux among the measurements; the files do not say whether the values are radiative or total.
- Values are given to about 8 significant figures.

The validation plots use the downstream thermocouples at 4 m, 8 m, 12 m and 24 m (`Tp04..`, `Tp08..`, `Tp12..`, `Tp24..`).

## History

- 2011: first version, with values to 0.1 °C and labels such as `T+2411` and `FM-702`. The heat flux labels were changed to the form `FM-0702` later in 2011.
- 2013: the files were removed.
- 2020: the current files were added, with full precision.
- 2025: the temperature labels `T-` and `T+` were renamed `Tm` and `Tp` (commit message "EXP: remove - and + from header names"). The heat flux labels still contain `-` and `+`.

## Notes

- Test 2 in the current file agrees with the 2011 version to within its rounding (0.05 °C).
- Test 27 in the current file has two more rows (640 s and 660 s) than the 2011 version. Four columns differ from the 2011 version: `Tp1208`, `Tp2403` and `Tp2408` at all times, and `Tp2416` from 0 s to 280 s. For example, `Tp2408` rises from 18 °C to 102 °C in the 2011 version and from 13 °C to 37 °C in the current one. The reason is not recorded, and it is not known which version is correct. `Tp2416` is used in the validation plots.
