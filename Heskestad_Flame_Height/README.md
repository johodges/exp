# Heskestad Flame Height Correlation

This folder does not hold the results of a single test series. Two of the files are calculated from empirical flame height correlations. The third holds measurements digitized from a paper. The FDS Validation Guide cites the Heskestad correlation from:

> G. Heskestad. Luminous Heights of Turbulent Diffusion Flames. Fire Safety Journal, 5:103–108, 1983.

> G. Heskestad. Fire Plumes, Flame Height and Air Entrainment. In SFPE Handbook of Fire Protection Engineering, 5th edition, Springer, New York, 2016.

It cites the heat release rate measurements from:

> F. Tamanini. Direct Measurement of the Longitudinal Variation of Burning Rate and Product Yield in Turbulent Diffusion Flames. Combustion and Flame, 51:231–243, 1983.

## Flame height correlations

`flame_lengths.csv` holds seven correlations evaluated at 16 values of Q\*, from 0.1 to 10 000. The file was committed in 2011 with the message "commit experimental data for flame length correlations". How it was made is not documented, but the columns can be checked against each other:

- `Q*` is the dimensionless heat release rate.
- `Q` is the heat release rate (kW). It corresponds to a fire of diameter D = 1.128 m, the effective diameter of the 1 m square pan used in the FDS simulations. For example, Q = 1492 kW at Q\* = 1. The parameter table in the Plume chapter of the Validation Guide gives 1513 kW for the same case. The file and the table therefore use slightly different ambient properties or diameters.
- `(Q^2/3)/(D^5/3)` and `(Q^2/5)/D` are the dimensional groups used by the correlations, with Q in kW and D in m.
- `Steward`, `Becker-Liang`, `Cox-Chitty`, `Heskestad`, `Hasemi-Tokunaga`, `Cetegen et al.`, and `Delichatsios` are the flame heights divided by D. The Plume chapter of the Validation Guide cites the sources of these correlations.

The `Heskestad` column equals 0.23 (Q^2/5)/D − 1.02 to machine precision. The Validation Guide writes the correlation as L/D = 3.7 (Q\*)^(2/5) − 1.02.

Some entries are 0: `Cox-Chitty` at Q\* = 0.1, and `Hasemi-Tokunaga` at Q\* = 0.1 and 0.2. These are placeholders, not flame heights. Why these entries were set to 0 is not documented.

The `+` signs in the column headers were replaced by `-` in 2025.

`Heskestad_Correlation_2.csv` was added in 2021 with the message "Add Heskestad data in different format". It holds the Heskestad flame height, L/D, for the same 16 values of Q\*. There is one column per Q\* and two identical rows at `Time` = 0 and 1000, so the values can be plotted as constant lines against time. The header of the first column was changed from `HRRPUL` to `Time`, and its second value from 1000000 to 1000, a few days after the file was added. The values match L/D = 3.718 (Q\*)^(2/5) − 1.02 to within 0.02 (inferred). They do not match the 3.7 coefficient in the Validation Guide (−0.70 off at Q\* = 10 000). They also differ slightly from the `Heskestad` column of `flame_lengths.csv`. No file in the fds repository refers to `Heskestad_Correlation_2.csv`.

## Tamanini heat release rate profiles

`Tamanini_HRR_Data.csv` holds the cumulative heat release rate as a function of height for three fires:

- a jet flame (Q\* = 1500)
- a 62 kW pool-type fire (Q\* = 0.6)
- a 31 kW pool-type fire (Q\* = 0.3)

The Q\* values are from the plot legends in `FDS_validation_dataplot_inputs.csv`.

- `z/L xx` is the height above the burner divided by the flame height.
- `Q xx` is the heat release rate released below that height, divided by the total.

Each fire has its own pair of columns. The two shorter columns are padded with `NaN`.

The values have two decimal places, are not monotonic, and some fractions exceed 1. This suggests they were digitized from a figure in Tamanini's paper, but the figure is not identified and the paper is not in this repository.

## Notes

- The file was added on January 4, 2012. The next day (commit `f606efea1`, "Edit Heskestad related files ...") every `z/L` value was divided by a constant factor, different for each fire: about 1.27 for the jet, 1.15 for 62 kW, and 1.42 for 31 kW. The `Q` values were not changed. After the change, `z/L` = 1 at the point where the fraction first reaches about 1 for the 62 kW and 31 kW fires. The reason for the change, and the definition of flame height used, are not recorded.
