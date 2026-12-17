# Sippola Aerosol Deposition Experiments

These data are taken from the following dissertation:

> M.R. Sippola. Particle Deposition in Ventilation Ducts. PhD dissertation, University of California, Berkeley, California, Fall 2002.

The dissertation is in the FDS validation test reports folder on Google Drive as `Sippola_Aerosol_Deposition_Dissertation.pdf`. The Validation Guide also cites the journal paper on the same experiments: M. Sippola and W.W. Nazaroff, Experiments Measuring Particle Deposition from Fully Developed Turbulent Flow in Ventilation Ducts, *Aerosol Science and Technology* 38:914–925.

Sippola measured the deposition velocities of monodisperse fluorescent particles to the ceiling, wall and floor of straight horizontal ducts, 15 cm by 15 cm. Runs 1 to 16 used a steel duct and runs 17 to 31 an internally insulated duct. Nominal particle sizes were 1 µm to 16 µm, and nominal air speeds 2.2, 5.3 and 9.0 m/s. Measurements were made in test ducts 1 and 2, where the flow was fully developed.

`Sippola_deposition_velocity.csv` is transcribed from Tables 3.3 to 3.6 of the dissertation. Its dimensional deposition velocities are computed from the tabulated values.

## `Sippola_deposition_velocity.csv`

The file has five blocks of 10 columns side by side, one block per nominal particle size. Column names end in `1 um`, `3 um`, `5 um`, `9 um` or `16 um`. Each block has these columns:

- `Test`: the run number in the dissertation.
- `Particle Diameter` (m).
- `Air Velocity` (m/s): the mean air speed, U_ave.
- `Friction Velocity` (m/s): u*.
- `Ceiling Deposition Velocity`, `Wall Deposition Velocity` and `Floor Deposition Velocity` (m/s).
- `Dimensionless Ceiling Deposition Velocity`, `Dimensionless Wall Deposition Velocity` and `Dimensionless Floor Deposition Velocity` (–): V_d⁺ = V_d/u*, Eq. (2.12) of the dissertation.

The runs in each block are:

| block | runs | measured diameters |
|---|---|---|
| `1 um` | 1, 6, 7, 12, 17, 22, 27 | 1.0 µm |
| `3 um` | 2, 8, 13, 18, 23, 28 | 2.8–3.1 µm |
| `5 um` | 3, 9, 14, 19, 24, 29 | 4.9–5.4 µm |
| `9 um` | 4, 10, 15, 20, 25, 30 | 8.2–9.8 µm |
| `16 um` | 5, 11, 16, 21, 26, 31 | 13–16 µm |

Run 7 repeats run 6. The first half of the rows of each block are test duct 1 and the second half test duct 2. The `1 um` block therefore has 14 rows. The other blocks have 12 rows and are blank in the last two.

Where each column comes from:

- `Particle Diameter`, `Air Velocity` and `Friction Velocity` come from Table 3.3 (steel system) and Table 3.4 (insulated system), on p. 228 of the dissertation. Diameters are converted from µm to m.
- The dimensionless deposition velocities come from Table 3.5 (steel, p. 229) and Table 3.6 (insulated, p. 230). They have two significant figures, as in the tables.
- The dimensional deposition velocities are not taken from the dissertation, because Tables 3.5 and 3.6 give only V_d⁺. Each is the product V_d⁺ × u* of the two rounded table values. All 186 agree with that product to the three digits stored. Because u* is tabulated to two significant figures (0.12 m/s to 0.64 m/s), rounding alone makes these values uncertain by up to about 4 %.

Spot checks against the dissertation found no discrepancies. For example:

- Run 1, test duct 1: 2.8 × 10⁻⁶, 9.6 × 10⁻⁶ and 3.5 × 10⁻⁴ (ceiling, wall, floor).
- Run 31, test duct 2: 0.047, 0.054 and 0.064.
- Run 16 floor: 0.083 and 0.077.
- Run 14: U_ave = 8.8 m/s, d = 5.4 µm, u* = 0.44 m/s.

History of the file:

- October 2012 (K. Overholt): first added, holding only the steel runs, with one value per run rather than separate values for the two test ducts.
- February 17, 2020 (commit `39bde473a`, J. Floyd, "Add insulated duct and second measurement location"): the separate test duct values and the insulated runs added.

At plot time, the dataplot configuration plots the ceiling, wall and floor deposition velocities of each block against air velocity. The script `Utilities/Python/scripts/sippola_aerosol_deposition.py` in the fds repository divides the FDS deposition velocities by its own hard-coded copy of the friction velocities. It does not change the experimental data.
