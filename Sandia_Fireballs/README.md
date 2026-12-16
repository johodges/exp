# Sandia Ethane, Ethylene and Isopentane Fireballs

The FDS Validation Guide cites the following report for these experiments:

> A. Luketa, S. Adee, R. Allen and A. Cruz-Cabrera. Fire and Thermal Experiments in Support of the Model Evaluation Protocol for LNG Facility Fires. SAND2025-11078, Sandia National Laboratories, Albuquerque, New Mexico, September 2025.

The experiments are also described in Section 4.3.4 of the following report, which documents the Sandia model validation database (a spreadsheet) for fires at LNG facilities:

> A. Luketa. Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2). SAND2026-19311, Sandia National Laboratories, Albuquerque, New Mexico, April 2026.

Neither report is in the FDS validation test reports folder on Google Drive. Both are available from OSTI. SAND2025-11078 could not be obtained for this review, so the values have not been checked against it. SAND2026-19311 describes the measurements but tabulates no heat flux or fireball data for these tests. Where the values were taken from is not documented.

There were three fireballs, one for each fuel, each made by rupturing a vertical tank with linear shaped charges. SAND2026-19311 (Table 4-70) gives released masses of about 1150 kg.

## Heat flux (`<fuel>_fireball.csv`)

`Exp` is the radiometer label, R1 to R40. SAND2026-19311 describes the gauges as wide-angle total heat flux gauges with a 180° view angle. Their positions are in the FDS input files.

`HF` is the peak total heat flux (kW/m², units inferred from the plotting script). SAND2026-19311 lists the peak, not an average, as the measurement for validation. `NaN` marks a radiometer with no value. Why a radiometer has no value is not recorded.

## Fireball geometry (`<fuel>_fireball_flame.csv`)

These values come from the south (`_S`) and east (`_E`) infrared cameras:

- `D_S`, `D_E`: fireball diameter (m).
- `H_S`, `H_E`: rise height (m).
- `Duration`: fireball duration (s).

The dimensions are based on the region hotter than 1123 K (SAND2026-19311). The file has two rows, at `Time` = 5 s and 20 s, with identical values. The time column is not a measurement.

The Validation Guide quotes a maximum effective diameter of up to 78 m. The south and east diameters average 77.5 m (ethane), 78 m (ethylene) and 67.5 m (isopentane), which is consistent with that figure.

## Use in the FDS validation scripts

`Utilities/Python/scripts/Sandia_Fireballs.py` in the fds repo pairs each `HF` value with the maximum over time of the corresponding FDS device. After dropping pairs with a `NaN`, it writes `Ethane.csv`, `Ethylene.csv` and `Isopentane.csv` (columns `Index`, `Heat Flux`) into this folder and into the output folder. Dataplot reads those generated files. They are not committed.

## History

The heat flux files were added in July 2026 (commit "Sandia_Fireballs"), and the `_flame` files a day later (commit "Fireball data").
