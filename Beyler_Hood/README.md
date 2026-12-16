# Beyler Hood Experiments

These data are from the experiments described in the following paper:

> C. Beyler. Major Species Production by Diffusion Flames in a Two-Layer Compartment Fire Environment. Fire Safety Journal, 10:47–56, 1986.

The paper is not in this repository or in the Drive folder of test reports, so the files could not be checked against it.

Gas burners were placed at several heights below a closed cylindrical hood, 100 cm in diameter and 48 cm high. The gases leaving the hood were analyzed for the major species. The fuels were acetone, ethanol, isopropanol, methanol, propane, propylene, and toluene. Both files give one set of species mass fractions per experiment. They are not time histories.

J. Floyd added `Beyler_Hood_data.csv` in August 2012 (commit `789e5b41c`, "Commit Beyler test data.") and `Beyler_Hood_data_lr.csv` in September 2012 (commit `34c335fc0`). The commits do not record where the values came from or how they were reduced. The values have up to nine significant figures, which suggests they were calculated (in a spreadsheet, for example) rather than typed from a table, but this is an inference.

## Beyler_Hood_data.csv

Row 1 holds the fuel and row 2 the species. There are six columns per fuel, in this order:

- `Y_O2`, `Y_CO2`, `Y_H2O`, `Y_CO`: mass fractions of O₂, CO₂, H₂O, and CO
- `Y_HC`: mass fraction of unburned hydrocarbons
- `Y_C`: mass fraction of soot

Each row is one experiment of that fuel. The rows have no experiment number, so they cannot be matched to Beyler's test numbers from this file alone. The number of experiments differs by fuel: acetone 13, ethanol 11, isopropanol 11, methanol 18, propane 47, propylene 26, and toluene 10, which is 136 in total. The rows below the last experiment of each fuel are filled with 0. The FDS Validation Guide says the original series had 148 experiments; why 12 are not in this file is not recorded.

The FDS validation plots do not use this file.

## Beyler_Hood_data_lr.csv

Same layout, but only the 47 experiments that are simulated with FDS: 5 each for acetone, ethanol, isopropanol, methanol, and toluene, 15 for propane, and 7 for propylene. The experiment numbers are not in the file. The script `Utilities/Python/scripts/Beyler_Hood.py` in the fds repository assigns them by row order, for example acetone 117, 119, 122, 142, 145. The FDS Validation Guide lists the same experiments, with their heat release rates, burner diameters, and burner positions.

Each row of this file matches a row of `Beyler_Hood_data.csv` for the same fuel, except that values below 10⁻⁴ are rounded to three significant figures (for example `7.98E-05` for `7.97926E-05`). This was checked for all 47 rows. The script reads the file and plots it against the FDS results with no further processing.

## Notes

- Until September 2012 this series had a different file, `Beyler_Hood_Test.csv`, added by J. Floyd in July 2009 (commit `c03af43db`). It held propane data only: the heat release rate and the CO₂, CO, O₂, and C₃H₈ values of four fires at each of three burner positions, 5, −10, and 0 cm. It was deleted in commit `27e176f70`. It is still in the git history.
- The bibliography entry `Beyler:Hood` in the fds repository spells the author as "Belyer".
