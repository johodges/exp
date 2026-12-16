# FM Parallel Panel Experiments

The FDS Validation Guide cites the following report for these data:

> P.A. Beaulieu. Parallel Panel Experiments of FRP Composites. Technical Report 0003024286, FM Global, Norwood, Massachusetts, December 2007.

The report is not in the FDS validation test reports folder on Google Drive and was not available for this README, so no values have been checked against it.

According to the FDS Validation Guide, Patricia Beaulieu of Worcester Polytechnic Institute measured the heat flux between two vertical parallel panels, 2.4 m high and 0.6 m wide, with a sand burner at the base, in experiments with inert walls and propane or propylene fires of 30 kW, 60 kW and 100 kW. `parallel_panel_results.csv` holds the vertical heat flux profile of the six fires. It was added in September 2009 ("FDS Validation: Commit FM Parallel Panels series.") without further description. Its origin is not documented.

## Heat flux profiles

`parallel_panel_results.csv`:

- `Height` (m): 0.0254, 0.3050, 0.6100, …, 2.1350 m. After the first point (1 in), the heights are 1 ft steps converted with 0.305 m/ft (inferred).
- `Test n Flux` (kW/m²), *n* = 1 to 6: heat flux to the panel. The Validation Guide describes these as side wall heat fluxes.
- The test numbers are defined only in the titles of the FDS input files (`fds/Validation/FM_Parallel_Panels/FDS_Input_Files`): Tests 1, 2 and 3 are propylene at 30 kW, 60 kW and 100 kW, and Tests 4, 5 and 6 are propane at 30 kW, 60 kW and 100 kW.

The values have two significant figures in most cases (for example, 38.0, 13.0, 4.7, 1.3), and several are 0.0 near the top. This suggests that they were read from plotted profiles (inferred), but this is not documented.
