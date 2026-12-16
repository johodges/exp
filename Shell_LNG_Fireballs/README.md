# Shell LNG Fireball (BLEVE) Experiments

These data are taken from the following paper:

> S. Betteridge and L. Phillips. Large Scale Pressurised LNG BLEVE Experiments. Hazards 25, Symposium Series No. 160, 2015.

The paper is in the FDS validation test reports folder on Google Drive as `Shell_LNG_Fireballs_Paper.pdf`. The FDS Validation Guide cites it as the Proceedings of the 2015 AIChE Annual Meeting. The copy in the Drive is headed "Symposium Series No 160, Hazards 25".

Shell Research ran four LNG BLEVE experiments at Spadeadam. The repo has Experiments 2, 3 and 4, which used the 5 m³ vessels. Only a fraction of the data has been made public. Every value in the repo was digitized from a figure in the paper or transcribed from one of its tables.

## Heat flux (`Exp_N.csv`)

`Time` (s) and incident thermal radiation (kW/m²) at 100 m (`HF100`), and for Experiment 4 also at 40 m and 70 m (`HF40`, `HF70`). The second header row gives the units.

- The curves were digitized from Figure 8 of the paper at 0.5 s intervals from 1.0 s to between 7.5 s and 9.0 s. The 100 m curves of all three experiments come from the right-hand graph. The 40 m, 70 m and 100 m curves of Experiment 4 come from the left-hand graph, labelled "Expt 4 – East Axis". The peaks here (17.0, 26.4 and 23.8 kW/m² at 100 m; 200 kW/m² at 40 m and 44.7 kW/m² at 70 m) agree with the figure.
- The time axis of Figure 8 is not defined in the paper. The paper gives event times with respect to the rupture of the vessel (Table 2), so t = 0 is presumably the rupture (inferred).
- The radiometers had a 150° field of view. The paper does not say whether the incident radiation in Figure 8 is corrected for atmospheric absorption. Only its surface emissive power values are stated to be corrected.

## Fireball diameter and height (`Exp_N_flame.csv`)

`D` is the maximum fireball diameter (m) and `H` is the maximum height (m) of the fireball center. The file has two rows, at `Time` = 5 s and 10 s, with identical values. The time column is not a measurement.

- `H` for Experiments 2 and 3 (50 m and 61 m) is the maximum height of the fireball center in Table 3 of the paper. For Experiment 4 the file has 51 m, but Table 3 gives 52 m.
- `D` (42 m, 55.5 m and 51 m) is not tabulated in the paper. The values agree with the LNG points in Figure 7 (maximum fireball diameter against mass), from which they appear to have been read. They are also consistent with the height-to-diameter ratios in Table 3 (1.2, 1.1, 1.0). The paper derives the diameter from the video as the diameter of a circle with the same area as the fireball, accurate to ±5 m.

## History

The heat flux files were added in July 2021, the `_flame` files in July 2026 (commit "Fireball data").

## Notes

- Experiment 4 height: 51 m in `Exp_4_flame.csv`, 52 m in Table 3 of the paper.
- Section 3.3 of A. Luketa, Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2), SAND2026-19311, Sandia National Laboratories, April 2026, includes these experiments. It confirms that the paper reports radiometer data only at 40 m, 70 m and 100 m for Experiment 4 and at 100 m for all three. Its database uses the peak heat fluxes and, for Experiment 4, the average diameter from the north-west and east cameras.
