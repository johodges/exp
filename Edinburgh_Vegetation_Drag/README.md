# Edinburgh Vegetation Drag

These data are taken from the following paper:

> E.V. Mueller, M.R. Gallagher, N. Skowronski and R.M. Hadden. Approaches to Modeling Bed Drag in Pine Forest Litter for Wildland Fire Applications. Transport in Porous Media, 138(3):637–660, 2021.

Velocity profiles were measured with a hot-wire anemometer in and above beds of pine needles in a wind tunnel test section 150 mm by 100 mm. The vegetation filled the lower half of the section from *x* = 0 mm onward (Validation Guide). Bulk densities were 20, 40 and 60 kg/m³ and inlet velocities 0.5, 1.0, 1.5 and 2.0 m/s. Each file is the mean of two replicate profiles. The replicates were in the repository at first and were then replaced by their mean.

## Velocity profiles

The file `<ρ>kg_<U>cms.csv` holds bulk density `<ρ>` (kg/m³) and inlet velocity `<U>` (cm/s). Columns:

- `z` (m): height, 0.01 m to 0.09 m in steps of 0.01 m.
- `U1` to `U5` (m/s): mean velocity at *x* = −75, −25, 25, 125 and 225 mm.
- `U1_rms` to `U5_rms` (m/s): rms velocity fluctuation at the same positions.

The positions come from the header row of the replicate files. At *x* = −75, −25 and 125 mm, the files have values only at *z* = 0.01, 0.03, 0.05, 0.07 and 0.09 m. The other heights are `NaN`, as in the replicate files. Each row ends with a comma.

The replicate files `<case>_rep_1.csv` and `<case>_rep_2.csv` were added on September 10, 2021 (`db491465c`, "add data for Edinburgh veg drag"). On September 13, 2021, they were replaced by the current files (`11bdfb5f2`, "convert Edinburgh veg drag data to mean"). Every value in the current files is the arithmetic mean of the two replicates, rounded to 0.001 m/s (checked for all 12 cases). The rms columns are also averaged arithmetically, not combined as a root mean square. To recover the replicates, use `git show db491465c:Edinburgh_Vegetation_Drag/<case>_rep_1.csv`.

The validation plots use only `U5` (*x* = 225 mm) and show `z` in centimeters, a conversion done at plot time. According to the Validation Guide, the FDS inflow boundary is set from the measurements at *x* = −75 mm.
