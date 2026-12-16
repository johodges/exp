# Phoenix LNG Fire Experiments

These data are taken from the following report:

> T. Blanchat, P. Helmick, R. Jensen, A. Luketa, R. Deola, J. Suo-Anttila, J. Mercier, T. Miller, A. Ricks, R. Simpson, B. Demosthenous, S. Tieszen and M. Hightower. The Phoenix Series Large Scale LNG Pool Fire Experiments. SAND2010-8676, Sandia National Laboratories, Albuquerque, New Mexico, December 2011.

The report is in the FDS validation test reports folder on Google Drive as `Phoenix_LNG_Fires_and_Sandia_Methane_Burner_Test_Report.pdf`. The same report describes the Sandia Methane Burner tests (see `../Sandia_Methane_Burner`).

Sandia ran two LNG pool fires on water in 2009. The pools were about 21 m (Test 1) and 83 m (Test 2) in diameter. Each file is a short table of time-averaged values transcribed from the report. There are no time histories.

## Wide-angle heat flux (`PhoenixNN_HF.csv`)

The files hold the heat flux (kW/m²) from the wide-angle radiometers (gauges 6, 8 and 10) on the three towers of the North, East, South and West spokes. `Pos-<spoke>-Wide` is the distance (m) and `<spoke>-Wide` the heat flux.

- The heat fluxes are the steady-period averages, uncorrected for atmospheric transmission. They come from Table 21 (Test 1, 390–500 s) and Table 44 (Test 2, 250–300 s). The report also gives transmission-corrected values (Tables 27 and 50). These are not used. Standard deviations are not stored.
- The distances are not the nominal tower distances from the pool center (110 m, 160 m, 210 m). They are the distances from each tower to the flame center of gravity, which moved with the wind. They come from the radiant fraction tables, Table 28 (Test 1) and Table 51 (Test 2), and agree with the time-dependent CG distance tables at about 396 s (Test 1) and 258 s (Test 2).
- `NaN`: the report gives no reading for East tower 1 in Test 2.

## Narrow-angle heat flux (`PhoenixNN_NAHF.csv`)

These files hold the heat flux (kW/m²) from the narrow-angle radiometers on the North and South spokes. `<spoke>_Height` is the spot height (m), the height on the flame at which the radiometer was aimed, and `<spoke>_Flux` is the heat flux. There are seven rows: gauges 1–5 on tower 1 (aimed at five heights), then gauge 7 on tower 2 and gauge 9 on tower 3. The fluxes are the uncorrected averages in Tables 21 and 44.

- Test 1 spot heights are the measured spot-center heights in Table 20, not the nominal ones. Some gauges had shifted, so North towers 2 and 3 were aimed at 171.4 m and 134.0 m instead of the nominal 35 m.
- Test 2 spot heights are the nominal heights of Tables 41 and 44 (15, 30, 55, 85, 120 m) for gauges 1–5. The two rows for gauges 7 and 9 are listed at 120 m. The report gives a spot height of 55 m for them.
- Many values are `NaN` although the report gives a reading. In Test 1 only North gauge 1 and South gauges 1 and 2 are kept. In Test 2, North gauges 4 and 5 and South gauge 5 are dropped. The South tower 2 and 3 narrow-angle gauges have no reading in the Test 2 report. Which readings were kept and why is not recorded.

## Flame height and tilt (`PhoenixNN_Flame_Height.csv`, `PhoenixNN_Flame_Tilt.csv`)

Each file has two rows, at `Time` = 0 s and 100 s, with identical values. The time column is not a measurement.

- Test 1: `L_F` = 70 m and `tilt` = 50°. The report gives an average flame length of about 70 m along the tilted flame (the average vertical height was about 34 m) and an average tilt from vertical of about 50°.
- Test 2: `L_F` = 146.2 m, the average flame height at 250–300 s (Table 46, average of the four spoke cameras, ±7.8 m). The report says only that there was "very little flame tilt", so the source of the 5° in `Phoenix02_Flame_Tilt.csv` is not documented.

## Notes

- In `Phoenix02_HF.csv` the South tower 2 distance is 136.9 m. Tables 47 and 51 give 136.8 m.
- `Utilities/Python/scripts/Phoenix_LNG_Fires.py` in the fds repo reformats only the FDS output. It hard-codes the same positions and spot heights for the FDS results, except that it uses 174.4 m for the Test 1 North gauge 7 spot height (171.4 m here and in Table 20) and 136.8 m for the Test 2 South tower 2 distance.
- The heat flux files were added in August 2021, the flame height and tilt files in August 2021, and the narrow-angle files in September 2021, all by mcgratta.
