# Sandia Ethane, Ethylene and Isopentane Jet Fires

The FDS Validation Guide cites the following report for these experiments:

> A. Luketa, S. Adee, R. Allen and A. Cruz-Cabrera. Fire and Thermal Experiments in Support of the Model Evaluation Protocol for LNG Facility Fires. SAND2025-11078, Sandia National Laboratories, Albuquerque, New Mexico, September 2025.

The experiments are also described in Section 4.2.3 of the following report, which documents the Sandia model validation database (a spreadsheet) for fires at LNG facilities:

> A. Luketa. Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2). SAND2026-19311, Sandia National Laboratories, Albuquerque, New Mexico, April 2026.

Neither report is in the FDS validation test reports folder on Google Drive. Both are available from OSTI. SAND2025-11078 could not be obtained for this review, so the values have not been checked against it. SAND2026-19311 describes the measurements but tabulates no heat flux or flame data for these tests. All the files hold steady-state averages. There are no time histories. Where the values were taken from is not documented.

Three jet fires, one for each fuel, were run at Sandia's Lurance Canyon Burn Site. In each, the fuel was released through a 5/8 in orifice 1 m above the ground. SAND2026-19311 (Table 4-48) gives exit mass flow rates of 1.9 kg/s (ethane), 1.7 kg/s (ethylene) and 2.3 kg/s (isopentane).

## Heat flux (`<fuel>_jet.csv`)

`Exp` is the radiometer label, R1 to R40. SAND2026-19311 describes 40 wide-angle total heat flux gauges with a 180° view angle, all aimed horizontally. Their positions are in the FDS input files.

`HF` is the average incident heat flux (kW/m², units inferred from the plotting script) during steady state. `NaN` marks a radiometer with no value. Why a radiometer has no value is not recorded.

## Flame geometry (`<fuel>_jet_flame.csv`)

- `Length`: average horizontal flame length (m) during steady state, projected onto the north–south axis (the release direction) as seen from the east cameras.
- `Height`: average vertical flame height (m), projected in the same way.

These definitions are from SAND2026-19311. The Validation Guide quotes projected flame lengths up to 17.3 m, which matches the isopentane value here.

The file has two rows, at `Time` = 10 s and 40 s, with identical values. The time column is not a measurement.

## Use in the FDS validation scripts

`Utilities/Python/scripts/Sandia_Jet_Fires.py` in the fds repo pairs each `HF` value with the last row of the FDS device file. After dropping pairs with a `NaN`, it writes `Ethane.csv`, `Ethylene.csv` and `Isopentane.csv` (columns `Index`, `Heat Flux`) into this folder and into the output folder. Dataplot reads those generated files. They are not committed.

## History

The files were added in July 2026 (commit "Sandia Jet Fires").
