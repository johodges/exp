# NIST/NRC Parallel Panel Experiments

These data are from the following report, as cited in the FDS Validation Guide:

> I. Leventon, M. Heck, K. McGrattan, M. Bundy and R. Davis. The Impact of Material Composition on Ignitability and Fire Growth. Volume 1: Full-Scale Burning Behavior of Combustible Solids Commonly Found in Nuclear Power Plants. NIST Technical Note, National Institute of Standards and Technology, Gaithersburg, Maryland, 2024.

The report is not in the FDS validation test reports folder on Google Drive, and it was not consulted for this README. The description below relies on the FDS Validation Guide (section "NIST/NRC Parallel Panel Experiments") and on the history of this folder.

Various materials lined two parallel panels, 0.6 m wide and 2.4 m tall, 0.3 m apart, with a 60 kW propane sand burner at their base. Each file is one experiment, named `Testn_Material_Rm`, where *m* is the replicate number. The data acquisition records the files came from are not in this repository, and the reduction from those records is not documented.

## Files

A header row and a units row. `Time` (s) from 0 s in steps of 10 s. `HRR` (kW) is the heat release rate. `HFn` (kW/m²) are heat fluxes. The gauge positions are not documented here. The number and selection of `HF` columns differ from test to test (none in 38 of the 66 tests, 3 to 16 in the others). Values have one decimal.

Several `HF` columns are constant for the whole test, for example `HF12` = 299.1 kW/m² in Test 1 and `HF7` and `HF8` in Tests 4 and 5. These are not measurements. The other tests with constant columns are 3, 7, 15, 17, 20, and 22.

## History

- August 2019 (commit `edd0f96`, K. McGrattan): 14 files, `Test_1_PMMA.csv` to `Test_14_Redboard.csv`. The line endings of `Test_3_PMMA.csv` were changed twice that month.
- May 2025 (commit `bd57e78`, "Add all data"): the 14 files were deleted and the 66 current files were added. The new files for Tests 1 to 14 are not the old ones renamed. They are longer, and their HRR differs: for example, the peak of Test 1 is 2520 kW instead of 2389 kW, and its record is shifted by 20 s. The reason for the change is not recorded. Test 10 was named `SIS_Redboard` in 2019 and `SIS_wire_R2` in 2025.
- May 2025 (commit `a2aae66`, "Fix a file"): in `Test65_RedCedar_R4.csv` the 13 heat flux columns were deleted and the record was extended from 470 s to 820 s. The HRR values up to 470 s did not change.

## Notes

- The FDS bibliography entry `Leventon:NIST_TN_2282` gives the type as NIST Technical Note but the number as 6196-1, so the key and the number do not agree. The citation above omits the number for that reason.
- The FDS validation plots use only `HRR`, from Tests 4, 5, 7, 11, 12, 13, 22, 43, and 65. The PMMA heat flux comparisons in the Validation Guide use data from the MaCFP repository (`Fire_Growth/NIST_Parallel_Panel`), not these files.
