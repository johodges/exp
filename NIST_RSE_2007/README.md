# NIST Reduced-Scale Enclosure (RSE) Experiments, 2007

These data are taken from the following report:

> M. Bundy, A. Hamins, E.L. Johnsson, S.C. Kim, G.H. Ko, and D.B. Lenhert. Measurements of Heat and Combustion Products in Reduced-Scale Ventilation-Limited Compartment Fires. NIST Technical Note 1483, National Institute of Standards and Technology, Gaithersburg, Maryland, 2007.

The report is in the FDS validation test reports folder on Google Drive as `NIST_RSE_2007_Test_Report.pdf`.

The experiments were natural gas, heptane, methanol, ethanol, toluene, and polystyrene fires in a 40 % scale ISO 9705 room. `NIST_RSE_2007_nn.csv` holds Test *nn* (Tests 1 to 16). Test 6.5 in Table 1 of the report is not included. Each file holds 30 s averages of the reduced data file for that test.

## Test files

The files are 30 s averages of the reduced ASCII data files of the report, one per test (for example `RSE1NG-data-2.csv` and `RSE4Heptane-data.csv`). Those files were committed to this folder in September 2016 and replaced by the averaged files in October 2016 (commit "Replace NIST_RSE_2007 experimental data with time-averaged values"). They can be recovered from commit `df55f53dd`. The commit history does not record who supplied them. NIST Technical Note 1603 (the FSE 2008 report) states in a footnote that the RSE data were available online at `http://www.fire.nist.gov/testdata/RSE/`.

- The first row holds the column names and the second row the units. The column names are the channel names of the reduced data files. Appendix C of the report describes them, with probe positions. Examples: `O2Rear`, `COFront`, `TRSampA` (rear aspirated sample thermocouple), `TD79CBB` (doorway bare-bead thermocouple, 79 cm), `VD20L` (doorway velocity), `HFR` (rear heat flux), `HRRcal` (calorimeter heat release rate), `H2ORear`.
- Time is measured from ignition. The report states that ignition was marked by an event channel and defined as time zero.
- The original records have a 5 s interval and start 100 s before ignition. The value at time *t* > 0 is the mean of the six records at *t* − 25 s, *t* − 20 s, …, *t*. The value at *t* = 0 is the mean of all records from −100 s to 0 s, which is the pre-ignition background.
- This averaging scheme is inferred by recomputing Tests 1, 6, and 13 from the original files. The commit message does not describe it.
- Values are rounded to four significant figures for gas fractions, 0.1 °C for temperatures, 0.01 kW/m² for heat fluxes, 0.01 m/s for velocities, and 0.1 kW for heat release rates.
- Missing or failed channels are `NaN`, as in the original files.

The report describes the processing that was done before these files were written:

- The gas analyzer and exhaust hood measurements were shifted in time to account for the sample transport delay. No correction was made for instrument response time.
- The exhaust flow was smoothed over 10 s, and the heat release rate was corrected for the flow calibration factor and oxygen analyzer drift.
- The species were measured dry and converted to a wet basis. The water vapor volume fraction (`H2ORear`, `H2OFront`) was not measured. It was estimated from the measured CO2 and CO and the hydrogen-to-carbon ratio of the fuel (Eq. 11 of the report), neglecting soot and unburned hydrocarbons.

## Notes

- A spot check against Table 1 of the report gives peak 30 s average values of `HRRcal` of 397.5 kW (Test 4), 401 kW (Test 15), and 363.8 kW (Test 16). Table 1 gives nominal pseudo-steady values of 375 kW, 375 kW, and 360 kW.
- The FDS Validation Guide uses only the tests with fires larger than 190 kW (Tests 1 to 7, 10, 11, 12, 15, and 16), because the smaller fires produced no significant CO.
