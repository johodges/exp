# Stone Wool Fire Resistance Tests

These data are taken from the following paper:

> D. Paudel, A. Rinta-Paavola, H.P. Mattila, and S. Hostikka. Multiphysics modelling of stone wool fire resistance. Fire Technology, 57:1283–1312, 2021. doi:10.1007/s10694-020-01050-5.

A preprint of the paper, dated September 23, 2020, is in the FDS validation test reports folder on Google Drive as `Insulation_Materials_Description.pdf`.

Thirty stone wool slabs, 60 cm by 60 cm, were exposed on one side to the ISO 834 fire curve in a gas-fired furnace according to EN 1363-1, and the temperature of the unexposed (cold) side was recorded. `stone_wool_exp.csv` holds the cold-side temperatures of all 30 tests. It was committed in September 2020 with the message "new experiment"; there is no other record of how it was prepared.

## Cold-side temperatures

`stone_wool_exp.csv`:

- `Time` (s), from 0 s to 3600 s.
- `T1` to `T30` (°C): cold-side temperature of test *n*. According to the paper, each is the average of 8 K-type thermocouples covered with 30 mm × 30 mm × 2 mm insulating pads. The same curves are plotted in Figure 2 (right) of the paper.
- Column `Tn` corresponds to wool No. *n* in Table 1 of the paper. This is inferred: the FDS inputs `stone_wool_const_AEn_16.fds` and `stone_wool_const_AEn_20.fds` use the thicknesses of wools 16 and 20 in Table 1 (41.2 mm and 52 mm).

The 421 rows are equally spaced at 3600/420 s ≈ 8.571 s, with the times rounded to 0.1 s (steps alternate between 8.5 s and 8.6 s). The temperatures are given to 0.1 °C and are noisy near the start, like a measured record rather than a digitized curve. The data therefore appear to be the original records resampled to this time base (inferred). How they were resampled is not documented.

## Notes

- Spot check against Figure 2 of the paper: the highest cold-side peaks in the file, `T23` (330 °C at 1817 s), `T24` (315 °C at 1560 s) and `T22` (287 °C at 1714 s), and the late rise of `T20` to 269 °C at 3583 s, are consistent with the figure.
- The paper also describes two tests of a wool with 4.8 % organic content with steel plates on one or both sides. They are not in this folder.
