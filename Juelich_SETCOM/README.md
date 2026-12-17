# SETCOM Wall Condensation Experiments (Jülich)

The Validation Guide cites the following paper for these data:

> H. Müller, J. Lehmkuhl, A. Hundhausen, A. Belt and H.-J. Allelein. Development of a wall condensation model for coarse mesh containment scale applications. In *CFD for Nuclear Reactor Safety Applications (CFD4NRS-6)*, Cambridge, Massachusetts, 2016.

The paper is not in the Google Drive folder, and none of the values were checked against it.

The Separate Effect Test for Condensation Modeling (SETCOM) facility in Jülich, Germany, is a recirculating duct. Its test section has a water-cooled aluminum plate as the floor, and the other walls are adiabatic. Five experiments in the 4 m test section measured the condensation heat flux from hot, humid air to the plate (Validation Guide). There is one file per experiment, named by the nominal air speed: `setcom_0p8_exp.csv` is 0.8 m/s, and so on.

J. Floyd added the files on January 7, 2020, in a folder named `Setcom` (commit `2e7ebabc1`, "Setcom: Add condensation tests"). They were moved to `Juelich_SETCOM` on January 28, 2020 (commit `079bbd06b`) without changes. The commit messages do not say whether the values were taken from the cited paper (a table or a figure) or supplied by the Jülich group.

## `setcom_<speed>_exp.csv`

- `HF-x`: the condensation heat flux (kW/m²) at position x (m) along the plate. The units come from the plot label in the dataplot configuration ("Condensation Heat Flux (kW/m²)"). That x is the distance along the plate is inferred from the FDS inputs, whose plate segments carry the same labels.
- Positions run from 0.15 m to 3.85 m. The 0.8 m/s file also has `HF-0.05`.
- Values are given to 0.1 kW/m².
- `Time` (s): two rows, 0 s and 20 s, with identical heat fluxes. Each position has a single steady value. The two rows only let the dataplot script draw the measurement as a horizontal line against the FDS time history.
- `HF-3.85` is in every file but is not plotted.

The test conditions are not in the files. The Validation Guide gives the following:

| file | air speed (m/s) | temperature (°C) | humidity (%) |
|---|---|---|---|
| `setcom_0p8_exp.csv` | 0.8 | 86 | 69 |
| `setcom_1p8_exp.csv` | 1.8 | 84 | 57 |
| `setcom_3p7_exp.csv` | 3.7 | 79 | 59 |
| `setcom_4p2_exp.csv` | 4.2 | 78 | 71 |
| `setcom_5p2_exp.csv` | 5.2 | 75 | 71 |

The Validation Guide says the plate temperature was measured 1.5 cm inside the aluminum plate along its centerline. The plate surface temperature was then derived from that temperature and the measured heat flux. Neither temperature is in this folder. The derived surface temperatures appear only as `TMP_FRONT` values in the FDS inputs.
