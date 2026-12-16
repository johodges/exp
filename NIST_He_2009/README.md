# NIST Helium Dispersion Experiments, 2009

These data are taken from the following report:

> W.M. Pitts, J.C. Yang, and M.G. Fernandez. Experimental Characterization of Helium Dispersion in a 1/4-Scale Two-Car Residential Garage. NIST Technical Note 1694, National Institute of Standards and Technology, Gaithersburg, Maryland, March 2011.

The report is in the FDS validation test reports folder on Google Drive as `NIST_He_2009_Test_Report.pdf`.

Helium was released for 1 h or 4 h in a 1.5 m × 1.5 m × 0.75 m enclosure with one or two small vents in the front wall. There are 18 tests. Each file holds the time histories of helium concentration at eight sensors and the differential pressure for one test. The files appear to be the data files distributed with the report, thinned to one record per minute.

## Test files

The file names follow the convention of the report, `ttttt_LL_VVV`, written with underscores instead of the report's hyphens:

- `ttttt` is the release duration (3600 s or 14400 s).
- `LL` is the release location: `LC` (lower center), `LR` (lower rear), or `UC` (upper center).
- `VVV` is the vent configuration: `SSV` (single small vent), `SLV` (single large vent), or `ULV` (dual upper and lower vents).

The columns are:

- `Time` (s).
- `Sensor #1` to `Sensor #8`, the helium volume percent (not fraction). Sensors #1 to #7 are the vertical array whose heights are given in Table 1 of the report. The location of sensor #8 changes from test to test and is given in Appendix A.
- `Pressure`, the differential pressure (Pa).

Appendix A of the report states that these quantities were distributed as one Excel file per test in `HeliumDispersionDataSets.zip`, at a NIST web address given in the appendix. The files in this folder have the same columns in the same order. They were committed in November 2012 under the report's hyphenated names and renamed in January 2013. The commit history does not record how the Excel files were converted.

The records here have a 60 s interval with values rounded to 0.01. The report states that the sensor outputs were averaged over 1 s before being saved. It is not recorded whether the 60 s values are samples or averages.

## Time base

Time is measured from the start of data collection, not from the start of the release. Appendix A states that the helium flow began 60 s after data collection began. The data agree: the concentrations are zero at 60 s and rise by 120 s.

The report's Table 3 gives times from the start of the helium flow. A spot check against Table 3 for Test 3600-LC-SSV:

- Sensor #1 reaches a maximum of 38.7 % at 5300 s in Table 3. In the file it reaches 38.73 % at 5340 s.
- At *t* = 3600 s Table 3 gives 35.0 %. The file gives 34.74 % at 3660 s.

## Changes made in this repository

In January 2013 (commit "Clean up some NIST_He data sets") six records were shortened. The commit message does not explain why. The cut points match the notes in Appendix A of the report:

- `3600_UC_SSV` and `14400_UC_SLV` end at 26400 s and 33120 s. Appendix A states that an air flow into the enclosure was started 22739 s and 18660 s after the helium flow was shut off. That is 26399 s and 33120 s from the start of data collection.
- `3600_LC_ULV`, `3600_LR_ULV`, and `3600_UC_ULV` were cut from 43260 s to 32460 s (32480 s for `3600_LR_ULV`). The report states that the nominal record is 9 h following the start of the helium flow.
- `3600_LR_SLV` was cut at 5100 s. Appendix A states that data collection was unexpectedly terminated 2148 s after the helium flow was shut off, which is about 5800 s. Before the cut, the record continued to 43260 s. At about 5200 s all eight sensors drop suddenly, for example from 41.5 % to 22 % at sensor #7, and the time step becomes irregular.

## Notes

- Appendix A states that the differential pressure was not recorded in Test 3600-LC-SLV, and that the first 35 s of sensor #1 were not recorded. That file starts at 1 s instead of 0 s. In Test 14400-LC-SLV the pressure is unavailable for the first 2462 s.
- The first row of several files (*t* = 0) has small nonzero readings, up to about 0.2 %, that fall to zero at 60 s.
- The validation plots compare Sensors #1 to #7 with FDS. The FDS input files start the helium release at *t* = 0, so the model time and the data time differ by 60 s. No shift is applied.
- Before 2013 this folder held three different files, `NIST_He_CaseB_Exp.csv`, `NIST_He_CaseC_Exp.csv`, and `NIST_He_CaseD_Exp.csv`, committed in 2009. They had columns headed by sensor height, volume fractions instead of percent, and times at roughly 200 s intervals. They were deleted in January 2013 when the current files were adopted. Their origin is not documented.
