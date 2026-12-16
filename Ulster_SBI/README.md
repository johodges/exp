# Ulster SBI Corner Heat Flux Experiments

These data are taken from the following paper:

> J.P. Zhang, M. Delichatsios, M. Colobert, J. Hereid, M. Hagen, and D. Bakirtzis. Experimental and Numerical Investigations of Heat Impact and Flame Heights from Fires in SBI Tests. Fire Safety Science – Proceedings of the Ninth International Symposium, International Association for Fire Safety Science, 2008, pp. 205–216. doi:10.3801/iafss.fss.9-205.

The paper is not in the FDS validation test reports folder on Google Drive. It is freely available from the IAFSS website.

Propane fires of 30 kW, 45 kW and 60 kW from the triangular SBI burner were burned in the corner formed by two inert panels, each 1 m wide and 1.5 m high. `Heat_Flux_SBI_Ulster.csv` holds the heat flux to the panels at the 42 probe locations for the three fire sizes. The file was added in October 2008 ("FDS Validation: Add Ulster SBI") without further description. The paper does not list these values. Their origin is not documented.

## Heat flux to the corner walls

`Heat_Flux_SBI_Ulster.csv`:

- `Height (m)`: 0.2 m to 1.4 m in 0.2 m steps, height above the burner.
- `<HRR> kW <Left|Right> <d> cm`: heat flux (kW/m²) to the left or right panel at a horizontal distance *d* = 3.25 cm, 16.5 cm or 29 cm from the corner.

According to the paper, the heat flux was measured with 42 steel plate probes (21 per panel, 7 heights × 3 distances from the corner). Each probe is a 25 mm × 25 mm × 3.2 mm blackened steel plate with a thermocouple on its back. The instantaneous heat flux is the heat storage term of the plate, ρ*c*δ d*T*/d*t* (Eq. 1 of the paper), and the paper reports its time average; the averaging period is not stated. At each HRR, three repeat tests were run and the results averaged. The paper shows these results only as contour plots (Figure 4) and, for two probes, in Table 1.

The values are given to 0.1 kW/m².

## Notes

- Spot check against the paper: the maximum heat fluxes in the file (38.6, 53.8 and 61.3 kW/m² at 0.4 m) agree with the maxima the paper gives (about 0.4 m above the burner, 40, 55 and 60 kW/m²).
- Spot check against Table 1 of the paper, which gives the heat flux measured by probes L5 (left panel, 0.4 m, 16.5 cm) and R11 (right panel, 0.8 m, 16.5 cm): Table 1 gives 16.8, 21.5 and 30.2 kW/m² for L5, against 17.3, 21.9 and 30.5 kW/m² in the file, and 12.2, 21.8 and 25.9 kW/m² for R11, against 12.3, 22.0 and 25.9 kW/m² in the file. The text layout of the table is garbled, so the assignment of rows to probes is an interpretation. The small differences mean that the file was not transcribed from Table 1.
