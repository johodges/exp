# FM/FPRF Data Center Experiments

These data are taken from the following reports:

> S. Thumuluru, B. Ditch, P. Chatterjee and M. Chaos. Experimental Data for Model Validation of Smoke Transport in Data Centers. FM Global, Norwood, Massachusetts, September 2014.

> J. Floyd, H. Boehmer and D. Gottuk. Validation of Modeling Tools for Detection Design in High Air Flow Environments, Final Phase II Report: Part 2, Task 4b and 4c: Full Scale Model Verification and Validation. Fire Protection Research Foundation, Quincy, Massachusetts, August 2014.

The reports are in the FDS validation test reports folder on Google Drive as
`FM_FPRF_Datacenter_Test_Report_Phase_1.pdf` (the FM Global test report) and
`FM_FPRF_Datacenter_Test_Report_Phase_2.pdf` (the Hughes Associates modelling report). Below they are
called the FM report and the Hughes report. Page numbers are the reports' printed page numbers.

FM Global ran the tests in a data center mock-up with a subfloor, cold aisles, a hot aisle (the
"server room") and a ceiling plenum, at two air exchange rates: 78 ACH ("Low", low fan speed) and
265 ACH ("High"). The repository holds:

- the measured velocity field and pressure drops of the flow-mapping tests;
- the light extinction measured by the Aspirated Laser in five smoke tests;
- averaged smoke concentrations as tabulated in the Hughes report.

None of the files records where its values came from. The provenance below comes from comparing the
files with the reports.

## `fm_datacenter_veltest_low.csv`, `fm_datacenter_veltest_high.csv`

- Sonic anemometer measurements at 78 ACH (`low`, 61 rows) and 265 ACH (`high`, 65 rows), one row per
  measurement point. There is no time column and there are no coordinates.
- Columns: `u`, `v`, `w` (mean velocity components, m/s); `u_rms`, `v_rms`, `w_rms` (m/s); `vel`;
  `vel_rms`.
  - `vel` = (u² + v² + w²)^½.
  - `vel_rms` = ((u·u_rms)² + (v·v_rms)² + (w·w_rms)²)^½ / vel.

  Both derived columns were checked and agree to 10⁻⁹ on every row.
- The values carry nine decimal places. The report tables (Tables D-1 and D-2, FM report pp. 117–120)
  give two, so the files must come from electronic data.
- The tables give the coordinates of each point. The files do not, so each row is identified only by
  its position. The FDS plotting script `Utilities/Python/scripts/FM_FPRF_Datacenter.py` pairs row
  *n* with the *n*-th velocity device of the FDS input.
  - The first 10 rows (the subfloor) are in the same order as the tables.
  - The other rows are in a different order from the tables.
- Comparison with the tables, rounded to 0.01 m/s:
  - `low`: 51 of the 61 rows match a row of Table D-1.
    - The 9 hot-aisle points at x = 2.44 m (file rows 32–40) match in every column except `w`, which
      has the opposite sign.
    - Row 61 matches no row of the table.
  - `high`: 37 of the 65 rows match a row of Table D-2 to the last digit. Row 29 matches its table
    point to within 0.005 m/s, which differs from the table only in rounding.
    - The 14 cold-aisle points (file rows 11–24) match except that `v` has the opposite sign.
    - In the 9 hot-aisle points at x = 2.44 m (rows 37–45), `w` is equal to −`u_rms` of the same row.
      The table gives quite different values there, for example −0.92 m/s where the file has −0.11.
    - Rows 32, 33, 36 and 65 match no row of Table D-2.
    - One table point does not appear in the file: the ceiling point (2.44, 7.01, 2.95) m with
      U = −0.85 m/s. The table lists two measurements at that location.

  The Hughes report (Section 5, Figure 13) defines its own coordinate system for the flow
  measurements. The FM report tables use the coordinate system of its Figures 2-5 and 2-6. Whether
  the sign differences are intended conversions could not be determined. They are not applied
  consistently: the subfloor points agree in sign with the tables in both files, and the cold-aisle
  `v` is reversed only in `high`.
- Added on 2015-01-30 (`bb88fb36b`, drjfloyd) and not changed since.

## `fm_exp.csv`

- One row at `Time` = 100 s and 22 columns:
  - `Low SF-CA`, `Low HA-CP`, `High SF-CA`, `High HA-CP` (Pa): mean pressure difference between the
    subfloor and the cold aisle, and between the server room and the ceiling plenum. The values 1.74,
    2.18, 20.9 and 17.3 Pa are those of Table 3-1 of the FM report (p. 44). Table 2 of the Hughes
    report (p. 11) gives the same values rounded.
  - `<Source> <Burner> <Flow> <Location>`, for example `C3H6 SF Low SF`: average Aspirated Laser smoke
    concentration (mg/m³) from the "Data" columns of Table 5 of the Hughes report (p. 30).
    - Source: `C3H6` (propylene burner) or `Cable`.
    - Burner location: `SF` subfloor or `HA` hot aisle.
    - Location: `SF` subfloor, `HA` the column the table calls "Ceiling", `CP` ceiling plenum.
    - "BDL" (below detectable limit) in the table is written as 0.
- The file replaced `fm_exp.csv.xlsx` (added 2015-01-30, `bb88fb36b`) on 2015-02-04 (`a000db872`, "Fix
  format of exp data file"). The spreadsheet had the same columns.
  - In the spreadsheet, the six cable values were 172, 0, 6, 7.2, 0 and 1.1, which agree with Table 5.
  - In the CSV they are 226, 0, 7, 8, 0 and 1.25. These values do not appear in either report, and
    their source could not be determined.
- The file is no longer used by the FDS validation scripts.
  - The Matlab plot that used it was replaced on 2018-05-03 (fds `c5d6d6d893`).
  - A Python script that read it (`fm_data_center.py`) existed in fds only from 2025-09-23 to
    2025-10-17.

## `fm_smoke_pres_exp.csv`

- Same columns as `fm_exp.csv`, with four identical rows at 100, 200, 300 and 400 s. The repeated rows
  give the plotting routine a constant line. The FDS validation plots use only the four pressure
  columns, compared over 160–200 s.
- Added on 2018-05-03 (`87aecc360`, dr_jfloyd). The values equal those of `fm_exp.csv`, including the
  changed cable values, with two exceptions:
  - `C3H6 HA Low SF` is 0.04 instead of 0.
  - `C3H6 HA Low HA` is 0.41 instead of 0.37.

  The source of these two values could not be determined. Table 5 of the Hughes report lists 0.04 as
  the FDS prediction, not the measurement, for the "Ceiling" location in this test.

## `c3h6_sf_low.csv`, `c3h6_sf_high.csv`, `c3h6_ha_low.csv`, `c3h6_ha_high.csv`, `cable_sf_low.csv`

- Time histories for the propylene burner in the subfloor (`c3h6_sf`) or the hot aisle (`c3h6_ha`) at
  both flow rates, and for the overheated cables in the subfloor at 78 ACH (`cable_sf_low`).
- Columns: `Time` (s), `Subfloor`, `HotAisle`, `Ceiling`, `K_Subfloor`, `K_HotAisle`, `K_Ceiling`. The
  first three data columns are light extinction
  (%/m) from the Aspirated Laser at the three sampling points that Appendix E of the FM report
  (pp. 121–122) calls Subfloor West, Server Room Center and Ceiling Plenum East. The FDS validation
  plots label this quantity obscuration (%/m). The mapping of the columns rests on the comparison with
  Table 4-19 below.
- Added on 2026-08-18 (`7ed91f9ff`, Jason Floyd, "New FM_FPRF_Datacenter exp files"). Values carry four
  decimal places.
- `K_Subfloor`, `K_HotAisle`, `K_Ceiling` (1/m, six decimals) were appended on 2026-11-22 (`cf709ed76`,
  Kevin McGrattan, "Add Extinction Coefficient"). They equal −ln(1 − O/100), with O the obscuration
  column (%/m), within rounding (5 × 10⁻⁷) in all five files. The commit changed no other value.
- Time: 1130–1132 rows, evenly spaced from 0 to exactly 1500 s. The spacing, 1500/(n − 1), is
  1.326–1.329 s.
- Comparison with Figures E-1 to E-3 of the FM report: features occur earlier in the files by a
  roughly constant factor of about 0.87–0.89. Examples:
  - The cable peak is at 264 s in the file and at about 300 s in Figure E-3.
  - The cable record ends at 1063 s in the file, about 1200 s in the figure.
  - The end-of-test drop of the propylene subfloor tests is near 1350–1400 s in the files and about
    1560 s in Figure E-1.

  The time column may therefore not be the measured time. How it was produced is not recorded.
- Some files end with repeated rows:
  - In `cable_sf_low.csv` the last 329 rows, from 1062.9 s to 1500 s, are identical, which appears to
    be padding after the end of the record.
  - `c3h6_ha_high.csv` ends with 47 identical rows (from 1437.6 s).
  - `c3h6_sf_high.csv` ends with 10 identical rows (from 1486.7 s).
- Spot checks against the average extinction in Table 4-19 of the FM report (p. 89):
  - `c3h6_ha_low` and `c3h6_ha_high` agree with the 78 ACH and 265 ACH hot-aisle burner tests. The
    100–1500 s means are within 0.5 %/m of the table.
  - `cable_sf_low` agrees with the 78 ACH cable test. The 200–1000 s means are 29.8 %/m (subfloor)
    and 1.9 %/m (ceiling plenum), against 30.4 and 1.9 %/m in the table.
  - `c3h6_sf_high` gives about 69, 0.9 and 6.2 %/m (subfloor, server room, plenum, 300–1400 s). These
    match the 78 ACH test in the table (71.8, 0.4 and 5.7 %/m), not the 265 ACH test (55.3, below
    detection limit, 1.3 %/m).
  - `c3h6_sf_low` gives about 58, 2.1 and 23 %/m. Its subfloor value is close to the 265 ACH test, but
    its plenum value matches neither test.

  Which test each of the two `c3h6_sf` files holds could not be determined.

## Notes

- In the fds repository, `Utilities/Python/FDS_validation_dataplot_inputs.csv` has extinction
  coefficient plots, added on 2026-11-22, that read the `K_Subfloor`, `K_HotAisle` and `K_Ceiling`
  columns of the five time-history files.
- The Hughes report averages the propylene tests over the steady period and the cable tests over the
  width at half the peak extinction (p. 30). The FM report averages over each whole test (p. 89).
  Their tabulated averages therefore differ.
