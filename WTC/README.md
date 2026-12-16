# WTC Spray Burner Experiments

These data are taken from the following report:

> A. Hamins, A. Maranghides, K.B. McGrattan, E.L. Johnsson, T.J. Ohlemiller, M.K. Donnelly, J.C. Yang, G.W. Mulholland, K.R. Prasad, S.R. Kukuck, R.L. Anleitner and T.P. McAllister. Federal Building and Fire Safety Investigation of the World Trade Center Disaster: Experiments and Modeling of Structural Steel Elements Exposed to Fire. NIST NCSTAR 1-5B, National Institute of Standards and Technology, Gaithersburg, Maryland, September 2005.

The report is in the FDS validation test reports folder on Google Drive as `WTC_Test_Report.pdf`.

As part of the NIST World Trade Center investigation, six 2–3 MW heptane or heptane/toluene spray
burner fires were run in a Marinite compartment containing steel trusses, bars and a column. The
steel was bare in Tests 1–3 and coated with SFRM in Tests 4–6 (Table 2-1, p. 12). For each test the
repository holds three files:

- the data acquisition record, reduced to 10 s intervals (`WTCP1Tn.csv`);
- a derived hot gas layer file (`WTCP1Tn_layer.csv`);
- the vent velocity and temperature measurements (`WTCP1Tn_velo.csv`).

None of the files records how it was produced from the original data.

## `WTCP1T1.csv` … `WTCP1T6.csv`

- One column per data channel: 352 data columns in Tests 1–4 and 351 in Tests 5–6, after `Time`.
  The column names appear to be the channel labels of the data acquisition system.
  - Gas analysers: `EO2`, `ECO2`, `ECO`, `SMCO2`, `SMCO` and their raw and `-R` variants.
  - Pressures: `PI*`, `PO*`, `PH*`.
  - Heat flux gauges: `HCe*`, `H1*`, `H2*`, `HCo*`, `HF*`.
  - Wall, ceiling, steel and gas thermocouples: `TC*`, `TU*`/`TM*`/`TL*` (truss), `TB*` (bars),
    `TCU*`/`TCM*`/`TCL*` (column).
  - The East and West thermocouple trees: `TTRE*`, `TTRW*`.
  - Slug calorimeters: `TSL*`.
  - Calorimetry and heat release rate quantities.
- Several columns are named `T` or `bad`. Appendix B of the report (p. 233 on) lists the instruments by
  channel number and location, not by these labels.
- Units are not given in the files. The FDS validation plots treat `T*` columns as °C, `H*` columns as
  kW/m² and `EO2`/`ECO2` as volume fractions. The checks below support °C for the steel thermocouples.
- Time: 10 s steps from −50 s, ending at 2660–6560 s. The report says data were recorded at 1 Hz
  (p. 13). How the 10 s values were obtained, by sampling or averaging, is not recorded.
- Time origin: in Tests 3–6 the gas temperatures start to rise between 0 and 10 s. In Tests 1 and 2
  they rise at about −25 s. The peak steel temperatures fit this too. They fall 10–40 s before the times
  quoted in Table 9-11 (p. 137) for Tests 1 and 2, and at about the quoted time for Test 3.
  - Tests 1–4 also contain `Time-cal`/`Time_cal` (= `Time` + 21.6 s) and `Time-adj`/`Time_adj`/
    `Timeadj` (= `Time` − 4.8 s).
  - Tests 5–6 contain only `Time_adj` (`Time` − 5.5 s and − 5.4 s).

  What these columns mean is not documented.
- Failed or open channels keep the logger's out-of-range values, such as −3.9 × 10¹² and 3.32 × 10³.
  Many of the unused columns hold them. `NaN` appears in Tests 4–6.
- Spot check: the peak steel temperatures in Tests 1–3 were compared with Table 9-11. The maxima of
  the following columns agree with the table to within 5 °C, except one entry:
  - `TB1S`/`TB3S`/`TB4S` (Bar A), `TB1I`/`TB4I` (Bar B);
  - `TCL1S`/`TCL2S`/`TCU3S` (column);
  - `TL3SA`/`TM1SA` (Truss A), `TL3SB`/`TM1SB` (Truss B).

  For Test 3, Truss A, the table gives 545 °C at "TU4". `TU4SA` peaks at 463 °C, while `TL3SA` peaks
  at 549 °C.
- History:
  - The files were in the first commit of the validation data (2007-05-02). The contents of the early
    versions of Tests 3–6 are not in the repository history, because the large files were stripped
    from it. They were restored on 2016-08-24 (`0281cfe1a`). Tests 1 and 2 can be followed from
    2008-03-24.
  - 2008-03-24, `e881cd517` (mcgratta): "Fix formatting".
  - 2008-05-07, `fae9acb3e`: "Clean up bad channels". In Test 1, two duplicate column names were
    renamed to `TB3S` and `TB4S`.
  - 2009-06-10, `905ffee4e`: blanks were replaced by `NaN`.
  - 2009-06-11, `68db04791` ("Eliminate multiply defined columns"): 33 columns were removed from
    Test 1, among them `CO2-R`, `CO-R`, `P1`–`P8`, `Load1`–`Load3` and `Pgas`.
  - 2012-12-04, `e50b8b74a` and `3d1e24066` (Kristopher Overholt): data judged bad were removed from
    Test 4 channels `TM2SB` and `TCU2S`. In the current file these channels are `NaN` over parts of
    the record.

## `WTCP1T1_layer.csv` … `WTCP1T6_layer.csv`

- Columns: `Time` (s), `Height` (m), `T_lower` (°C), `T_upper` (°C). Hot gas layer interface height and
  lower and upper layer temperatures.
- Time: 10 s steps from 0 s, ending at the same time as the main file. Tests 5 and 6 have some 9.9 s
  and 10.1 s steps. In Tests 1 and 2, `T_upper` is already 265–296 °C at 0 s, which is consistent with
  the main-file time base described above.
- Added on 2008-03-04 (`2e33a13ab`, mcgratta, "Commit experimental HGL data"). How these were computed
  is not recorded. The report (Section 4.4, pp. 36–37) applies a two-layer reduction to the East and
  West thermocouple trees.
- At the times used for Table 4-5 (p. 37), `Height` is close to the West tree values. At 850, 950, 800,
  3020 and 3000 s it is 1.23, 1.01, 0.99, about 1.11 and 1.11 m for Tests 1 and 3–6, against 1.16,
  1.04, 0.99, 1.17 and 1.11 m for the West tree. The East tree values are 0.97–1.48 m. For Test 2,
  `Height` is 1.34 m at 380 s and 1.02–1.04 m at 350–360 s, against 1.02 m in the table. This suggests
  the West tree was used, but that is not recorded.

## `WTCP1T1_velo.csv` … `WTCP1T6_velo.csv`

- Columns: `Time` (s), then the velocities `n Vel in` and `n Vel out` (m/s), then the temperatures
  `Tin n` and `Tout n` (°C). These come from the bidirectional probes and their thermocouples in the
  compartment inlet and outlet (Chapter 7). The header has irregular spacing, such as `8 Vel out ` and
  `Tin  2`.
- Time: 20 s steps from 0 s. In every test, including Tests 1 and 2, the outlet temperatures are near
  ambient at 0 s and rise by 20 s. The time origin of these files therefore appears to differ from
  that of the main file in Tests 1 and 2.
- Probes:
  - Tests 2–6 have inlet probes numbered 1, 2, 3, 6, 7 and 8, and outlet probes 1–10.
  - Test 1 has inlet probes 1–8 and outlet probes 1–8.

  Table 7-1 (p. 87) lists six inlet probes, numbered 1–6, and eight (Test 1) or ten (Tests 2–6)
  outlet probes. In Test 1, inlet columns 4 and 5 reach 354 °C and 365 °C, while the other inlet
  temperatures stay near ambient. The FDS validation plots use only inlet probes 1–3 and 6–8. How the
  file's inlet numbers map to Table 7-1 is not documented.
- Test 6 has `NaN` for `8 Vel in` from 0 s to 1580 s.
- The report applies a radiation correction to the probe thermocouples (Section 7.1.2). Whether these
  temperatures and velocities include it is not recorded.
- Added on 2012-12-14 (`7eebbe0d4`, mcgratta, "Add velocity data to WTC"). The values were not checked
  against the report, which presents the velocities only as plots.

## Notes

- The report gives fire durations of 14.3, 6.2, 16.3, 14.0, 51.2 and 50.3 min for Tests 1–6
  (Table 2-1). Each main file continues for 30–60 min after the end of its fire.
