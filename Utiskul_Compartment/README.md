# Utiskul Compartment Experiments

These data are associated with the following paper:

> Z. Hu, Y. Utiskul, J.G. Quintiere, and A. Trouvé. A Comparison Between Observed and Simulated Flame Structures in Poorly Ventilated Compartment Fires. Fire Safety Science, Proceedings of the Eighth International Symposium, International Association for Fire Safety Science, pp. 1193–1204, 2005.

The paper is not in the FDS validation test reports folder on Google Drive. A copy was kept in this repository from 2013 until August 2016, as `Validation/Utiskul_Compartment/Experimental_Data/Hu_et_al_IAFSS_2005.pdf`. A placeholder for a file `Yunyong_Thesis.pdf` was also there, but the thesis itself was not.

The experiments were heptane pool fires in a 40 cm cubic compartment with two wall vents, one near the floor and one near the ceiling. The authors were at the University of Maryland. The paper simulates four cases from the experimental database. `caseN.csv` holds Case *N* of its Table 1:

| Case | Single vent (cm) | Pan diameter (cm) | Regime in the paper |
|---|---|---|---|
| 1 | 3 × 40 | 9.5 | steady, well ventilated |
| 2 | 1 × 40 | 19 | steady, under-ventilated, flame at the vents |
| 3 | 3 × 10 | 9.5 | unsteady, oscillating |
| 4 | 1 × 2 | 9.5 | unsteady, extinction |

The `caseN.csv` files are 5 s averages, made in this repository, of 1 s instrument records whose origin is not documented. The `caseN_HGL.csv` files are reduced from them.

## Time histories `caseN.csv`

- The first row holds the column names and the second the units. Data start on row 3.
- Records run from 0 s to 350 s (Cases 1 and 3), 295 s (Case 2), and 80 s (Case 4), at 5 s intervals. The time origin is not documented.
- `TC1` to `TC19` are thermocouple temperatures. They are 0 at *t* = 0, so they are temperature rises above the initial value, although the units row says K. The paper states that the thermocouples are not corrected for radiation.
- `HF1` to `HF4` are water-cooled heat flux gauges (kW/m²).
- `Upper Pressure` and `Lower Pressure` (Pa) are from the pressure transducers near the top and bottom vents.
- `Fuel Mass` (g) is the load cell reading.
- `Upper` and `Lower` `O2`, `CO`, and `CO2` (mol/mol) are from the gas sampling probes near the ceiling and floor.
- The `Adjusted` gas columns are shifted in time. The paper states that the gas data were corrected for the sampling and detection delays.
  - In the 1 s data, `Adjusted Upper O2` equals `Upper O2` moved 41 s earlier in Cases 1 and 2.
  - For the other columns and cases, no single shift reproduces the adjusted values exactly.
- `Adjusted Burning rate` (g/m²/s) is the fuel mass loss rate per unit pan area. How it was derived from the load cell is not documented.
- `Total Burning Rate` (kg/s) was added in this repository in June 2018. It equals `Adjusted Burning rate` × π*D*²/4 / 1000, with the pan diameter *D* from the table above.

The FDS input files place `TC2` to `TC11` in a vertical column 0.175 m from the compartment center, 0.38 m to 0.02 m above the floor, and the other thermocouples elsewhere. The thermocouples are output relative to their initial value, which matches the data. The paper does not list the sensor positions.

## HGL files `caseN_HGL.csv`

Columns: `Time` (s), `Height` (m), `T_lower`, and `T_upper`. The temperatures are rises, as in the source columns.

These files were added in June 2018 (commit "Utiskul Compartment: HGL data"). They were recomputed here with the method of `Utilities/Python/scripts/layer_height.py` (Janssens and Tran) and these inputs:

- one thermocouple tree, `TC11`, `TC10`, …, `TC2`, at 0.02 m, 0.06 m, …, 0.38 m;
- ceiling height 0.40 m;
- the tabulated values used directly as temperatures in °C.

These are the inputs that `out/Utiskul_Compartment/hu_Np_HGL.input` uses for the FDS results. The recomputation agrees with the files to within 0.005 m and 0.005 °C at all times after *t* = 0. At *t* = 0 all inputs are zero and the files give a height of 0.40 m.

## History

- **December 2013.** The four case files were added (commit "add Utiskul_Compartment"). They had 1 s records starting at *t* = 1 s, and no `Total Burning Rate`.
- **June 2018.** The files were replaced by the present 5 s versions, and the HGL files were added.
  - The first 1 s record became the 0 s record.
  - Each later record at time *t* is the mean of the 1 s values after the previous record, up to and including *t*. The means are rounded.
  - This was verified for every column of all four cases, to within the rounding.

## Notes

- The FDS Validation Guide notes that the fuel mass loss rate is specified in the model, not predicted.
- The source of the 1 s records in the December 2013 files is not documented.
