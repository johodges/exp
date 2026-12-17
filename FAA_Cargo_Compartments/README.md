# FAA Cargo Compartments

This folder holds two unrelated sets of measurements, both from the FAA William J. Hughes Technical Center: tests in the forward cargo compartment of a Boeing 707 (`TestCase*_FAA_EXPDATA.csv`), and tests in the cabin overhead area of a Boeing 747-SP (`FAA_2018_747_TC_EXPDATA.csv` and `FAA_B747_*_AVE.csv`).

For the Boeing 707 tests, the FDS Validation Guide cites the following reports:

> J. Suo-Anttila, W. Gill, C. Gallegos and J. Nelsen. Computational Fluid Dynamics Code for Smoke Transport During an Aircraft Cargo Compartment Fire: Transport Solver, Graphical User Interface, and Preliminary Baseline Validation. Report DOT/FAA/AR-03/49, Federal Aviation Administration, October 2003.

> J. Suo-Anttila, W. Gill, A. Luketa-Hanlin and C. Gallegos. Cargo Compartment Smoke Transport Computational Fluid Dynamics Code Validation. Report DOT/FAA/AR-07/27, Federal Aviation Administration, July 2007.

> D. Blake. Development of a Standardized Fire Source for Aircraft Cargo Compartment Fire Detection Systems. Report DOT/FAA/AR-06/21, Federal Aviation Administration, May 2006.

The Blake report is in the FDS validation test reports folder on Google Drive as `FAA_Cargo_Compartments_Test_Report.pdf`. The two Suo-Anttila reports are not on the Drive. Which report the numbers in the `TestCase` files come from is not recorded.

The Boeing 747 tests are described in:

> H. Guo, E.S. Oztekin, S. Crowley, P. Scrofani and R.E. Lyon. Modeling of Hidden Fire in Aircraft Overhead Area. Report DOT/FAA/TC-18/14, Federal Aviation Administration, April 2018.

It is on Google Drive as `FAA_E1747_Lyon_Modeling_of_Hidden_Fire.pdf`, and the FDS inputs for the 747 cases (`fds/Validation/FAA_Cargo_Compartments/FDS_Input_Files_GEOM`) give it in their `TITLE`. This report is not in the FDS bibliography.

None of the files is a raw instrument record. The `TestCase` files are averaged temperature rises and converted light transmissions and gas concentrations. `FAA_2018_747_TC_EXPDATA.csv` is averaged and shifted to a 20 °C baseline, as described in the Guo et al. report. The `FAA_B747_*_AVE.csv` files are 10 s averages of 1 s records whose origin is only partly documented.

## Boeing 707 tests 1 to 3: TestCase1_FAA_EXPDATA.csv, TestCase2_FAA_EXPDATA.csv, TestCase3_FAA_EXPDATA.csv

The first row gives the column names and the second the units. `Time` (s) runs from 0 to 300 s at 1 s intervals. The fire locations of Tests 1, 2 and 3, and the positions of the ceiling thermocouples, beams and heat flux gauges, are drawn in the figure labeled `FAA_Cargo_probe_locations` in the Ceiling Jet chapter of the FDS Validation Guide.

- `TC1` to `TC40`: ceiling thermocouples, about 4 cm below the ceiling (Validation Guide). Unit row `Avg. K`.
- `TCT1(1')` to `TCT4(4')`: thermocouples at 1 ft to 4 ft; the FDS inputs put the corresponding devices at 0.30, 0.61, 0.91 and 1.22 m above the floor. Unit row `Avg. K`.
- `TW1`, `TW2`: ceiling surface temperatures at the two locations marked A and B in the Validation Guide figure. Unit row `Avg. K`.
- `HF1o`, `HF2o`: heat flux to the ceiling at A and B (kW/m²). The Validation Guide says that heat flux and surface temperature were measured at A and B. Which gauge is at which location is inferred from the numbering.
- `LT_Fwd`, `LT_Mid`, `LT_Aft`: light transmission (%/m) of three beams across the compartment near the ceiling. `LT_High`, `LT_Med`, `LT_Low`: three beams at one position along the compartment and at three heights, named "Cargo Smoke High/Mid/Low" in the original file. The FDS inputs place the beams 1.30 m (`Fwd`, `Mid`, `Aft`) and 1.02, 0.74 and 0.33 m (`High`, `Med`, `Low`) above the floor.
- `K_Fwd`, `K_Mid`, `K_Aft`, `K_High`, `K_Med`, `K_Low`: extinction coefficient (1/m) of the same six beams, computed from the `LT_*` columns (see the history below).
- `Mid Pan CO`, `Mid Pan CO2`, `Aft Pan CO`, `Aft Pan CO2`, `TC36 CO`, `TC36 CO2`: CO and CO₂ volume fractions (mol/mol) at gas probes in the middle and aft ceiling pans and at thermocouple 36.

Every temperature, heat flux and gas column is zero at t = 0, and the CO₂ values start at 0 rather than at an ambient level. They are therefore changes from the value at t = 0 (inferred). The units row says `Avg.`, but the files do not say what was averaged. The Blake report presents its B-707 resin-block data the same way: an average of three tests, with the value at time zero subtracted. No document links these three files to those tests, though, and Blake used only two fire locations.

Processing recorded in the git history (all by K. McGrattan):

- Mar 29, 2013, files added ("Add FAA_Cargo_Compartments"). The original units were % light transmission per foot (`Avg. % LT/ft`), ppm, and W/m².
- Apr 8, 2013 ("Misc edits to FAA Cargo cases"): the gas columns were divided by 10⁶ (ppm to mol/mol), and `HF1o` and `HF2o` were divided by 1000 (W/m² to kW/m²).
- Apr 11, 2013 ("Latest FAA Cargo results"): the light transmission columns were renamed `LT_*` and converted from %/ft to %/m, T_m = 100 (T_ft/100)^(1/0.3048), and written with two decimals. This was checked by repeating the conversion: every value agrees within 0.005. Blake defines percent light transmission per foot as 100 (I/I₀)^(1/D), with D the path length in feet; the Validation Guide defines %/m the same way with L in meters. Values slightly above 100 (e.g. 100.33 at t = 0 for `LT_Mid` in Test 1) come from the original values above 100 %/ft.
- Nov 22, 2026 (`cf709ed76`, "Add Extinction Coefficient"): the six `K_*` columns were appended, with unit row `1/m` and four decimals. They equal −ln(T/100), with T the `LT_*` value, and are 0 where T is above 100 (13, 40 and 21 values in Tests 1, 2 and 3). Recomputed from the `LT_*` columns they agree within 0.0003 1/m, the error expected from the two-decimal rounding of `LT_*`. The same commit rewrote some `LT_*` values without trailing zeros (100.00 became 100) but changed no value.

Between 2013 and 2026 the files were only moved, in August 2016, from `Validation/FAA_Cargo_Compartments/Experimental_Data` to this folder.

`NaN` marks missing values, carried over from the original files:

- In all three tests, all six gas columns are `NaN` from 293 s to 300 s.
- In Tests 2 and 3, the `Mid Pan` and `TC36` gas columns are `NaN` throughout.

`FDS_validation_dataplot_inputs.csv` plots the following columns of these files against FDS: `TC1`–`TC40`, the CO and CO₂ columns, the six `LT_*` columns, `TW1`, `TW2`, `HF1o` and `HF2o`. The `TCT` columns are not plotted.

## Boeing 707 test 4: TestCase4_FAA_EXPDATA.csv

Same layout as Tests 1 to 3. `Time` (s) runs from 0 to 180 s at 2 s intervals. The columns are:

- `TC1` to `TC45` (unit row `Avg. K`).
- `LT_Fwd`, `LT_Mid`, `LT_Aft`, `LT_5ft` (%/m).
- `Fwd Pan CO`, `Aft Pan CO`, `TC5 CO`, `Fwd Pan CO2`, `Aft Pan CO2`, `TC5 CO2` (mol/mol, written with six decimals).

It was added on Mar 29, 2013, with the original names (`5' Smoke`, `Avg CO Fwd pan (ppm)` and so on) in %/ft and ppm. On Apr 16, 2013 ("Add Test 4 for FAA_Cargo") the same conversions to %/m and mol/mol were applied; checked by repeating them. The compartment, fire location and instrument positions of Test 4 are not documented. No FDS input or dataplot line uses this file.

## Boeing 747 overhead area: FAA_2018_747_TC_EXPDATA.csv

Ceiling temperatures (°C) in the cabin overhead area of the Boeing 747-SP test article, for an 11 kW propane burner at the forward location of the Guo et al. report. The burner center was 1.25 m from the front panel and 2 m from the near edge. The file was added by R. McDermott on Apr 5, 2018 ("add 747 2018 exp data").

There is one header row, `t (s)`, `TC 1` … `TC 58`, and no units row. `t` runs from −61 s to 300 s at 1 s intervals, so t = 0 is ignition. `TC 24` is missing; why is not recorded. According to the report:

- `TC 1` to `TC 50` were laid on the ribs 5 cm below the insulated ceiling.
- `TC 51` to `TC 58` are on two trees on either side of the burner, four thermocouples each, the top one 5 cm below the ceiling and the others 15 cm apart. Tree B is `TC 55`–`TC 58`.

The report describes the processing: the temperatures in the 60 s before ignition were averaged as a baseline and shifted to 20 °C, and the three repeat tests were averaged. The file is consistent with this. The mean of every column over −60 s to −1 s is 20.00 °C within ±0.03 °C.

Spot check against Figure 13 of the report (test curves, read by eye): at 300 s the file gives 82.1 °C (`TC 18`), 71.9 °C (`TC 20`), 67.5 °C (`TC 22`) and 53.3 °C (`TC 46`), all in agreement with the plotted curves.

No dataplot line uses this file.

## Boeing 747 overhead area: FAA_B747_Front11kw_AVE.csv, FAA_B747_Front5.5kw_AVE.csv, FAA_B747_Rear11kw_AVE.csv

Temperatures (°C) at the same 58 thermocouple positions. The tests are:

- `Front11kw`: 11 kW burner at the forward location.
- `Front5.5kw`: 5.5 kW burner at the forward location.
- `Rear11kw`: 11 kW burner at the rear location.

The first row gives the names (`Time`, `T1` … `T58`; `T01` … `T58` in the rear file) and the second the units (`s`, `C`). `Time` runs from 0 to 330 s (`Front11kw`, `Rear11kw`) or 350 s (`Front5.5kw`) at 10 s intervals.

History and processing:

- On Oct 16, 2019, GitHub user hqguo uploaded these files as `.xlsx` and `.csv` at 1 s intervals ("updated B747 fire tests"). The `.xlsx` files were deleted the same day. They can be read from commit `e737ab9ca` of the exp repository. Each has a single sheet of numbers with no formulas or comments, and holds the same values as the uploaded `.csv` (differences below 10⁻⁷ °C). So they do not record how the data were averaged.
- Later that day K. McGrattan reduced the files ("FAA Cargo: Reduce file size"). Each value at t = 0, 10, 20 … s is the mean of the 1 s values from t − 9 s to t, rounded to 0.1 °C; at t = 0 it is the single value at 0 s. This was checked by repeating the reduction from the uploaded files: all values agree exactly.

The temperatures are not shifted to a baseline. They start near 27.8 °C in the two forward tests and 22 °C in the rear test, the ambient temperatures used in the corresponding FDS inputs. Time 0 is not ignition: in the uploaded 1 s data, the first thermocouple to rise more than 2 °C above its starting value does so at 34 s (`Front11kw`), 45 s (`Front5.5kw`) and 39 s (`Rear11kw`). The ignition time is not recorded.

In the rear test, `T01` and `T44` are `NaN` throughout; they were `NA` in the uploaded file.

The suffix `AVE` suggests averages over repeat tests, but this is not documented. The Guo et al. report describes full-scale tests only for the 11 kW forward case. It says that the rear burner location was simulated but not yet tested, and it does not mention a 5.5 kW fire. The source of `FAA_B747_Front5.5kw_AVE.csv` and `FAA_B747_Rear11kw_AVE.csv` is therefore not documented.

`FAA_B747_Front11kw_AVE.csv` is not a re-baselined copy of `FAA_2018_747_TC_EXPDATA.csv`. The temperature rises at 290 s agree at some positions (`T18`: 62.6 °C, against 63.6 °C in the 2018 file) and differ at others (`T22`: 36.8 °C, against 47.7 °C).

The FDS inputs in `fds/Validation/FAA_Cargo_Compartments/FDS_Input_Files_GEOM` model these three configurations and a rear 5.5 kW case, for which there are no data. No dataplot line uses any of the 747 files.

## Notes

- Despite the folder name, the Boeing 747 data are from the cabin overhead area of a 747-SP test article, not a cargo compartment.
- The Experiment chapter of the FDS Validation Guide describes only the Boeing 707 and DC-10 cargo compartments and the plastic resin fire source. It does not mention the 747 tests.
- `FDS_validation_dataplot_inputs.csv` has six lines that read the `K_*` columns of `TestCase1`–`TestCase3_FAA_EXPDATA.csv` (plots `FAA_Cargo_Compartments_Test_n_Ceiling_Extinction` and `..._Cargo_Extinction`). These plots are not used in the Validation Guide.
