# NRCC Facade Heat Flux Measurements

These data are taken from the following paper:

> I. Oleszkiewicz. Heat Transfer from a Window Fire Plume to a Building Facade. HTD Vol. 123, Collected Papers in Heat Transfer, American Society of Mechanical Engineers, 1989, pp. 163–170.

The paper is in the FDS validation test reports folder on Google Drive as `NRCC_Facade_Test_Description.pdf` (a scan, 8 pages). The FDS Validation Guide also cites I. Oleszkiewicz, Fire Exposure to Exterior Walls and Flame Spread on Combustible Cladding, Fire Technology 26(4):357–375, 1990.

The experiments were done by the Fire Research Section of the Institute for Research in Construction, National Research Council of Canada, with propane fires in a compartment of a 3-storey burn facility, venting through one of five window or door openings onto the facade above. `NRCC_Facade_exp.csv` is transcribed from Table 1 of the 1989 paper (journal page 166). It was added in July 2010 ("Add NRCC_Facade cases").

## Heat flux to the facade

`NRCC_Facade_exp.csv`:

- `Height` (m): 3.2, 4.2, 5.2 and 6.2. These are the heights of 0.5 m, 1.5 m, 2.5 m and 3.5 m above the top of the opening in Table 1, plus 2.7 m (inferred: in all the FDS inputs the top of the opening is at 2.7 m).
- `Win_<w>_<Q>_MW`: time-averaged total heat flux (kW/m²) for opening *w* and HRR *Q*. The table caption describes the values as time-averaged total heat flux density from propane fires.
  - *w* = 1 to 5 are the openings in the order of Table 1 and of the FDS Validation Guide: 0.94 m × 2.00 m, 0.94 m × 2.70 m, 2.60 m × 1.37 m, 2.60 m × 2.00 m, and 2.60 m × 2.70 m (width × height).
  - *Q* = 5, 6, 8 and 10 stand for the 5.5 MW, 6.9 MW, 8.6 MW and 10.3 MW columns of Table 1.
  - There is no `Win_1_10_MW`: Table 1 has no entry for opening 1 at 10.3 MW.

All 76 values in the file were compared with Table 1 and agree exactly (for example, `Win_3_10_MW` is 208.7, 122.4, 103.9 and 56.5 kW/m²).
