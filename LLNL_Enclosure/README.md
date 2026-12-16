# LLNL Enclosure Fire Experiments

These data are taken from the following report:

> K.L. Foote. 1986 LLNL Enclosure Fire Tests Data Report. UCID-21236, Lawrence Livermore National Laboratory, Livermore, California, August 1987.

The report is in the FDS validation test reports folder on Google Drive as `LLNL_Enclosure_Test_Report.pdf`.

Sixty-four methane burner fires, 50 kW to 400 kW, were conducted in 1986 in the LLNL fire test cell. Most had forced ventilation; some had none or had the door open. All of the files in this folder were transcribed from tables in the report, and several values were later edited (see below).

## Summary data: `LLNL_nn.csv`

One file per test, `nn` = 01 to 64. Two header rows (names and units), then one row per tabulated time.

| Column | Units | Report column (Table 5) |
|---|---|---|
| `Test` | | Test |
| `Time` | s | Time |
| `Fuel Flow` | g/s | Fuel flow (CH 38) |
| `Air Flow` | g/s | Air flow (CH 39) |
| `Pressure` | Pa | Room pressure (CH 24) |
| `O2` | mol/mol | Oxygen concentration, top of room (CH 0), % by volume |
| `CO2` | mol/mol | CO₂ concentration, top of room (CH 1), % by volume |
| `West Upper TCs` | °C | Average of five upper west rake TCs |
| `West Middle TCs` | °C | Average of five middle west rake TCs |
| `West Bottom TCs` | °C | Average of five bottom west rake TCs |
| `West TC Average` | °C | Average of all 15 west rake TCs |
| `East TC Average` | °C | Average of all 15 east rake TCs |
| `Exit Duct TC` | °C | Exit duct gas temperature (CH 116) |

Table 5 of the report summarizes the measurements at selected times, 100 s to 1000 s apart. The rake averages are as given in the report. The files were added in December 2010 (commit `169a073`); the commit message does not say how they were made. Spot checks of Tests 14, 16, 17, 57, and 58 against the scanned Table 5 agree, except for the edits listed below. For example, the Test 14 air flow of 192 g/s at 3000 s, between 397 g/s and 390 g/s, is as printed.

The FDS validation scripts use `O2`, `CO2`, `West Upper TCs` and `West Middle TCs` (as the HGL temperature), and `Pressure`. CFAST also uses these files.

## Changes after transcription

- **Units.** In April 2018 (commit `35301f2`), O₂ and CO₂ were converted from % to mol/mol by dividing by 100, and the files were rewritten in fixed-width format.
- **Corrections.** The same commit corrected values that did not match the printed table, for example:
  - Test 7 `West Middle TCs` at 500 s: 9.8 → 98
  - Test 26 `West Middle TCs` at 2000 s: 65 → 165
  - Test 58 `O2` at 2000 s: 1428 → 14.28 %
  - Test 56 `Time`: 0.5 → 500 s
  - sign or decimal-point errors in temperatures in Tests 12, 17, 20, 22, 25, 33, 42, and 48 (for example −62 → 62 and 0.107 → 107)
- **Test 5 oxygen.** The report prints the Test 5 oxygen at `t` = 0 as 2.85 %. The 2018 conversion gave 0.0285, which was changed to 0.2085 in May 2018 (commit `e17974d`).
- **Test 59 CO₂.** The Test 59 `CO2` at 500 s was transcribed as 213 instead of 2.13 %, and so became 2.13 after the unit conversion. It was changed to 0.0213 in March 2026 (commit `d218560`), which matches the report.
- **Starting pressures.** For the tests listed in the Validation Guide's test matrix with no forced flow (Tests 1 to 8, 43, 45, 47, 48) or with natural ventilation through the open door (Tests 51, 52, 55, 60 to 64), the value at `t` = 0 was subtracted from every `Pressure` value, so that each test starts at 0 Pa. This was done for Tests 51, 52, 55, and 60 to 64 in October 2013 (commit `5b39675`) and for Tests 1 to 5, 7, 43, 45, 47, and 48 in April 2018 (commit `e8ed7ce`); in Tests 6 and 8 the starting value was already 0 Pa. The Validation Guide (pressure chapter) states the reason: the reported starting pressures of these tests ranged from 0 Pa to 10 Pa, and the report does not explain why they were not 0 Pa.

## Extinction: `LLNL_Extinction.csv`

Pairs of columns `Time_n` (s) and `HRR_n` (kW) for each test `n`. Each pair has three rows: the nominal HRR from `t` = 0, the same HRR at the end time, and zero at the end time. The HRR and end time of every test are those in the test matrix of the FDS Validation Guide. That matrix corresponds to the report's Table 4, which gives the nominal fire size Q̇ and the fire duration t_fire (the Δt column of Table 4 is the 5 s or 10 s data interval). The file was added in May 2018 (commit `def335b`), and quotation marks were removed from its header in December 2025 (commit `74792c7`).

The Validation Guide describes the experimental curve as the reported value, falling to zero at the reported extinction time. The validation scripts plot it only for the tests that self-extinguished: Tests 1 to 8, 22, 24, 25, 27 to 29, 32, 37, 39, 41, and 43 to 49. For the other tests, the end time is the end of the test, not an extinction time.

## Notes

- Two pressure values differ from the printed table in ways not explained by the starting-pressure adjustment:
  - Test 1 at 400 s: the report gives 12 Pa (3 Pa at `t` = 0), but the file has 28 Pa.
  - Test 57 at 4000 s: the report gives −95 Pa, but the file has −60 Pa (changed in commit `35301f2`).

  Neither change is documented.
- The first version of the files, `LLNL_Test_20.csv` (November 2010, commit `492b39e`), had no `Test` column. It was replaced by `LLNL_20.csv` a month later.
