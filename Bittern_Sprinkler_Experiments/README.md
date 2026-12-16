# Bittern Sprinkler Experiments

These data are taken from the following paper:

> C. Wade, M.J. Spearpoint, A. Bittern and K. Tsai. Assessing the sprinkler activation predictive capability of the BRANZFIRE fire model. Fire Technology, 43(3):175–193, 2007. doi:10.1007/s10694-007-0009-5

The paper is in the FDS validation test reports folder on Google Drive as
`Bittern_Sprinkler_Experiments_Test_Report.pdf`. Its activation times come from the master's thesis
in which the experiments were reported, which is not in the Drive:

> A. Bittern. Analysis of FDS Predicted Sprinkler Activation Times with Experiments. Master's thesis, University of Canterbury, Christchurch, New Zealand, 2004.

22 chair fires were burned in an 8 m × 4 m × 2.4 m enclosure with two sprinklers at the ceiling. The
repository holds only the sprinkler activation times, transcribed from a table.

## `bittern_acts.csv`

- `Time-n-k` is the activation time (s) of sprinkler head *k* (1 or 2) in Experiment *n*. The values
  are those of Table 3 of the paper ("Activation result summary"), except as noted below. The same
  values are in the table "Summary of results, Bittern experiments" of the FDS Validation Guide.
- The paper does not state the time origin of the activation times.
- Experiment 11 is left out. The paper excludes it because no chair mass loss was recorded, so it has
  no heat release rate for a model input; its activation times (199 s and 175 s) are in Table 3.
- Experiment 20 has only `Time-20-1`. Head 2 (Residential A) did not activate.
- `Act` = −1 is not a measurement. It is the abscissa at which the activation times are plotted
  (`fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`; inferred from that file).

## Notes

- Table 3 of the paper lists 244 s for Head 2 of Experiment 16. The file and the Validation Guide have
  224 s. The thesis was not available to check which value is correct.
- In Table 3 the head ID of Experiment 7, Head 1 is "7ResB" while the head type is given as Res A.
  The Validation Guide lists Res A.
- The file was added on 2017-12-21 by mcgratta (commit bdab2df9b, "Add Bittern_Sprinkler_Experiments
  data"); the commit message does not name the source.
- The chair heat release rates, which Bittern estimated from the measured mass loss rate and an
  effective heat of combustion of 21.0 MJ/kg (Experiments 1–10) or 20.4 MJ/kg (11–22) measured in the
  cone calorimeter, are not in this folder. The FDS inputs in
  `fds/Validation/Bittern_Sprinkler_Experiments/FDS_Input_Files` carry their own HRR ramps, whose
  origin is not documented here.
