# UMD Burning Rate Emulator

The source of these data is cited in the header comments of the FDS input files in `fds/Validation/UMD_Burning_Rate_Emulator/FDS_Input_Files`:

> A. Markan, P.B. Sunderland, J.G. Quintiere, J.L. de Ris, D.P. Stocker, and H.R. Baum. A Burning Rate Emulator (BRE) for study of condensed fuel burning in microgravity. Combustion and Flame, 192:272–282, 2018.

The paper is not in the FDS validation test reports folder on Google Drive, is not cited in the FDS Validation Guide, and was not available for this README, so no values have been checked against it.

Each file holds one row per test. The file names, and the FDS input comments ("See Markan et al. 2018, Table 3 [or 4], for a key to the Test No. series"), tie them to Tables 3 and 4 of the paper. The first eleven columns appear to be taken from those tables (inferred from the file names; not checked). The remaining columns were added later and are derived from them. The files are not read by the validation plotting scripts. They hold the test conditions from which the FDS inputs are built.

## Files

- `Markan_2018_Table_3.csv`: 18 tests (FDS cases `BRE25_Test_n`). The burner area is π(0.0125 m)² = 4.909×10⁻⁴ m², a 25 mm diameter burner (inferred).
- `Markan_2018_Table_4.csv`: 31 tests (FDS cases `BRE50_Test_n`). The burner area is π(0.025 m)² = 1.963×10⁻³ m², a 50 mm diameter burner (inferred).

## Columns from the paper

These columns were in the first version of the files (November 2019, "EXP: add UMD Burning Rate Emulator data"). Their meaning is taken from the column names:

- `Test`, `Fuel` (`C2H4`, `CH4`, or `50% C2H4`, which the FDS input comments call 50% C2H4/50% N2).
- `XO2`: ambient oxygen volume fraction. `YO2`: the corresponding mass fraction (for example, 0.21 gives 0.2329).
- `p (atm)` and `p (Pa)`: ambient pressure. `p (Pa)` = `p (atm)` × 101325.
- `mdot_pp (g/m2-s)`: fuel mass flux.
- `T_s (C)`: burner surface temperature.
- `T_H (C)`: used as the heat flux gauge temperature in the FDS inputs.
- `qdot_pp_net (kW/m2)`: net heat flux.
- `y_f (mm)`: not defined in the file or in the FDS inputs.

## Derived columns

These were added in December 2019 ("EXP: updates to UMD BRE data"). A second commit, "EXP: fix mislabelede column", renamed `mass stoich coef` to `Z_f`. The relationships below were checked against the data:

- `HOC (kJ/kg)`: heat of combustion. 47165.5 kJ/kg for C2H4 and 50010.3 kJ/kg for CH4. For `50% C2H4` it is 23599.5 kJ/kg, which is the C2H4 value times 0.5004, the mass fraction of C2H4 in an equimolar C2H4/N2 mixture. The source of the C2H4 and CH4 values is not documented.
- `Z_f`: 0.0637 for C2H4 and 0.12 for `50% C2H4`, the stoichiometric mixture fractions in air given in the FDS input comments. The same values are used whatever `XO2` is. The CH4 value, 0.0761, is not the stoichiometric mixture fraction of CH4 in air computed the same way (0.055). Its origin is not documented.
- `Area (m2)`: burner area.
- `HRR (kW)` = `mdot_pp` × `Area` × `HOC`, and `HRRPUA` = `HRR`/`Area` (kW/m²).
- `W_FUEL` (g/mol): 28.05 for C2H4, 28.03 for `50% C2H4`, 16.00 for CH4.
- `RHO` (kg/m³) = *p* `W_FUEL`/(*R* `T_s`), the density of the fuel gas at the burner surface temperature (checked for several tests).
- `k` = 1.87×10⁻² and `cp` = 1.53×10³ for every test (units not given), and `alpha` = `k`/(`RHO` `cp`).
- `delta`: the method and units are not documented.

The FDS inputs take the fuel mass flux from `mdot_pp`, the burner surface temperature from `T_s`, the ambient oxygen mass fraction from `YO2`, and the gauge temperature from `T_H` (for example, `MASS_FLUX=6.17E-03`, `TMP_FRONT=31.5` and `GAUGE_TEMPERATURE=28.8` for `BRE25_Test_1`).

## Notes

- The header of `Markan_2018_Table_3.csv` spells the HRR per unit area column `HHRPUA`, and that of `Markan_2018_Table_4.csv` spells it `HRRPUA ` with a trailing space.
- The two files give `HOC` and `RHO` to different numbers of digits.
