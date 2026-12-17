# NIST Composite Beam Experiments

These data are taken from the following reports:

> S. Ramesh, L. Choe, M. Seif, M. Hoehler, A. Sauca, W. Grosshandler, M. Bundy, Y. Bao, M. Klegseth, G. Chen, J. Reilly, and B. Glisic. Compartment Fire Experiments on Long-Span Composite-Beams with Simple Shear Connections, Part 1: Experimental Design and Beam Behavior at Ambient Temperature. NIST Technical Note 2054, National Institute of Standards and Technology, Gaithersburg, Maryland, October 2019.

> L. Choe, S. Ramesh, M. Hoehler, M. Seif, M. Bundy, J. Reilly, and B. Glisic. Compartment Fire Experiments on Long-Span Composite-Beams with Simple Shear Connections, Part 2: Test Results. NIST Technical Note 2055, National Institute of Standards and Technology, Gaithersburg, Maryland, November 2019.

The reports are in the FDS validation test reports folder on Google Drive as `NIST_Composite_Beam_Test_Report_Part_1.pdf` and `NIST_Composite_Beam_Test_Report_Part_2.pdf`.

Four 12.8 m composite floor beams were loaded mechanically and heated by a natural gas fire of about 4000 kW in a compartment in the Large Fire Laboratory at NIST. `NIST_CB_Test_n.csv` holds Test *n*, for *n* = 2 to 5, which Table 1 of Part 2 names CB-DA, CB-DA-SC, CB-SP, and CB-SP-SC. Test 1 (CB-DA-AMB) was at ambient temperature and is not included. The files are instrument records with a 15 s interval. They were committed in May 2019. The commit messages do not say how they were obtained.

## Test files

- The first row holds the channel names and the second row the units (s, kW/m², °C, kW). Data start on row 3.
- Time is measured from burner ignition, which the report uses as the time origin ("test time recorded after the burner ignition"). The records start at 0 s and have a 15 s interval. `HRRburner` exceeds 100 kW by 15 s (30 s in Test 2).
- `HRRburner` is the heat release rate of the burners and `HRR` is the heat release rate from calorimetry (kW). The validation plots use `HRRburner`.
- `TCC1` to `TCC16` are the gas thermocouples described in the FDS Validation Guide.
  - `TCC1` to `TCC8` are 0.8 m below the slab and are used for the HGL comparison.
  - `TCC9` to `TCC16` are 2.5 cm and 23 cm below the ceiling and are used for the ceiling jet comparison.
  - In Test 5, the Validation Guide describes `TCC11` to `TCC15` as steel beam temperatures.
- `PT1` to `PT3` are plate thermometers.
- `TCs_k` is thermocouple *k* at beam Section *s* (1 to 8): steel deck, concrete, and steel temperatures.
- `TCE_k`, `TCW_k`, `STCk`, `PTn_gas`, and `HeatFlux_Gardon` are other channels. The files do not say what they measure, and they are not used in the validation plots.

A spot check against Part 2 of the report confirms the time base and the tests:

- The mean of `HRRburner` from 15 min to 30 min is 3946 kW to 3968 kW in all four tests. Table 1 gives a fire load of 4000 kW.
- `HRRburner` falls below 100 kW at 65.8 min in Test 4 (CB-SP) and 72.8 min in Test 5 (CB-SP-SC). The report states that the thermal loading of these specimens was removed at 65 min and 73 min.

## Changes made in this repository

The files were first committed on May 3, 2019, and replaced on May 6, 2019 (commit "New NIST Composite Beam data").

- The replacement removed columns that are not used in the validation plots. It removed 61, 55, 19, and 24 columns from Tests 2 to 5, for example `WaterTempSE`, `ColETop1`, `RotETemp`, `LTMidTemp`, `FBGTopTemp`, `VD3Temp`, and some section thermocouples (`TC8_11` to `TC8_15`, and so on).
- Test 5 was shortened from 17040 s to 12945 s.
- Three values of `HeatFlux_Gardon` and one value each of `TCE_2` and `TCE_3` in Test 5, between 960 s and 990 s, differ slightly from the first version.

The commit message does not explain these changes. The remaining values are unchanged.
