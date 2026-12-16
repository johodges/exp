# UL/NFPRF Sprinkler, Vent, and Draft Curtain Study

These data are taken from the following report:

> K.B. McGrattan, A. Hamins and D. Stroup. Sprinkler, Smoke & Heat Vent, Draft Curtain Interaction — Large Scale Experiments and Model Development. NISTIR 6196-1, National Institute of Standards and Technology, Gaithersburg, Maryland, September 1998.

The report is in the FDS validation test reports folder on Google Drive as `UL_NFPRF_Test_Report.pdf`.
The Validation Guide also cites D.T. Sheppard and D.R. Steppan, *Sprinkler, Heat & Smoke Vent, Draft
Curtain Project — Phase 1 Scoping Tests*, Underwriters Laboratories, May 1997, which is not in the
Drive.

In 1997, 22 heptane spray burner tests at 3.7–6.0 MW (Series I), 12 at 10 MW (Series II) and 5 cartoned
plastic commodity tests (P-1 to P-5) were conducted under a 30 m × 30 m ceiling at UL, Northbrook.
The thermocouple files of Series I appear to be original instrument records; the activation files
are transcribed from the report's tables and figures.

## Series I thermocouples: `UL_NFPRF_1_NN_TC.csv`

`NN` = 01–22 is the Series I test number (I-1 to I-22).

- `Time` (s), then one column per thermocouple channel, `1`–`104` (°C). The report (Section 3.1 and
  the caption of Figure 1) gives the channel layout: 1–42 hang in vertical arrays above burner
  positions A (1–9), B (10–20), C (21–31) and D (32–42); 43–49 run along the vent centreline;
  50–65 are near the sprinklers, 10 cm below the ceiling; 66–104 are 5 cm below the ceiling. The
  sprinkler positions in the report's figures are labelled with the channel number of the nearest
  thermocouple.
- The interval is mostly 4 s, with occasional 2, 3, 5 or 6 s steps. The report says the data were
  collected at a 2 s scan rate; how the files were thinned is not documented. Records start at 0 s
  or 2 s and end between 719 s and 898 s.
- Time is measured from ignition (inferred: the thermocouples above the burner rise within
  14–42 s, and the near-sprinkler thermocouples drop sharply, when wetted, at the activation times
  listed in the report, e.g. channel 56 between 62 s and 66 s in Test I-1, activation at 1:05).
- No channels are removed or replaced by `NaN`.
- The files were added on 2012-06-07 by Kristopher Overholt (commit 1a3cc3e69, "Add UL NFPRF Series I
  thermocouple data"); the commit message does not name the source. The report contains plots, not
  tables, of these records (Appendix A.2), so the files cannot be from the report.

No thermocouple records of Series II or the commodity tests are in the repository.

## Activation times of the first sprinklers

- `UL_NFPRF_Act_Times.csv` (Series I): `Time-n-c` is the activation time (s) in Test I-*n* of the
  sprinkler labelled with thermocouple channel *c*, for the four sprinklers around the burner.
  Test I-11 (no sprinklers) is not included; Test I-16 has three. The values are the times printed
  on the plan views of Figures 4–11 of the report, converted from min:s to s (checked against
  Figures 4 and 5).
- `UL_NFPRF_Act_Times2.csv` (Series II): `Time-n-c` is the first activation in Test II-*n*. All 12
  agree with the "First Activation" column of Table 2.
- `UL_NFPRF_Act_Times3.csv` (commodity tests P-1 to P-5): `Time-n-c` is the first activation. All 5
  agree with the "First Sprinkler Activation" row of Table 3.
- `Act` = −1 is not a measurement; it is the abscissa at which the activation times are plotted
  (`fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`).

These files were added by mcgratta on 2012-11-01 (commits 86447d012 and f9ddaca9f) and 2013-12-09
(commit 761aa0c8e).

## Number of activated sprinklers: `UL_NFPRF_Actuated_Sprinklers*.csv`

`Time` (s, 0–1000 at 1 s) and `ActN`, the cumulative number of activated sprinklers in test *N* of
Series I (`UL_NFPRF_Actuated_Sprinklers.csv`, 22 columns), Series II (`...2.csv`, 12 columns) and the
commodity tests (`...3.csv`, 5 columns). These are step functions built from lists of activation
times; the source of the lists is not documented. They were added in 2009 (commit 716df6932,
mcgratta), 2010 (commit e836a2d45, Taylor Myers) and 2013 (commit 761aa0c8e, mcgratta).

Comparison with the report:

- Series I: the first activation agrees with Table 1 in all 21 tests with sprinklers. The final
  count agrees with Table 1 except in I-9 (13 vs. 12), I-12 (13 vs. 14), I-15 (7 vs. 5) and I-17
  (6 vs. 4). In I-12 the two activations at 1:48 in Figure 4 are counted as one. In I-15 the file has
  activations at 542 s and 620 s that are not in Figure 4 or Figure 76; in I-16 it has one at 730 s
  instead of the one at 2:08 in Figure 4.
- Series II: final counts and last activation times agree with Table 2; the first activation is 2 s
  earlier than Table 2 in II-11 (60 s vs. 1:02) and II-12 (56 s vs. 0:58).
- Commodity tests: counts and first/last activations agree with Table 3 except the first activation
  of P-2 (98 s vs. 1:40) and the last of P-4 (200 s vs. 2:40).

## Notes

- `UL_NFPRF_Act_Times.csv`, Test I-1, is wrong: its four values (66, 70, 70, 74 s) are a copy of
  Test I-2. Figure 5 of the report gives 1:05, 1:10, 1:09 and 1:09 (65, 70, 69, 69 s) for the
  sprinklers at channels 56, 57, 60 and 61 in Test I-1, and the thermocouple record
  `UL_NFPRF_1_01_TC.csv` confirms this (channel 61 drops between 66 s and 70 s).
- The table of Series I results in the Validation Guide gives first actuation times in seconds that
  agree with Table 1 of the report.
