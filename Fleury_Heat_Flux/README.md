# Fleury Heat Flux Measurements

These data are taken from the following thesis:

> R. Fleury. Evaluation of Thermal Radiation Models for Fire Spread Between Objects. Master of Engineering in Fire Engineering thesis, University of Canterbury, Christchurch, New Zealand, 2010.

The thesis is in the FDS validation test reports folder on Google Drive as `Fleury_Heat_Flux_Masters_Thesis.pdf`.

Propane fires of 100 kW to 300 kW on rectangular burners of aspect ratio 1:1, 2:1 and 3:1 (0.3 m × 0.3 m, 0.6 m × 0.3 m and 0.9 m × 0.3 m) were burned under the extraction hood of a laboratory. The radiant heat flux was measured by gauges on two trolleys, one in front of the burner and one to the side, at several distances from the fire. The 15 files hold the results of three of the 16 tests in Table 1 of the thesis: Test 7 (1:1 burner), Test 11 (2:1) and Test 9 (3:1), all with vertical gauges in the central position and the burner at 0°. The files were added in August 2011 ("FDS Validation: Add Fleury experimental data.") without further description. The thesis does not tabulate these values (see Notes).

## Heat flux versus distance

`Fleury_<a>t1_<Q>_kW.csv`: burner aspect ratio *a*:1 (1, 2 or 3) and HRR *Q* (100, 150, 200, 250 or 300 kW).

- The first row holds the units and the second row the column names (the reverse of the usual order).
- `x distance` and `y distance` (m): horizontal distance from the centre of the fire to the front and the side gauges: 0.50, 0.75, 1.00, 1.50 and 2.00 m.
- `f000`, `f050`, `f100`, `f150`: radiant heat flux (kW/m²) at the front gauges, at 0.0 m, 0.5 m, 1.0 m and 1.5 m above the base of the flame (the top of the burner).
- `s000`, `s050`, `s100`, `s150`: the same for the side gauges.
- The values are given to 0.01 kW/m².

According to the thesis, the gauges were water-cooled Schmidt-Boelter gauges (one was a Gardon gauge) facing the fire, and data were logged every 1 s. In each test the burner was run at 300 kW, 250 kW, 200 kW, 150 kW and 100 kW in turn, and at each HRR the trolleys were moved through the five distances, 3 min at each. The gauge voltage was averaged over the central 2 min of each 3 min period (the first and last 30 s were discarded) and converted to heat flux with the calibration factor of each gauge.

## Notes

- Spot check against the thesis: the values agree, within the reading precision of the plots, with Figure 26 (Test 11, 2:1 burner, front gauges at 0.5 m, all five HRRs and distances; for example, 18.53 kW/m² at 0.5 m and 300 kW), Figure 29 (Test 9, 3:1 burner, front and side gauges at 0.5 m; for example, 25.59 kW/m² side and 21.31 kW/m² front at 0.5 m and 300 kW), and Figure 33 (Tests 7, 9 and 11, front and side gauges at 0.5 m height and 0.5 m distance, all HRRs). The thesis does not list the values in a table, and whether the files were digitized from figures or prepared from the original data is not documented.
- Test 13 was a repeat of Test 9. It is not in the files.
- In the nine files `Fleury_2t1_150_kW.csv` to `Fleury_3t1_300_kW.csv` (all except the 1:1 files and `Fleury_2t1_100_kW.csv`), each line ends with a comma.
