# Harrison Spill Plumes

These data are taken from the following thesis:

> R. Harrison. Entrainment of Air into Thermal Spill Plumes. PhD thesis, University of Canterbury, Christchurch, New Zealand, August 2009.

The thesis is in the FDS validation test reports folder on Google Drive as `Harrison_Spill_Plumes_PhD_Thesis.pdf`. The FDS Validation Guide also cites three papers on the same work (Harrison and Spearpoint, Fire Technology 2007, IAFSS 2008, and Fire Safety Journal 2010).

Harrison measured the mass flow rate of a spill plume at several heights above the spill edge of a one-tenth scale compartment, for balcony and adhered spill plumes, opening widths of 0.2 m to 1.0 m, and fires of 5 kW to 15 kW. He also simulated 18 of these configurations with FDS version 5.1.4 (Simulations SE4 to SE21, Chapter 8 of the thesis).

**The files in this folder hold Harrison's FDS 5.1.4 predictions, not his measurements.** Every value matches Table 8.4 (SE4–SE12, balcony spill plume) or Table 8.6 (SE13–SE21, adhered spill plume) of the thesis, which the thesis labels "Summary of results for the series of FDS simulations". The measured values are in Tables 6.1 and 7.1 of the thesis.

## SEn_exp.csv

There is one file per simulation, `SE4_exp.csv` to `SE21_exp.csv`:

- `Time` (s): 0 and 240 only. Each value is written at both times, so that it plots as a horizontal line against the FDS time history. 240 s is the simulated time Harrison used for these runs.
- `mdot_0`, `mdot_p3`, `mdot_p5`, `mdot_p7`, `mdot_p9` (kg/s): plume mass flow rate at a height of rise above the spill edge of 0.00, 0.30, 0.50, 0.73, and 0.95 m. Values have three decimal places, as in the thesis tables.

`SE10`, `SE11`, and `SE12` (opening width 1.0 m, balcony) have no `mdot_p9` column, because Table 8.4 has no 0.95 m value for these simulations.

The configurations are:

| Simulations | Plume | Opening width (m) | Heat release rate (kW) |
|---|---|---|---|
| SE4, SE5, SE6 | Balcony | 0.6 | 5, 10, 15 |
| SE7, SE8, SE9 | Balcony | 0.2 | 5, 10, 15 |
| SE10, SE11, SE12 | Balcony | 1.0 | 5, 10, 15 |
| SE13, SE14, SE15 | Adhered | 0.6 | 5, 10, 15 |
| SE16, SE17, SE18 | Adhered | 0.2 | 5, 10, 15 |
| SE19, SE20, SE21 | Adhered | 1.0 | 5, 10, 15 |

K. McGrattan created these files in October 2012 (commit `5cac04fff`, "FDS Validation: Rework Harrison_Spill_Plumes"). The commit does not say why the thesis's simulation results were used.

## Notes

- Check: all 87 values in the 18 files were compared with Tables 8.4 and 8.6 of the thesis and agree exactly. For example, `SE4_exp.csv` holds 0.061, 0.130, 0.176, 0.230, 0.279, the Table 8.4 predictions for SE4. For the same configuration (balcony, 0.6 m, 5 kW, 0.00 m), Table 6.1 gives the measured values 0.058 (Experiment E13) and 0.065 (E16).
- Table 8.4 labels the last simulation `S12`, not `SE12`.
- The FDS Validation Guide (Plume chapter) describes this comparison as one of "measured and predicted" entrainment rates. Given the check above, that description does not match the data in this folder.
- Before October 2012 this series had a single file, `Harrison_Spill_Plumes.csv`, added by T. Myers in July 2011 (commit `13e5655e1`). It listed 124 experiments with the columns `ExpNumber`, `Type` (Balcony or Adhered), `W` (opening width, m), `z` (height of rise, m), `Q` (kW), and `mp` (kg/s). Spot checks of experiments 13, 16, 46, 47, 61, and 63 agree with the measured values of Tables 6.1 and 7.1 to the three decimal places given there; the file has a fourth decimal place, whose source is not recorded. The file was deleted in the October 2012 commit. It is still in the git history.
