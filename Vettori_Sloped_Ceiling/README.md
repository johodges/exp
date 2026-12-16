# Vettori Sloped Ceiling Experiments

These data are taken from the following report:

> R.L. Vettori. Effect of Beamed, Sloped, and Sloped Beamed Ceilings on the Activation Time of a Residential Sprinkler. NISTIR 7079, National Institute of Standards and Technology, Gaithersburg, Maryland, December 2003.

The report is in the FDS validation test reports folder on Google Drive as
`Vettori_Sloped_Ceiling_Sprinkler_Report.pdf`.

72 experiments (36 configurations, each run twice) were conducted at NIST with four quick-response
residential pendent sprinklers under a flat, 13° or 24° ceiling, smooth or beamed, with a methane
burner following a slow or fast t² ramp in the detached, wall or corner position. All 72 are in the
repository. The temperature records appear to be converted from the original data files (the
report has no appendix of tabulated time histories; its tables give only activation times and
temperatures at activation). The activation times and the test matrix come from a table,
`Vettori_Sloped_Guide.csv`, whose origin is not documented.

## Experiments: `Vettori_Sloped_NN.csv`

`NN` (01–72) is the experiment number used in the report (Tables 6–8) and in the column
`Test # Report` of `Vettori_Sloped_Guide.csv`, which gives the configuration of each experiment.

- `TIME` (s), at 1 s intervals, starting at 1 s (0 s in Experiment 38). The records end between
  67 s and 3500 s.
- `TC_n_k` (°C): the vertical thermocouple array next to sprinkler *n* (1–4). The report (Section
  2.1) says each array had five thermocouples, 25, 150, 300 and 600 mm below the ceiling and one
  1.5 m above the floor (1.52 m in the report's tables); `k` = 1–5 is assumed to follow that order.
  The column now named `TC_n_1` was headed `SPK_n` in the files as first committed; the headers were
  changed on 2010-07-22 (commit 3f0ca987c).
- The time origin appears to be ignition. This is inferred: the temperatures start at ambient and
  rise within about 10 s, and in most experiments the temperatures at the sprinklers peak within a
  few seconds of the first activation time in `Vettori_Sloped_Guide.csv`, which is measured from
  ignition. The report says the gas was shut off when the first sprinkler activated.
- The bi-directional probe velocities at the sprinklers (Section 2.1) are not included.

## Test matrix: `Vettori_Sloped_Guide.csv`

One row per experiment:

- `Test # Report`: experiment number in the report. `Test # Book`: a second numbering, not
  explained.
- `Ignition Time` (s) and `Time Elapsed 1`–`4` (s): times of ignition and of the activation of
  sprinklers 1–4, apparently on the clock of the original data file. `NaN` means the sprinkler did
  not activate.
- `Activation 1`–`4` (s) = `Time Elapsed k` − `Ignition Time` (checked for every entry).
- `Data File` and `Data Date`: name (e.g. `100.Dat`) and date (May–June 2002) of the original data
  file.
- `Type`: configuration code — slope (`F` flat, `13`, `24`), surface (`S` smooth, `O` obstructed or
  beamed), growth (`F` fast, `S` slow), burner (`D` detached, `W` wall, `C` corner).
- `Ambient Temperature` (°C).

The file was added on 2010-07-26 by Taylor Myers (commit fae3ce1e5). Its source is not documented.

## Activation times: `Vettori_Sloped_Ceiling_Act.csv`

`Time-NN-k` is the activation time (s) of sprinkler *k* in Experiment *NN* (126 values). The values
are identical to `Activation 1`–`4` in `Vettori_Sloped_Guide.csv`. `Act` = −1 is not a measurement;
it is the abscissa at which the activation times are plotted
(`fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`). The file was created on 2012-10-18
(commit 5f27ff8a0, mcgratta, "Overhaul Vettori Sloped cases").

## Notes

- Tables 6–8 of the report list only the first sprinkler to activate in each experiment, to 1 s.
  68 of the 72 agree with the earliest activation in this folder. The four that do not:
  - Experiment 40: the report gives sprinkler 2 at 222 s; the files give sprinkler 1 at 222 s and
    sprinkler 2 at 235 s. In `Vettori_Sloped_40.csv`, `TC_1_1` falls from 139 °C to 45 °C between
    222 s and 225 s, which supports sprinkler 1.
  - Experiment 58: the report gives 45 s; the files give 46 s (sprinkler 2).
  - Experiment 59: the report gives sprinkler 2 at 140 s; the files give sprinkler 3 at 140 s
    (`Time-59-3`). In `Vettori_Sloped_59.csv`, `TC_2_1` falls from 115 °C to 50 °C between 140 s and
    142 s while `TC_3_1` does not, which supports sprinkler 2.
  - Experiment 67: the report gives sprinkler 2 at 174 s; the files give only sprinkler 1 at 231 s.
    In `Vettori_Sloped_67.csv`, `TC_1_1` falls from 125 °C to 44 °C between 231 s and 235 s and
    nothing happens near 174 s, which supports the files.
- In 2013 the data of two experiments were replaced: `Vettori_Sloped_38.csv` (commit 695fbe17c,
  "Fix Vettori_Sloped dataset") and `Vettori_Sloped_40.csv` (commit 1d1e90072, "Clean up Vettori
  Sloped plots and data"). The earlier `_40` file held part of the record that is now in `_38`,
  starting about 58 s after ignition.
- The data were first committed on 2010-07-20 by Taylor Myers (commit fa9bd8be7); the commit
  messages do not say how the original data files were converted.
