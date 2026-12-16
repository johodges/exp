# Vettori Flat Ceiling Experiments

These data are taken from the following report:

> R.L. Vettori. Effect of an Obstructed Ceiling on the Activation Time of a Residential Sprinkler. NISTIR 6253, National Institute of Standards and Technology, Gaithersburg, Maryland, November 1998.

The report is in the FDS validation test reports folder on Google Drive as
`Vettori_Flat_Ceiling_Sprinkler_Report.pdf` (a scan without a text layer).

45 experiments were conducted at NIST in a 9.2 m × 5.6 m room with a 2.4 m ceiling, either smooth
(gypsum board) or obstructed by exposed joists, with four quick-response residential pendent
sprinklers and a methane burner following a slow, medium or fast t² ramp in the detached, wall or
corner position. All 45 experiments are in the repository. The time histories agree with the data
tables of Appendix B of the report but carry more digits and additional channels, so they appear to
come from the electronic data rather than from the printed tables. Their exact origin is not
documented.

## Experiments: `Vettori_Flat_Ceiling_Test_NN.csv`

`NN` is the experiment number of the report (01–45). Table 1 of the report gives the ceiling,
burner position and fire growth rate of each experiment. Experiments 4, 5, 9, 10, 14, 15, …, 44, 45
(the last two of each group of five) have the obstructed ceiling.

- `TIME` (s). The interval is about 7 s and irregular (e.g. 0, 6.13, 12.99, 19.72 s in Experiment 1),
  the same times as in Appendix B. Each record starts at 0 s with the room at ambient temperature
  (except Experiment 8, which starts at 5.7 s) and ends between 31 s and 233 s, around the time of
  the first sprinkler activation. The report does not state the time origin in the pages checked.
- `TC_n_kk` (°C): the thermocouple array next to sprinkler *n* (1–4). `kk` = 01–12 are the 12
  thermocouples at 0, 25, 50, 75, 100, 125, 150, 250, 350, 450, 550 and 900 mm below the ceiling
  (Section 2.1 of the report). The mapping is inferred by matching the values of Experiment 1 with
  Appendix B. For the obstructed ceiling the distances are measured as if the gypsum board were
  still in place (Appendix B).
- `BDP_n_0k` (m/s): ceiling jet velocity from the bi-directional probes at sprinkler *n* (1 or 2),
  `k` = 1–4 at 25, 75, 125 and 250 mm below the ceiling. Values are signed; the report does not say
  which direction is positive in the pages checked.
- `TC_B_01` to `TC_B_08` (smooth ceiling experiments; only `TC_B_01` to `TC_B_04` in Experiments 4
  and 5) and `BDP_n_0k_2` (smooth ceiling experiments) are not in Appendix B of the report and their
  meaning and units are not documented. `TC_B_08` reaches 780–1050 °C, and the `BDP_n_0k_2` values
  stay between 2.4 and 2.9 throughout every record.

Spot check: the Experiment 1 values at 6.1 s and 13.0 s (e.g. `TC_1_02` = 17.05 and 39.7,
`BDP_1_01` = −1.47, `BDP_2_01` = 1.19) agree with the Appendix B table (17.0, 39.7, −1.5, 1.2) to the
one decimal printed there.

## Activation times: `Vettori_Flat_Ceiling_Act.csv`

- `Time-n-k` is the activation time (s) of sprinkler *k* in Experiment *n*, to 0.1 s. Only sprinklers
  that activated have a column (68 in all).
- Table 1 of the report lists only the first sprinkler to activate in each experiment, rounded to
  1 s. All 45 first activations in the file agree with Table 1 after rounding. The 0.1 s values and
  the later activations are not in the pages of the report checked (Section 2.2 says the timers gave
  the activation time to within ±0.1 s); their source is not documented.
- `Act` = −1 is not a measurement. It is the abscissa at which the activation times are plotted
  (`fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`; inferred from that file).

## Notes

- Appendix B says that for the obstructed ceiling with the burner in the corner, velocities from two
  probes in the joist channels above the burner are also tabulated. These are not in the files for
  Experiments 34, 35, 39, 40, 44 and 45.
- The heat release rate profiles tabulated in the FDS Validation Guide (table "Heat release rate
  profiles for the Vettori experiments") are not in this folder.
- History: the experiment files and an activation-time file, `Activation_Times.csv` (the same values
  arranged one column per experiment, four rows for the four sprinklers, `NaN` where a sprinkler did
  not activate), were added on 2010-06-30 by Taylor Myers (commit 2fa328b01, "Commit Vettori and
  UL_SFPE files"). `Activation_Times.csv` was replaced by `Vettori_Flat_Ceiling_Act.csv` on
  2012-10-13 (commit a316d117f, mcgratta). The commit messages do not name the source of the data.
