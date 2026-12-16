# Kashiwagi Gasification

Data in this folder were obtained by digitizing Figs. 2-4 in the following reference:

> T. Kashiwagi, T. J. Ohlemiller, and K. Werner. Effects of External Radiant Flux and Ambient Oxygen Concentration on Nonflaming Gasification Rates and Evolved Products of White Pine. COMBUSTION AND FLAME 69: 331-345 (1987).

The paper (doi:10.1016/0010-2180(87)90125-8) is not in the FDS validation test reports folder on Google Drive. The files were committed in May 2024 with the message "EXP: add Kashiwagi Gasification CNF 1987 data". All four files are digitized curves. The paper was not available, so no values have been checked against it.

All files have a header row and a units row. Each curve has its own time column (`... time`, s), because the digitized points of different curves fall at different times. The values are written in E-notation with three significant figures, and the times are irregular, as expected for digitized data.

## Mass loss rate

- `Kashiwagi_Fig2a_MFLUX_40_data.csv`: external radiant flux 40 kW/m² (from the file name and the Validation Guide figure caption).
- `Kashiwagi_Fig2b_MFLUX_25_data.csv`: external radiant flux 25 kW/m².

`MF_0_O2`, `MF_10p5_O2` and `MF_21_O2` are the mass loss rates (mg/cm²/s) in ambient oxygen of 0 % (nitrogen), 10.5 % and 21 % (air). The FDS validation plots label them N2, 10.5% O2, and Air. The curves have 22 to 38 points each and run to about 700 s to 720 s. In the 40 kW/m² file, all three curves start at (0 s, 0).

## In-depth temperatures

- `Kashiwagi_Fig3_TMP_25_data.csv`: temperatures (°C) at 25 kW/m², at the exposed surface (`Front`), at 5 mm, 10 mm and 15 mm depth, and at the back face (`Rear`), from about 0 s to 900 s, with 12 to 23 points per curve. The file does not say which oxygen concentration the curves belong to. The FDS validation plots compare them with the 10.5 % O₂, 25 kW/m² simulation.
- `Kashiwagi_Fig4_TMP_40_data.csv`: temperatures (°C) at 40 kW/m², at the surface (`Surf`), 5 mm and 10 mm, in air (`Air`), 10.5 % O₂ (`10p5 O2`) and nitrogen (`N2`), with 17 to 21 points per curve.

## Notes

- In `Kashiwagi_Fig4_TMP_40_data.csv`, the `Air Surf` curve ends at 597 s, while the other curves run to about 870 s to 900 s.
- In the same file, `Air Surf` and `10p5 O2 Surf` both start at (0 s, 51.2 °C), which is higher than the first points of the in-depth curves (26.5 °C to 29.4 °C).
- One time value in `Kashiwagi_Fig4_TMP_40_data.csv` (`10p5 O2 Surf time`, third data row) is written `0.50E0` instead of the usual `5.00E-1` form. The value is the same.
