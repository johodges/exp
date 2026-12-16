# USN High Bay Hangar Experiments

These data are taken from the following report:

> J.E. Gott, D.L. Lowe, K.A. Notarianni and W.D. Davis. Analysis of High Bay Hangar Facilities for Fire Detector Sensitivity and Placement. NIST Technical Note 1423, National Institute of Standards and Technology, Gaithersburg, Maryland, February 1997.

The report is in the FDS validation test reports folder on Google Drive as
`USN_Hangars_Test_Report.PDF`.

JP-5 and JP-8 pool fires were burned in two U.S. Navy aircraft hangars: a 15 m high hangar at Barbers
Point, Hawaii (13 tests, February 1995) and a 22 m high barrel-vaulted hangar at Keflavik, Iceland
(22 tests, May 1995). The repository holds thermocouple time histories for 8 of the Hawaii tests and
18 of the Iceland tests. The report shows these measurements only as plots and summary tables, so the
time series must come from electronic records. Where those records came from is not documented.
Page numbers below are the report's printed page numbers. The PDF page is 12 higher.

## Hawaii, 15 m facility: `USN_Hawaii_ExpData_Test_NN.csv`

- Tests 1–7 and 11 of Table 9 (p. 49). File `06` is the report's test 6b. Test 6a was aborted. Tests
  1–6b had a draft curtain. It was removed for tests 7–13. Not included: test 8 (2.5 m pan without
  curtain), test 12 (0.6 m pan), test 13 (doors open) and the wood crib tests 9 and 10. No record
  says why tests 8, 12 and 13 were left out.
- Columns: `Time` (s), then 60 thermocouple temperatures (°C): `C1`–`C12`, `N1`–`N11`, `W1`–`W11`,
  `S1`–`S10`, `E1`–`E16`. The names and positions are those of Figure 18 (p. 35). `C1` is the ceiling
  thermocouple above the fire centre. `C2`–`C12` are on the plume centreline and in a cross pattern
  1.52 m to 6.1 m below the ceiling. The other names are ceiling-jet thermocouples, thermocouple trees
  and smoke-filling thermocouples along the four axes. On p. 64 the report gives `C1` and the ring at
  1.5 m and 3.0 m (`N11`, `S10`, `E16`, `W11`, `N10`, `S9`, `E15`, `W10`) as 0.15 m below the
  ceiling. The instrumentation section (p. 34) gives 0.31 m for the array over the fire.
- Time: 10 s steps from 0, ending at 530–980 s. Time 0 appears to be ignition. In tests 2–7, `C1`
  starts to rise 20–40 s after time 0. The ignition times in Table 9 are later (90–370 s for the
  included tests). The report says the data system was already recording background data before
  ignition, so those times appear to be on the data system's clock. Each file ends within 10 s of the test duration in Table 9.
- Values are given to 0.1 °C.
- Spot checks against Table 16 (p. 61):
  - The first `C1` value matches the ambient temperature to within 0.6 °C in all eight tests.
  - The peak `C1` value is within 2.4 °C of the "Center Temp. Max." column in seven tests. For
    test 7 the file has 106.5 °C and the table has 101 °C. Exact agreement is not expected. Table 16
    does not say how that column was obtained, and the centre temperatures the report gives elsewhere
    (Tables 12 and 18) are 90 % of the temperature range over steady burning (p. 64).
- Spot check against Figure 26 (p. 66), which plots, for tests 4, 5 and 6b, the highest reading of the
  nine thermocouples within 3.0 m of the centre. The same maximum computed from the files matches
  the figure's magnitudes and main features, such as the test 5 dip around 200–300 s. However, the
  drop in temperature at the end of each test comes about 25–40 s earlier in the files than in the
  figure. The cause was not determined.

## Iceland, 22 m facility: `USN_Iceland_ExpData_Test_NN.csv`

- Tests 1–7, 9–15 and 17–20 of Table 40 (p. 155). Not included:
  - Test 8: the report has no data for it ("equipment malfunction", footnote to Table 43).
  - Test 22: the simulated spill test.
  - Tests 16 and 21: both were in the first commit and were removed on 2011-04-26 (`34feceb11`). The
    commit message gives no reason. In those first-committed files, every row of test 16 from 384 s
    on was identical to test 15. The same was true of test 21 and test 20.
- Columns: `Time ` (s), then 60 thermocouple temperatures (°C), then `Max`. The first two headers,
  `Time ` and `C `, carry a trailing space. The thermocouple names and positions are those of
  Figure 61 (p. 140):
  - `C` is at the ceiling above the fire centre. `Ca`–`Cd` are on a tree beneath it.
  - `N1`–`N2`, `S1`–`S7`, `W1`–`W5` and `E1`–`E7` are along the ceiling, at the distances from the
    centre marked in the figure.
  - Suffixes `a`, `b`, `c` and `d` mean 1.5, 3.0, 4.6 and 6.1 m below the ceiling.
  - `S5d`–`S7d` are in the adjacent bay. `E7a` is on the side wall.

  In the text describing Tables 43 and 49, `C`, `N1`, `S1`, `E1` and `W1` are 0.3 m below the
  ceiling.
- `Max` is the row maximum of the 60 thermocouple columns. It was added on 2011-04-04 (`678ce9458`).
  It still matches the row maximum in every file except tests 1, 2 and 9 (see S7 below).
- Test 9 has one more column after `Max`, with an empty header. It was added in `548124972` (see
  below). Its values equal `S7` minus a further 1.7 °C on every row. Its purpose is not recorded.
- Time: 12 s steps from 0, ending at 348–1068 s. Time 0 appears to be ignition. In tests 5, 6, 14
  and 20, Table 40 gives ignition times of 207–639 s, yet `C` starts to rise 36–48 s after time 0.
  The report says that at ignition "all data systems began recording or indicated ignition time".
- The files were first committed on 2011-04-01 (`a59dfa6c7`). After the first row, most values in
  that version had several decimal places, such as 9.4667. In most files nearly all values were
  multiples of 1/30 °C. The commit of 2011-04-04 rounded every value to 0.1 °C. No record says how the 12 s values were
  produced from the original records.
- Footnote b of Table 40 marks tests 18–20 as using the "ceiling jet thermocouple configuration". The
  report says the ceiling thermocouples were rearranged for these tests (p. 153 and the discussion of
  the test 18 and 20 ceiling jet). The files for tests 18–20 still use the same column headings as the
  other tests. Which physical position each column held in those tests could not be determined.
- Spot checks against the report:
  - The first `C` value matches the ambient temperature in Table 40 to within 1.7 °C in all 18 tests.
  - In Tables 43 (p. 165) and 49, the `C` values are 90 % of the range over steady burning. In every
    test the peak `C` in the file is equal to or above that value, after rounding. For test 18, this
    holds only when the copied rows at the end of the file (see Notes) are excluded.

## Later edits to the files

- 2011-03-07, `e39e69123` and `f5a40b205` (Hawaii): the files were added with a title row such as
  `Test 2`. The title row of the test 11 file read `Test 1`. The ambient temperature, peak and length
  of that file match test 11 in Tables 9 and 16, not test 1. The title rows were removed the same day
  without changing the data.
- 2011-04-13, `ce2f5ebf5` (Iceland): empty trailing rows were removed from tests 1, 9, 10 and 11.
- 2011-06-07, `8f5be4aac` (mcgratta, "Clean up a few USN_Hangar experimental data files"):
  - Hawaii test 3: the row at 580 s was deleted, which leaves a 20 s gap. In that row `C1` read
    76.2 °C, against 49.9 and 48.4 °C in the neighbouring rows.
  - Hawaii test 5: `C1`–`C12` and `S6`–`S10` from 210 s to 300 s were replaced by `NaN`. The commit
    does not say why. On p. 64 the report says that in test 5 a drop in maximum temperature between
    180 s and 300 s coincided with fire whirls.
  - Iceland test 18: the rows at 600 s and 612 s were deleted, which leaves a 36 s gap. At 600 s,
    `C`, `Ca`, `N1` and `S1` had read 0.0 °C.
- 2011-06-07, `548124972` (Taylor Myers, "Cleaned up plotting in USN_Hangars cases"):
  - `S7` in Iceland tests 1, 2 and 9 was lowered by a constant 1.7, 1.3 and 1.7 °C. No reason is
    recorded. `Max` was not recomputed, so in those three files it still reflects the old `S7` in 25,
    19 and 16 rows.
  - An unnamed column was appended to Iceland test 9, holding `S7` lowered by a further 1.7 °C.
  - Iceland test 19 was cut from 1068 s to 348 s. Its rows from 360 s on had been identical to
    test 18.

## Notes

- Several Iceland files end with rows that also appear, value for value, in other tests' files. These
  shared rows were already in the first commit (`a59dfa6c7`). Except where a test is named as the
  source below, which test they were really measured in cannot be determined.
  - Tests 3–7: rows from 576 s (tests 4–7) or 588 s (test 3) to 672 s are identical. From 600 s they
    are also identical to test 2, apart from the shifted `S7`. `C` drops suddenly at 576 s in tests 5,
    6 and 7 (32.0, 29.0 and 43.2 °C down to 21.1 °C) and at 600 s in test 3 (21.3 to 13.0 °C), to
    values that continue test 2. Table 40 gives test durations of 609–638 s for tests 3–7.
  - Test 10: most columns of the last row (552 s) match test 9. `C` falls from 19.9 °C to 10.9 °C.
  - Test 14: the rows at 552 s and 564 s are identical to test 13. `C` falls from 88.5 °C to 39.8 °C.
  - Tests 15, 17, 18 and 20: the rows from 984 s to 1068 s are identical in all four files. Tests 15
    and 17 are also identical from 816 s. In test 18, `C` jumps from 35.5 °C to 81.9 °C at 984 s.
- The FDS validation plots compare the maximum of `C`, taken over 0–1000 s for Iceland test 18. That
  maximum is 83.6 °C at 996 s, which is in the copied rows. Before 984 s the highest value in the
  file is 69.9 °C at 492 s. For the other tests, the shared rows do not change the maximum of `C` or
  `C1`.
- Hawaii and Iceland use different names for the central ceiling thermocouple: `C1` and `C`.
