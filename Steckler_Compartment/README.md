# Steckler Compartment Experiments

These data are taken from the following report:

> K.D. Steckler, J.G. Quintiere, and W.J. Rinkinen. Flow Induced by Fire in a Compartment. NBSIR 82-2520, National Bureau of Standards, Washington, DC, September 1982.

The report is in the FDS validation test reports folder on Google Drive as `Steckler_Compartment_Test_Report.pdf`. It is a scanned document; printed page *n* of the body is PDF page *n* + 12.

The 55 `Steckler_Test_NNN.csv` files are transcribed from the per-test tables of Appendix B of the report. The 55 `Steckler_Test_NNN_layer.csv` files are reduced from them in this repository.

## Profile files `Steckler_Test_NNN.csv`

`NNN` is the test number used in the report. Appendix B has one table per test, Tables B-3 to B-57. Table B-3 (p. 35) is Test 10, for example, and Table B-6 is Test 612. Table B-1 is the key to these tables.

- `Height` (m) is the height of the sensor row. There are 19 rows, from 0.06 m to 2.11 m. The report tables give row numbers (2 to 20), not heights. Table B-3 states a vertical spacing ΔZ = 0.114 m.
- `T_in` (°C) is the room thermocouple column of the table, and `T_out` (°C) is the column for the connected space outside the opening.
- `T_L*`, `T_C`, and `T_R*` (°C) are the opening gas temperatures. `V_L*`, `V_C`, and `V_R*` (m/s) are the bidirectional probe velocities. Columns are left to right looking into the room. Their number (3 to 9) depends on the opening width.
- The report's velocity tables also have a column of zeros at each jamb. These columns are not in the files.
- Empty cells are `NaN`.

Appendix B describes the values as steady-state averages. The opening values are averages of 60 scans at 5 s intervals. The room temperatures are averages of 360 to 840 readings, depending on the opening. Table B-2 of the report estimates radiation corrections for the opening thermocouples. The files reproduce the tabulated values.

The validation plots use `T_in` for the room temperature profile and `V_C` for the centerline velocity.

Spot checks:

- All values of Test 10 agree with Table B-3.
- Rows 14 to 17 of Test 612 agree with Table B-6, except for one value changed in 2013 (see Notes).

## Layer files `Steckler_Test_NNN_layer.csv`

Each file has the columns `Height` (m), `Temp` (°C), and `Time` (s). Its four rows describe a two-layer profile: (0, *T*ₗ), (*z*ᵢ, *T*ₗ), (*z*ᵢ, *T*ᵤ), and (2.13 m, *T*ᵤ), where *z*ᵢ is the interface height. `Time` is 1500 s and 1800 s on the two middle rows and `NaN` on the others. The validation plots use the interface height on these two rows for the HGL depth comparison, with 2.13 m as the reference height.

The values are not from the report. They were recomputed from the `T_in` column using the method of Janssens and Tran, the method of `Utilities/Python/scripts/layer_height.py` in the fds repository:

- Each thermocouple represents the interval between the midpoints to its neighbors. The floor is at 0 and the ceiling at 2.13 m.
- *T*ₗ is the temperature of the lowest thermocouple.

This reproduces *z*ᵢ to within 0.005 m and *T*ₗ to within 0.05 °C in all 55 tests.

*T*ᵤ is reproduced to within 0.1 °C in all 55 tests only if the interval containing the interface is excluded when its thermocouple lies below the interface. The upper-layer integral is still divided by (2.13 m − *z*ᵢ). The current `layer_height.py` instead includes the part of that interval above the interface. With its rule, *T*ᵤ in 28 of the 55 files is 0.3 °C to 19 °C lower than recomputed. The commit that added the files does not include the script that produced them.

Table A-1 of the report lists its own interface heights and average layer temperatures. They differ from the files. For Test 10 (2/6 door, 62.9 kW, location A), Table A-1 gives 0.57 ± 0.28 m, 190 °C, and 72 °C, and the layer file gives 0.48 m, 180.1 °C, and 65.5 °C.

## History of changes in this repository

- **August 2008.** The data were added. Corrections followed in the same week, without details in the commit messages:
  - `T_in` values were corrected in Tests 13, 18, 19, 21, 22, 23, 116, 166, 210, 224, 324, and 510. Most changes were to a single digit, for example `98.3` became `58.3`.
  - A malformed number was fixed in Test 310, and an empty row was removed from Test 164.
  - Test 41 received the extra column `Height_Vel` (1.80 m to 1.40 m), and the opening values in the other rows were set to empty. The validation plots use `Height_Vel` with `V_C` for this test. The source of these heights is not recorded.
- **June 2009.** Empty cells were filled with `NaN`.
- **July 2011.** One row in each of six files was corrected ("Correct typos"). In four rows several values had lost their leading digit, for example `81.53` became `181.53`. In the other two, one value had extra digits: `223.46` became `23.46`, and `15464.00` became `15.64`.
- **May 2012.** The first layer files were added. Their values were different: for Test 10, 0.91 m and 201.7 °C. Their origin is not recorded, although 0.91 m is close to the neutral plane height *Z*ₙ = 0.912 m listed in Table B-3.
- **August 2013** (commit "Add HGL Height for Steckler").
  - The heights were changed from 0.06 m to 2.16 m (spacing about 0.117 m) to the present 0.06 m to 2.11 m.
  - The layer files were recomputed as described above.
  - Trailing empty columns were removed from Tests 163, 164, 544, and 612, and an empty last row from Tests 163 and 612.

## Notes

- The FDS Validation Guide states that the report's compartment height of 2.18 m is a misprint for 2.13 m.
- The August 2013 commit also changed 42 data values in 24 files. In each, digits matching an old height were replaced by the new height. Examples: `1.58` became `1.54`, `1.81` became `1.77`, `241.58` became `241.54`, and `0.41` became `0.40`. One case was checked against the report: in Test 612, `V_R1` at 1.54 m is 1.77 in the file and 1.81 in Table B-6. These values have not been restored.
- In Tests 114 and 116, the seventh height is still the old value, 1.46 m, instead of 1.43 m.
