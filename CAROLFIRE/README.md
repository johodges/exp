# CAROLFIRE Penlight Experiments

The experiments are described in the following report:

> S.P. Nowlen and F.J. Wyant. CAROLFIRE Test Report Volume 2: Cable Fire Response Data for Fire Model Improvement. NUREG/CR-6931/V2, U.S. Nuclear Regulatory Commission, Washington, DC, 2007.

This citation is as given in the reference list of Volume 3. The FDS bibliography cites the CAROLFIRE report as a whole (`CAROLFIRE`, NUREG/CR-6931, April 2008). The FDS validation test reports folder on Google Drive has `CAROLFIRE_Test_Report.pdf`, which is not Volume 2. It is Volume 3, which compares the THIEF model with these experiments:

> K. McGrattan. Cable Response to Live Fire (CAROLFIRE), Volume 3: Thermally-Induced Electrical Failure (THIEF) Model. NUREG/CR-6931, Vol. 3 / NISTIR 7472, U.S. Nuclear Regulatory Commission, Washington, DC, April 2008.

In the Penlight apparatus at Sandia National Laboratories, single electrical cables were heated inside a cylindrical shroud whose temperature followed a prescribed history. There are 35 such single-cable tests, PT-1 to PT-31 and PT-62 to PT-65, one file each (`CAROLFIRE_PT_n.csv`). The files are measured time histories. They were added in July 2009 (commit `1ba9f5f`), and the commit does not say where they came from.

## Temperatures: `CAROLFIRE_PT_n.csv`

One header row, then data. `Time` is in s, at about 1 s intervals. Most files start 50 s to 160 s before `t` = 0; PT-1, PT-8, and PT-10 start within 1 s of it. The shroud temperature begins to rise at about `t` = 0 (inferred from the data). All other columns are temperatures in °C. The units are not stated in the files; °C is inferred from the values and from the Validation Guide plots.

- `Shroud`: shroud temperature. Its peak is about 330 °C to 700 °C, depending on the test.
- `Cable n`: thermocouples on or in the instrumented cable. Most tests have `Cable 1` to `Cable 5` or `Cable 6`. PT-18, PT-31, PT-64, and PT-65 have only `Cable 1`, and PT-62 and PT-63 have `Cable 1` and `Cable 2`.
- `Conduit 1` to `Conduit 3`, then `Cable 4` onward: the conduit tests PT-7, PT-8, and PT-23 to PT-26.

Volume 3 states that thermocouples were placed on the cable surface and just under the jacket, and that only the two measurements just under the jacket were compared with THIEF. The files do not say which thermocouple position each `Cable n` column is.

The FDS validation scripts plot `Shroud` and `Cable 1`, or `Shroud`, `Conduit 2`, and `Cable 4` for PT-7, PT-8, and PT-23 to PT-26. The shroud temperature is an input to the THIEF calculation (FDS Validation Guide). The scripts also use the same cable column (`Cable 1` or `Cable 4`) to find the time at which the cable reaches its failure temperature.

As a spot check, `CAROLFIRE_PT_2.csv` agrees with Figure 4 of Volume 3:

- `Shroud` holds about 480 °C from 100 s to 800 s, then falls to about 190 °C at 1690 s.
- `Cable 1` is 470 °C at the first electrical short (864 s), peaks above 600 °C near 1300 s, and is about 480 °C at 1690 s.

## Notes

- In July 2009 (commit `4d9557a`), the cable columns of PT-7 and PT-8 were renamed from `Cable 1`–`Cable 5` to `Cable 4`–`Cable 8`, matching PT-23 to PT-26, where the cable columns follow the three conduit columns. In the same commit, a header row was added to `CAROLFIRE_PT_27.csv`, which had none.
- In December 2025 (commit `74792c7`), quotation marks were removed from the header of `CAROLFIRE_PT_1.csv`.
- Volume 3 gives the cable type, raceway (tray, conduit, or air drop), exposure temperature, and time to first electrical short for each test. These are not stored in this folder.
