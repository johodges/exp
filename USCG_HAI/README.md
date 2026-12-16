# USCG/HAI Water Mist Suppression Tests

These data are taken from the following report:

> G. Back, B. Lattimer, C. Beyler, P. DiNenno and R. Hansen. Full-Scale Testing of Water Mist Fire Suppression Systems for Small Machinery Spaces and Spaces with Combustible Boundaries, Volume I. Report No. CG-D-21-99, I, U.S. Coast Guard Research and Development Center, Groton, Connecticut, October 1999.

The report is in the FDS validation test reports folder on Google Drive as
`USCG_HAI_Small_Space_Mist_Report.pdf`.

Hughes Associates tested five water mist systems against heptane spray and pan fires in a simulated
machinery space aboard the test vessel *State of Maine*. The repository holds only the extinguishment
times of the spray fires for four of the systems, transcribed from Table 5 of the report and written
as step-function HRR curves. No measured time histories are included.

## `USCG_HAI_HRR.csv`

- Columns come in pairs, `Time_<Q>_<V>_<S>` (s) and `HRR_<Q>_<V>_<S>` (kW), where
  - `<Q>` is the nominal fire size: `1000`, `500` or `250` kW;
  - `<V>` is the ventilation: `C` closed, `N` natural (door), `F` forced;
  - `<S>` is the mist system: `Gr` Grinnell AquaMist, `Na` U.S. Navy, `Fo` Fogtec, `Fi` Fike Micromist.
- Each pair has three rows: (0, HRR), (*t*ₑ, HRR), (*t*ₑ, 0), i.e. a constant HRR that drops to zero at
  the extinguishment time *t*ₑ.
- The HRR is the estimated heat release rate of the spray fire from Table 1 of the report: 1.13 MW
  (P54 nozzle), 0.59 MW (P40) and 0.29 MW (P28). The report says these were estimated from the fuel
  nozzle pressure measured during the tests.
- *t*ₑ is the extinguishment time from Table 5 ("System Capabilities Test Results"). All 36 values
  were checked against the table and agree.
- Where Table 5 says the fire was not extinguished ("No"), the file has 600 s. The report says each
  test continued until extinguishment or until 10 minutes after the start of mist discharge (inferred
  to be the reason for 600 s; not recorded).
- The fires were ignited and allowed to burn for one minute before the mist system was activated.
  The report does not define the time origin of the extinguishment times explicitly.

## Notes

- The Chemetron CFS system, the pan fire tests and the combustible boundary tests in the report are
  not included.
- In the validation plots the "max" of the time column, i.e. *t*ₑ, is compared with FDS
  (`fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`).
- History: the file was created on 2011-03-18 with the Grinnell cases (commit 90f2dbd2c, mcgratta).
  Three 6000 kW cases (`Time_Test_29`, `Time_Test_45`, `Time_Test_50`, with *t*ₑ = 13, 92 and 55 s)
  were added on 2011-05-06 (commit eb86c5ffe) and the Navy, Fogtec and Fike columns on 2011-06-10
  (commit e194cc678). The 6000 kW columns were removed on 2015-12-30 (commit a675a5e80, "Remove 6 MW
  USCG cases"). Their source is not documented; this report (Volume I) does not mention 6 MW fires or
  Tests 29, 45 and 50.
