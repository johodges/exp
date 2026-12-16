# NIST/NRC Multiple Transient Combustibles Experiments

These data are taken from the following report:

> K. McGrattan. Heat Release Rates of Multiple Transient Combustibles. NIST Technical Note 2102, National Institute of Standards and Technology, Gaithersburg, Maryland, July 2020.

The report is in the FDS validation test reports folder on Google Drive as `NIST_NRC_Multiple_Transient_Combustibles.pdf`.

Forty calorimetry experiments on boxes, pallets, wood cribs, trash bins, tarps, and other transient combustibles were conducted under the 6.1 m by 6.1 m hood of the NIST National Fire Research Laboratory in December 2019 and February 2020. The report shows the heat release rate of each test in Figs. 3 to 42 and summarizes the tests in Table 2. `Multiple_Items_Test_n.csv` (n = 1 to 40) is the heat release rate of Test *n*.

## Files

One header row, `Time(s),HRR(kW)`. Time from 0 s in steps of 10 s; HRR (kW, one decimal) from oxygen consumption calorimetry. The values are slightly negative before ignition and after burnout. The HRR first exceeds 5 kW at 10 s to 60 s (at 10 s to 30 s in 35 of the 40 files). The report does not define time 0.

The files were added by K. McGrattan in June 2021 (commit `f1d13fe`) and have not changed since. The data acquisition records they came from are not in this repository, and how they were reduced to 10 s values is not documented.

Spot check against Table 2 of the report, for Tests 1, 2, 3, 4, 8, 13, 16, 17, and 25:

- The time integral of each file equals the total energy in Table 2 within 0.6 MJ.
- The peak of each file is 2 % to 7 % below the peak HRR in Table 2. The time of the peak agrees within 0.35 min, except Test 13 (25.2 min in the file and 23.1 min in Table 2).

## Notes

- Tests 22 to 24 (tarps) have peaks of 11 kW to 16 kW in Table 2, with uncertainties of 4 kW to 5 kW. Table 2 gives no total energy for Tests 22 and 23; the report says a missing value means the quantity was below its uncertainty.
- The FDS validation plots use 13 of these files.
