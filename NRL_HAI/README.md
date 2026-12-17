# NRL/HAI Wall Heat Flux Experiments

These data are taken from the following paper:

> G. Back, C. Beyler, P. DiNenno, and P. Tatem. Wall Incident Heat Flux Distributions Resulting from an Adjacent Fire. Fire Safety Science – Proceedings of the Fourth International Symposium, International Association for Fire Safety Science, 1994, pp. 241–252. doi:10.3801/iafss.fss.4-241.

The paper is not in the FDS validation test reports folder on Google Drive. It is freely available from the IAFSS website.

According to the FDS Validation Guide, the experiments were sponsored by the Naval Research Laboratory and conducted by Hughes Associates, Inc. Nine propane fires of 50 kW to 520 kW, on square sand burners 0.28 m to 0.70 m on a side, were burned against a gypsum board wall 2.4 m high and 5 m long. `NRL_HAI.csv` holds a vertical heat flux profile for each of the nine tests. It was added in June 2008 ("Add NRL/HAI Wall Fire Tests") without further description. The paper shows the heat flux results only in normalized form, so the values in the file are not in the paper. Their origin is not documented.

## Heat flux profiles

`NRL_HAI.csv`:

- `Test n Height` (m) and `Test n Flux` (kW/m²) for each test. The column pairs are in the order of Tests 1, 4, 3, 5, 6, 8, 2, 7, 9, and the rows run from the highest point to the lowest.
- Each profile has eight points, one for each of the eight total heat flux transducers that, according to the paper, were mounted flush with the wall at heights chosen from the expected flame height.
- The heights are multiples of 0.5 ft converted to meters (0.152 m = 0.5 ft, 0.305 m = 1 ft, …, 2.286 m = 7.5 ft) (inferred). Tests 1 and 4 go from 0.152 m to 1.219 m, Test 6 to 1.829 m, and the other tests to 2.286 m. The FDS validation plots treat them as heights above the burner surface.
- The values are given to 0.1 kW/m².

The FDS Validation Guide (Heat Flux chapter, Table "Summary of the NRL/HAI Wall Heat Flux Measurements") lists the burner size, HRR and observed flame height of each test.

## Notes

- According to the paper, the transducers stayed in place and the burner was moved: measurements were made with the burner centered on the transducer array and at 0.15 m increments away from the centerline, for five minutes at each location. The file does not say which burner position its values belong to, or over what period they were averaged.
- The paper states that the peak heat fluxes, 40 kW/m² to 120 kW/m², were measured 15 cm above the burner surface on the centerline, except for the 300 kW and 500 kW fires, where they were at 30 cm. In the file the peak values (42.5 kW/m² to 116.3 kW/m²) fall in the stated range, but the peaks of Test 4 (106 kW), Test 8 (313 kW) and Test 9 (523 kW) are at 0.305 m, 0.457 m and 1.067 m. Tests 8 and 9 have no point at 0.305 m. The reason for this difference is not known.
