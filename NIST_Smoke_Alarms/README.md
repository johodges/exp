# NIST Home Smoke Alarm Experiments (Dunes 2000)

These data are taken from the following report:

> R.W. Bukowski, R.D. Peacock, J.D. Averill, T.G. Cleary, N.P. Bryner, W.D. Walton, P.A. Reneke, and E.D. Kuligowski. Performance of Home Smoke Alarms: Analysis of the Response of Several Available Technologies in Residential Fire Settings. NIST Technical Note 1455-1, National Institute of Standards and Technology, Gaithersburg, Maryland, February 2008.

The report is in the FDS validation test reports folder on Google Drive as `NIST_Smoke_Alarms_Test_Report.pdf`.

Smoke alarms were tested in a single-story manufactured home and a two-story home. The folder holds eight flaming chair and mattress tests in the manufactured home (SDC02, SDC05, SDC07, SDC10, SDC33, SDC35, SDC38, and SDC39). The time histories are instrument records, shortened in this repository. The alarm activation times are transcribed from tables in the report. Until September 2013 the folder was named `NIST_Dunes_2000`.

## Time histories

`NIST_Smoke_Alarms_SDCnn.csv` holds the instrument records of Test SDC*nn*. The first row holds the channel names and there is no units row.

- Time is in seconds. The records have a 2 s interval (5 s for SDC05) and start at 0 s to 2 s. The time base is that of the original records. Ignition is not marked, and no shift has been applied.
- `TCx_n` are the thermocouples of the tree at Station *x* (A to G). The validation plots compare `TCA_1` to `TCE_1` with the FDS ceiling jet temperatures. The FDS Validation Guide describes them as the highest thermocouple of each tree, 2 cm below the ceiling.
- The other columns are channel names from the original records: smoke meters (`SMx_n`), gas sampling (`GASx_n`), alarm and sensor outputs (`Ion1A`, `Pho1A`, `CO1A`, `Heat1A`, `Asp1A`, and so on), pressures, and the load cell (`Load`). They are not used in the validation plots.

The report states that all test data were published in electronic form as comma-separated files on `http://smokealarm.nist.gov/` and in companion NIST Reports of Test for the two homes. The commit history does not record which of these the files came from.

The files were added in June 2012 with a 10 s interval. They were replaced in February 2013 by records with a 2 s interval (commit "Update NIST Dunes 2000 exp. data; add two calibration tests"). In April 2013 (commit "Rework NIST Dunes activation time") they were cut to the first 167 s to 239 s. For example, SDC02 originally ran to 382 s and SDC38 to 1210 s. SDC39 was not cut.

## Activation times

`Activation_Times.csv` has a header row and one data row.

- The column `Act` holds −1. This is the value of the FDS control output that the plotting script compares with.
- Every other column, named `SDCnn-Typek`, holds the activation time (s) of one alarm. `Ion` is ionization and `Pho` is photoelectric. *k* is the alarm number and the station letter (for example `SDC02-Ion1A`).

The times are the values in the column headed "mid" of the "Individual Alarms" tables in the report, one table per test. A spot check of all 16 alarms of SDC02 (PDF page 300) matches. The tables also give "low" and "high" times, which are not used.

The times were first committed in September 2012 as one file per test of alarm state (0 or 1) at 1 s intervals, `Activation_Times_SDCnn.csv`. In October 2012 they were condensed into this single-row format, and in February 2013 alarms not used in the simulations were removed. An earlier version of `Activation_Times.csv` (June 2012) listed, for each test, the times of the first photoelectric, ionization, and heat alarms and of a telltale sprinkler. It was replaced and is no longer in the folder.

## Notes

- The FDS Validation Guide states that the load cell data were not reliable enough to give the heat release rate. The FDS inputs use *t*-squared fires whose growth parameters and start times were calibrated against the highest fire-room thermocouple. These calibrated values are listed in the Validation Guide. They are not measurements.
- Test SDC15 was removed in February 2013 because of failed ignition (commit message). Test SDC09 was removed in January 2013 because the bedroom door was closed (commit message). The smoldering tests were removed in September 2012.
- In the SDC02 table, the alarms marked with an asterisk (`Ion4B`, `Pho3B`, `Ion4D`, `Pho3D`) have no times. The table notes that the dual photo-ion units at locations B and D did not function. These alarms are absent from `Activation_Times.csv`.
