# DoJ/HAI Pool Fire Experiments

These data are taken from the following report:

> C.L. Mealy, M.E. Benfer, and D.T. Gottuk. Fire Dynamics and Forensic Analysis of Liquid Fuel Fires. U.S. Department of Justice Document Number 238704, Grant No. 2008-DN-BX-K168, Hughes Associates, Inc., Baltimore, Maryland, May 2012.

The report is in the FDS validation test reports folder on Google Drive as `DoJ_HAI_Pool_Fires_Test_Report.pdf`.

The FDS validation uses 44 tests of the "Diked Fire Test Series". In these tests gasoline or kerosene was burned on coated concrete or vinyl in square diked areas of 0.093 m², 0.372 m², and 1.49 m², at fuel depths of 1 mm to 20 mm. `DSF.csv` is the only file. It holds one burning rate per test, transcribed from tables in the report. There are no time histories.

## DSF.csv

- `DSFn` is test number *n* of the Diked Fire Test Series. The full test IDs are listed in Table A.2 of the report and in the FDS Validation Guide, for example `DSF1-C-CC-G-1-0.093`: coated concrete, gasoline, 1 mm, 0.093 m².
- The value is the peak 10 s average mass burning rate per unit area, converted from g/(s·m²) in the report to kg/(s·m²). It comes from:
  - Table 4.9 for the 0.093 m² tests (DSF1–8 and DSF25–32)
  - Table 4.10 for the 0.372 m² tests (DSF9–16 and DSF33–40)
  - Table 4.11 for the 1.49 m² tests (DSF17–22 and DSF41–46)
- Each value is written at `Time` = 0 s and 1000 s, so that it plots as a horizontal line against the FDS burning rate.
- `DSF23` and `DSF24` are 0. They are placeholders, not measurements. Table A.2 lists them as kerosene tests on the 1.49 m² concrete pad. Section 4.4.4 of the report says only gasoline was used at this size because kerosene pools could not be ignited, and Table 4.11 has no kerosene entries. The validation plots do not use these two columns.

The report explains the calculation in Section 4.3.2, for the pan fires: the peak 10 s average heat release rate is divided by the area of the spilled liquid measured just before ignition, and then by the effective heat of combustion of the fuel measured in the cone calorimeter (Eqs. 4-1 to 4-3). Tables 4.9 to 4.11 report the same quantity for the diked fires.

K. McGrattan added the file in June 2021 (commit `f1d13fe81`).

## Notes

- Spot check: all 44 values in `DSF.csv` agree with Tables 4.9, 4.10, and 4.11 of the report. For example, DSF1 = 0.010 and DSF25 = 0.016 (10 and 16 g/(s·m²) in Table 4.9), DSF39 = 0.035 (Table 4.10), and DSF46 = 0.042 (Table 4.11).
- The report gives the depth of DSF46 two ways. Table 4.11 lists the vinyl test as 15 mm. Table A.2 (ID `DSF46-C-V-G-20-1.488`, depth 20 mm) and the text of Section 4.4.4 (depths of 1, 2, 3, 4, 5, and 20 mm) say 20 mm. `DSF.csv` uses the value from Table 4.11, and the FDS Validation Guide table and the FDS input `DSF46_3cm.fds` use 15 mm.
