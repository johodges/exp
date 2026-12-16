# VTT Large Hall Tests

These data are taken from experiments described in the following report:

> S. Hostikka, M. Kokkala, and J. Vaari. Experimental Study of the Localized Room Fires: NFSC2 Test Series. VTT Research Notes 2104, VTT Technical Research Centre of Finland, Espoo, Finland, 2001.

The report is in the FDS validation test reports folder on Google Drive as `VTT_Large_Hall_Test_Report.pdf`.

Eight heptane pool fires were burned in the 19 m high VTT fire test hall. They cover three fire types. The FDS Validation Guide treats the three types as Cases 1, 2, and 3. The repo files are not the original records. They come from a spreadsheet named `ICFMP_BE#2.XLS`, in which the hall tests are Benchmark Exercise #2 of the International Collaborative Fire Model Project (ICFMP). The HGL files are derived from the thermocouple data.

## Thermocouples: `BE2_Case_n.csv`

- `Time` (s), every 60 s from 0 to 480 s (Case 1), 420 s (Case 2), or 360 s (Case 3).
- `T r.k` is the gas temperature (°C) of thermocouple *k* = 1–10 on rake *r* = 1–3. The report (Appendix B) gives the heights: 2, 4, 6, …, 16, 17, and 18 m above the floor.
- `T G.1` and `T G.2` are fire plume temperatures (°C) at heights of 7 m and 13 m. The FDS inputs place them at the positions that Appendix B gives for thermocouples G1.5 and G2.5, the centers of the two 3 × 3 grids above the pool.
- Temperatures are integers.

The spreadsheet `ICFMP_BE#2.XLS` was added to the repository in July 2007 (commit `7c0b4d9`) and deleted in February 2008 (commit `4be956e`, "Reorganize VTT data"). It has one sheet per case. The CSV values are identical to the spreadsheet values; only the time column header was changed from `Exp Time` to `Time`. The spreadsheet does not say how its 60 s values were obtained from the 1 s measurements described in the report. It also does not say whether each case is a single test or an average of replicate tests.

## Hot gas layer: `BE2_Case_n_layer.csv`

`Height` (m), `T_lower` (°C), and `T_upper` (°C) at the same times as the thermocouple files.

The FDS Validation Guide states that the HGL temperature and height were reduced from the average of the three thermocouple rakes, using the method described in its HGL chapter. The data confirm this. The algorithm of `Utilities/Python/scripts/layer_height.py` in the fds repository reproduces the files within 0.02 m and 0.05 °C (except at `t` = 0, see Notes). That algorithm averages the three rakes with equal weights, treats each thermocouple as representative of the band between the midpoints to its neighbors, uses a ceiling height of 19 m, and takes `T_lower` as the average of the three lowest thermocouples. The files were added in February 2008 (commit `0332a38`); the tool used then is not recorded.

## Notes

- In June 2008 (commit `bec5232`), the `Height` at `t` = 0 was changed to 19 m, the ceiling height, in all three layer files. The reduced values had been 9.13 m, 6.89 m, and 4.59 m. The commit message does not explain the change.
- The first temperature column of `BE2_Case_1.csv` is headed `T 1.10`, the same as the tenth column. It was `T 1.1` until commit `2ad64cf` (June 2016), a test commit described as "appended a '0' to a number". The data in the column are those of thermocouple T 1.1.
- The FDS Validation Guide says the HRR was calculated from the fuel mass loss rate, averaged over replicate tests. The HRR is not stored in this folder; it is entered in the FDS input files.
