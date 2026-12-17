# Lattimer Corridor Ceiling

The FDS Validation Guide cites the following paper for these data:

> B.Y. Lattimer, C. Mealy, and J. Beitel. Heat Fluxes and Flame Lengths from Fires Under Ceilings. Fire Technology, 49(2):269–291, 2013. doi:10.1007/s10694-012-0261-1.

The paper is not in the FDS validation test reports folder on Google Drive and was not available for this README, so no values have been checked against it.

According to the FDS Validation Guide, a propane sand burner (0.46 m × 1.15 m) was centered against the back wall at the end of a corridor 2.4 m long and 1.2 m wide, with its top 0.6 m or 1.1 m below the ceiling, at four HRRs each between 100 kW and 400 kW. The gauge heat flux to the ceiling (water-cooled gauges) and the gas temperature below it were measured at four distances from the back wall. The files were added in February 2025, first in a folder misspelled `Lattimer_Cooridor_Ceiling` ("add impinging jet data and McCaffrey spatial"), and renamed two days later. The commit messages do not say where the numbers came from.

## Summary of the eight tests

`lattimer_ceiling_summary.csv`:

- A header row and a units row.
- `Test` (1 to 8), `HRR` (kW), `H` (m, distance from the burner surface to the ceiling: 1.1 m for Tests 1–4, 0.6 m for Tests 5–8).
- `GHF0.29`, `GHF0.89`, `GHF1.51`, `GHF2.12`: gauge heat flux to the ceiling (kW/m²) at 0.29 m, 0.89 m, 1.51 m and 2.12 m from the back wall.
- `TGAS0.29` to `TGAS2.12`: gas temperature (°C) at the same distances.

The values are identical to Table "Lattimer fire impinging on a corridor ceiling experiments" of the FDS Validation Guide, which gives the distances as 0.3 m, 0.9 m, 1.5 m and 2.1 m.

## Heat flux profiles for plotting

`lattimer_test1_avg.csv` to `lattimer_test8_avg.csv`: `x` (m) and `HF_gauge` (kW/m²), with a units row. Each file holds the four `GHF` values of one test from the summary file. `x` is −0.29, −0.89, −1.51 and −2.12 m: the distance from the back wall, with the sign of the x axis of the FDS model. These files were made for the validation plots (added in February 2025, "add summary data file" and "updates for lattimer corridor").

## Time history of Test 8

`lattimer_400kW_0p6m.csv`: Test 8 (400 kW, 0.6 m), 0 s to 300 s every 10 s.

- `Time (sec)`, `GHF0.3` to `GHF2.1` (gauge heat flux, kW/m²) and `TGas0.3`, `Tgas0.9`, `Tgas1.5`, `Tgas2.1` (gas temperature, °C). The units are not stated in the file and are inferred from the summary file.
- The heat fluxes jump between 60 s and 80 s and fall after 240 s, so the burner was on from about 65 s to about 245 s (inferred).
- At t = 0 the gas temperatures are 60 °C to 84 °C and falling.

Averaging this record from 130 s to 230 s gives the Test 8 row of the summary file to within 0.3 % (for example, 152.3 kW/m² against 152.5 kW/m², and 1144 °C against 1144 °C). The averaging period actually used for the summary is not documented, and the averaging records of the other seven tests are not in the folder.
