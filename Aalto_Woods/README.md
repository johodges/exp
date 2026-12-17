# Aalto Woods

The cone calorimeter data are taken from the following paper:

> A. Rinta-Paavola, D. Sukhomlinov and S. Hostikka. Modelling Charring and Burning of Spruce and Pine Woods During Pyrolysis, Smoldering and Flaming. Fire Technology, 59(5):2751–2786, 2023.

The room corner data are taken from the following reports:

> B. Sundström, P. van Hees and P. Thureson. Results and Analysis from Fire Tests of Building Products in ISO 9705, the Room/Corner Test. SP Report 1998:11, SP Swedish National Testing and Research Institute, Borås, Sweden, 1998.

> J. Hietaniemi. Puun palosuojauksen vaikutus suljetussa tilassa kehittyvään paloon: kokeellinen todennus ja koetulosten soveltamisesimerkki. Palontorjuntatekniikka, 31(3–4):109–114, 2001.

The second report is in Finnish. An English description of the modified room corner test is given in J. Hietaniemi, S. Hostikka and J. Vaari, *FDS Simulation of Fire Spread – Comparison of Model Results with Experimental Data*, VTT Working Papers 4, VTT Building and Transport, Espoo, Finland, 2004 (Validation Guide).

The cone calorimeter files are time histories at a uniform 10 s interval. The room corner files are heat release rate histories with the 100 kW burner subtracted. `Roomcorner_modified.csv` appears to be digitized from a figure. The repositories do not record where in the sources any of the files came from.

## Cone calorimeter

The file `<wood>_<condition>_<q>kW.csv` holds `<wood>` = `pine` (Scots pine) or `spruce` (Norway spruce). The specimens were 2 cm thick (Validation Guide). `<q>` is the external heat flux in kW/m², the value set by `EXTERNAL_FLUX` in the matching FDS input. The three conditions are:

- `flaming`: flaming in air, at 25, 35 and 50 kW/m². Column `HRRPUA` (kW/m²), heat release rate per unit area, written to 0.1 kW/m².
- `N2`: pyrolysis in nitrogen, at 35 and 50 kW/m². Column `MLRPUA` (kg/(s·m²)), mass loss rate per unit area, written to 0.00001 kg/(s·m²).
- `smolder`: smoldering in air, at 20 and 30 kW/m² (pine) and 25 and 35 kW/m² (spruce). Column `MLRPUA`, as above.

`Time` (s) runs from 0 at 10 s intervals, with the value at t = 0 set to zero. The files do not say what t = 0 marks. They do not say whether each curve is a single test or an average of repeated tests, or how the mass loss rate was obtained from the mass record. The files were added on December 4, 2022 (`42103a3f2`, commit message "Aalto_Woods"). The validation plots show time in minutes, a conversion done at plot time.

## Room corner tests

`Roomcorner_M12.csv` is ISO 9705 test M12 of Sundström et al., with the walls and ceiling lined with 10 mm spruce. `Roomcorner_modified.csv` is the modified room corner test of Hietaniemi, with 22 mm spruce near the burner. Both files have columns `Time` (s) and `HRR` (kW).

The Validation Guide states that the 100 kW burner output is subtracted from the experimental data. Both files start at 0 kW.

- `Roomcorner_M12.csv` has a uniform 5 s interval from 0 s to 210 s, with values to 0.01 kW. It is not possible to tell from the file whether it was digitized or taken from a data record.
- `Roomcorner_modified.csv` runs from 0 s to 324 s at irregular times. To within the rounding of the file, 85 of the 88 HRR values are whole multiples of 3.0706 kW, and every time step is a multiple of 0.2221 s. This pixel-sized quantization indicates that the curve was digitized from a figure.

Both files were added on October 6, 2023 (`dddeb681a`, "Add files via upload"). Their line endings were corrected the same day (`51aacb9bb`).
