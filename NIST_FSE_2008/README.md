# NIST Full-Scale Enclosure (FSE) Experiments, 2008

These data are taken from the following report:

> A. Lock, M. Bundy, E.L. Johnsson, A. Hamins, G.H. Ko, C. Hwang, P. Fuss, and R. Harris. Experimental Study of the Effects of Fuel Type, Fuel Distribution, and Vent Size on Full-Scale Underventilated Compartment Fires in an ISO 9705 Room. NIST Technical Note 1603, National Institute of Standards and Technology, Gaithersburg, Maryland, 2008.

The report is in the FDS validation test reports folder on Google Drive as `NIST_FSE_2008_Test_Report.pdf`.

The experiments were natural gas, heptane, nylon, polypropylene, propanol, styrene, and toluene fires in an ISO 9705 room with a door 0.1 m to 0.8 m wide. The test files are the reduced data files of the report, one per test, with some channels edited by hand. They are named after the test, for example `ISOHept19.csv`. The `_HGL.csv` files hold hot gas layer height and temperatures calculated from the thermocouple trees in the test files.

## Test files

The files were committed in March 2009. Their column names are the data labels of the report (Tables 2.5 and 3.2). The report states that these labels are the column headings of the reduced data files, which were published online with the report at `http://www.fire.nist.gov/testdata/FSE`. The commit history does not record how the files were obtained.

- The first row holds the column names. There is no units row.
- Time (s) is measured from ignition. The report states that ignition was marked by an event channel and defined as time zero for the reduced data. The records start at −90 s and have a 5 s interval. A few files have occasional 6 s steps.
- The report describes the processing done before the files were written. The gas analyzer and exhaust measurements were shifted in time by the sample transport delays (Table 2.1). The heat release rate was corrected for the exhaust flow calibration factor and oxygen analyzer drift.
- The gas volume fractions (`O2Front`, `CO2Rear`, `COFront`, `UHRear`, and so on) are on a dry basis. The report states that the species are reported dry, and that the wet basis is used only to compute mixture fractions.
- Temperatures are in °C, heat fluxes in kW/m², and heat release rates in kW.
- `TRnnn` and `TFnnn` are the rear and front thermocouple trees, *nnn* cm above the floor. `TFSampPtRh` and `TRSampPtRh` are the thermocouples at the sampling locations. `O2Move` and similar columns are from the movable probe.
- `HRR2` is the calorimeter heat release rate used in the validation plots. `IHRR` is the "ideal" heat release rate from the burner fuel supply or mass loss.
- `ISONG1`, `ISONG2`, `ISONG3`, `ISOHept4`, and `ISOHept5` are from the first test series (2007). They have no thermocouple trees, no movable probe, and no load cell channels.

## Changes made in this repository

The files were edited after they were committed. None of the commit messages explains the edits.

- November 2013 (commit "latest NIST_FSE results and input files"): `O2Front` and `O2Rear` in `ISOHept4.csv` were shifted by the constants −0.014311 and −0.023074, so that they read 0.21 at the start of the record.
- June 2014 (commit "Rework NIST FSE 2008 cases and exp data"):
  - Segments of some channels were set to `NaN`:
    - `ISOHept22`: `O2Front` and `CO2Front` up to 945 s.
    - `ISOHept23`: most of `O2Front`.
    - `ISOHept27`: `O2Front`, `CO2Front`, and `COFront` after about 2315 s.
    - `ISOToluene29`: front gases after 1880 s.
    - `ISOHeptD12`: `UHFront` after 705 s.
    - `TFSampPtRh` in Tests 5, 22, 27, 28, and Toluene29, over parts of the record.
  - Short spikes or dropouts in `UHFront` and `UHRear` (Tests 23, 24, 27, 28, and Propanol30) and in `TFSampPtRh` (Test 5) were replaced by hand-entered values.
  - Negative `O2Rear` values in Test 23 were set to 0.
  - Pre-ignition values of `IHRR` in Tests 8, 9, Prop15, and Styrene16 were set to 0.
  - `ISONylon10.csv` was cut to 0 s to 1800 s.
- June 2014 (commit "More NIST FSE 2008 results"): a gap from 700 s to 735 s in `TF105` of `ISOHept26.csv` was filled with hand-entered values.

## Hot gas layer files

`ISOxxx_HGL.csv` holds `Time` (s), `Height` (m), the layer interface height, and `T_lower` and `T_upper` (°C), the lower and upper layer temperatures. There is one file for each test that has thermocouple trees. The files were committed in June 2014. They start at *t* = 0 and have the time base of the test file.

The values are calculated with the method of Janssens and Tran described in the "HGL Reduction Method" section of the FDS Validation Guide. The thermocouple heights are 0.03 m, 0.30 m, 0.60 m, 0.90 m, 1.05 m, 1.20 m, 1.35 m, 1.50 m, 1.80 m, 2.10 m, and 2.38 m, and the ceiling is 2.40 m.

- At each height the front (`TF`) and rear (`TR`) tree temperatures are averaged with equal weights.
- `T_lower` is the temperature of the lowest thermocouple.
- In `ISOHept26_HGL.csv` only the front tree is used, because the rear tree has long gaps.
- When a thermocouple used in the reduction is `NaN`, the layer values are `NaN`. This happens in Tests 25 and Toluene20.

This method and these inputs are inferred by recalculating every `_HGL.csv` file from its test file. The results agree to within 0.02 °C in temperature and 0.034 m in height. The larger height differences occur only in the first 10 s, when the temperature profile is nearly uniform. The same reduction is applied to the FDS results with the `_HGL.input` files in the out repository and `Utilities/Python/scripts/layer_height.py` in the fds repository.

## Notes

- `IHRR` holds spurious values of more than 10⁵ kW in `ISOHept19`, `ISOHeptD12`, `ISOPP18`, `ISOStyrene17`, and `ISOStyrene21`. `IHRR` is not used in the validation plots.
- A spot check against Figure 3.3 of the report (Test ISOHept9) confirms the source. `HRR2` is 1350 kW to 1490 kW and `IHRR` is 1700 kW to 1900 kW between 100 s and 400 s, as in the figure.
