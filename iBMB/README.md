# iBMB Compartment Fire Experiments (ICFMP Benchmark Exercises 4 and 5)

These data are from two experiments conducted in the same concrete enclosure at the Institut für Baustoffe, Massivbau und Brandschutz (iBMB) of the Technical University of Braunschweig for the International Collaborative Fire Model Project (ICFMP). The CFAST Validation Guide cites them as:

> W. Klein-Heßling and M. Röwekamp. Evaluation of Fire Models for Nuclear Power Plant Applications: Fuel Pool Fire Inside a Compartment. Gesellschaft für Anlagen- und Reaktorsicherheit (GRS), Köln, Germany, May 2005.

> O. Riese and D. Hosser. Evaluation of Fire Model for Nuclear Power Plant Applications: Flame Spread in Cable Tray Fires. Revision 1, Gesellschaft für Anlagen- und Reaktorsicherheit (GRS), June 2004.

Neither report is in the FDS validation test reports folder on Google Drive or in the FDS bibliography.

`ICFMP4_Test_1.csv` is Test 1 of Benchmark Exercise 4 (kerosene pool fire) and `ICFMP5_Test_4.csv` is Test 4 of Benchmark Exercise 5 (cable tray fire with an ethanol pool). Both are time histories of the measured channels, plus the hot gas layer (HGL) temperatures and height. The files were added on January 12, 2018, by R. Peacock for CFAST verification and validation (commit `460913e`); the commit does not say where they came from.

These files are used only by CFAST (`Utilities/Python/CFAST_validation_dataplot_inputs.csv` in the cfast repository). FDS does not use them. The FDS iBMB cases were removed from the FDS validation suite in February 2014 (commit `d82e3c3`, "Remove iBMB").

## Column labels

The only header row contains channel labels of the form `Cnnn`. There is no units row. The first column is time (s), and the remaining columns are data channels. The files do not define the labels.

An earlier copy of the same two tests was added in June 2013 (commit `ef8e1ca`) as `Validation/iBMB/Experimental_Data/ICFMP_BE4_Test_1.csv` and `ICFMP_BE5_Test_4.csv`. That copy had channel names and units. It was deleted in February 2014 and can be read with `git show ef8e1ca:Validation/iBMB/Experimental_Data/ICFMP_BE4_Test_1.csv`. Comparing values gives the following correspondence:

`ICFMP4_Test_1.csv`: `C117` + *k* is column *k* of the 2013 file.

- `C117` time (s); `C118`–`C135` `M1`–`M18` (°C); `C136` `Tup` (°C); `C137` `Tlow` (°C); `C138` `Layer height` (m)
- `C139`–`C144` `M19`–`M24`; `C145` `TS(up)`; `C146` `TS(low)`; `C147`–`C181` `M25`–`M59`; `C182`–`C184` `M62`–`M64` (all °C)
- `C185`–`C188` `WS1`–`WS4` (kW/m²); `C189` `GV1` (kg); `C190`–`C200` `V1`–`V8`, `V11`–`V13` (m/s)
- `C201`–`C206` `GA1-O2`, `GA1-CO`, `GA1-CO2`, `GA2-O2`, `GA2-CO`, `GA2-CO2` (mol/mol); `C207`, `C208` `P1`, `P2` (Pa); `C209` `Combustion rate` (kg/s)
- `C217` and `C218` are not in the 2013 file. They hold nine points followed by `NaN`. `C217` increases irregularly from 0 to 1800, and `C218` rises from 0 to 3520 and then returns to 0. They appear to be a time (s) and heat release rate (kW) pair, independent of the time column. This is inferred, not documented.

`ICFMP5_Test_4.csv`: `C125` is time (s). `C126` (the 2013 channel `TP1`) is absent.

- `C127`–`C132` `TP2`–`TP7`; `C133`–`C167` `TR 1-1`–`TR 5-7`; `C168` `T_up`; `C169` `T_low` (all °C); `C170` `Layer height` (m)
- `C171`–`C184` `TW 1-1`–`TW 2-7`; `C185` `TW_up`; `C186` `TW_low`; `C187` `TE`; `C188`–`C192` `TB 2-1`–`TB 2-5`; `C194` `TB 4`; `C195`, `C196` `TWO 1`, `TWO 2` (all °C)
- `C197`–`C232` `TCO 1-1`–`TCO 4-9`; `C233`–`C268` `TCI 1-1`–`TCI 4-9`; `C269` `TH` (all °C)
- `C270`–`C274` `WS1`–`WS5` (kW/m²); `C275`, `C276` `GVP`, `GVC` (kg); `C277`–`C288` `DP 1-1`–`DP 5-3` (Pa); `C289` `PH` (Pa)
- `C290`–`C298` `GA 1-O2` to `GA 3-CO2`. These are volume fractions; the 2013 file gives them in vol-%.
- `C299` `RD` (m³/s); `C301`–`C303` `Centerline Plume 1-1`–`1-3` (m/s); `C304`–`C308` `Door 2-1`–`2-5` (m/s); `C310` `Exhaust duct` (m/s)
- `C311` `Combustion rate ethanol` (kg/s); `C312` `Combustion rate cable tray` (kg/s); `C313` `Comb. Heatrelease Exhaust duct` (kW); `C314` `Gin(Door)`, `C315` `Gout(Door)` (kg/s); `C317` `HeatLoss (Walls)`, `C318` `HeatFlow(Door)` (kW)

CFAST plots `C136` and `C138` (Test 1) and `C168` and `C170` (Test 4) as the HGL temperature and height. Neither the files nor the commits say how the HGL quantities were reduced.

## Notes

- Values are rounded to three significant figures. The 2013 copy has two decimal places. In `ICFMP5_Test_4.csv`, some values differ slightly from the 2013 copy: for example, `DP 1-1` is 0.838 rather than 0.84, and `HeatLoss (Walls)` is 0.00548 rather than 0.01. The 2018 files therefore came from a more precise source than the 2013 CSV files.
- `ICFMP4_Test_1.csv` is at 15 s intervals up to 600 s. After that, every other time value is 3 s later than in the 2013 copy (618, 648, …, 1788 instead of 615, 645, …, 1785), although the values in those rows are the same. As a result the time steps alternate between 18 s and 12 s.
- In `ICFMP4_Test_1.csv`, the first three values of `C138` (layer height) are 1.63, 1.62, and 3.11 m, where the 2013 copy has 5.7, 5.7, and 5.0 m. `C192`–`C197` (`V3`–`V8`) do not agree with the 2013 copy at all. The reasons for these differences are not documented.
- `ICFMP5_Test_4.csv` starts 120 s before the 2013 copy (`t` = −120 s) and runs to 6120 s at 10 s intervals.
- `C180` (`TW 2-3`) in `ICFMP5_Test_4.csv` is 10000 in every row (9999.99 in the 2013 copy). It is a placeholder for a channel without data.
