# SNL Walls

The FDS Validation Guide cites the following report for these data:

> A. Luketa, S. Adee, R. Allen, and A. Cruz-Cabrera. Fire and Thermal Experiments in Support of the Model Evaluation Protocol for LNG Facility Fires. SAND2025-11078, Sandia National Laboratories, Albuquerque, New Mexico, September 2025.

The report is not in the FDS validation test reports folder on Google Drive and was not available for this README, so no values have been checked against it.

According to the FDS Validation Guide, Sandia heated two barrier walls, 1.6 m × 1.6 m and 20 cm thick, with a steel sheet (shroud) 5 cm in front of the wall that was heated by an external source. The concrete wall consisted of two 7.6 cm slabs with 5 cm of insulation board between them. The masonry wall was a single layer of 41 cm × 20 cm × 20 cm blocks filled with perlite. The ten files were added in August 2026 (commit message "SNL Walls") without further description. How they were extracted from the measurements or the report is not documented.

## Concrete wall

- `concrete_wall_shroud_temps_444.csv`: `Time (s)`, 0 s to 5700 s every 300 s, and `S1` to `S9`, the shroud temperatures (°C). The FDS input `concrete_wall.fds` uses them as the temperatures of nine shroud panels in a 3 × 3 grid, numbered by rows from top to bottom.
- `concrete_wall_A_temps_444.csv` to `concrete_wall_E_temps_444.csv`: temperature profiles (°C) through the wall at Locations A to E. `Distance` (m) is the depth from the heated face: 0, 0.0191, 0.0381, 0.0572 and 0.0762 m in the front slab, and 0.127, 0.1461, 0.1651, 0.1842 and 0.2033 m in the back slab. The other columns, `0` to `1.5`, are the profiles at 0 h to 1.5 h in steps of 0.25 h. The unit is inferred: `fds/Utilities/Python/scripts/SNL_Walls.py` builds the corresponding FDS columns, `0.25` to `1.50`, from every ninth row of the FDS profile output, which is written every 100 s, that is, every 900 s up to 5400 s (1.5 h).
- `SNL_concrete_wall.csv`: `Position` (depth, m) and `Location A` to `Location E` (°C). This is the `0.5` (0.5 h) column of the five profile files, copied exactly.

In the FDS input, Location C is at the centre of the wall, and A, B, D and E are 0.36 m from the centre horizontally and vertically. The validation plots use only Location C.

The meaning of the suffix `_444` is not documented. The shroud temperatures level off at about 445 °C, and the FDS input uses `TMP_FRONT=444` for the shroud.

## Masonry wall

- `masonry_wall_shroud_temps.csv`: `Time` (s), 0 s to 6300 s every 300 s, and `S1` to `S9`, the shroud temperatures (°C), as for the concrete wall. A later commit ("Clean junk from file") removed 207 rows from the end of the file. They were empty except for scattered values in the first column (times of 2700 s to 6300 s and numbers between 455.8 and 475.2).
- `masonry_wall_temps.csv`: `Time (s)`, 0 s to 6300 s every 300 s, and 75 thermocouples (°C). Each name has the form `<row>-<type><n>`:
  - `L`, `M`, `U`: lower, middle and upper position on the wall (inferred from the FDS input, which places them at heights of −0.43 m, −0.025 m and 0.38 m relative to the centre of the shroud).
  - `H`: heated (front) surface. `C`: back surface.
  - `F`, `M`, `R`: inside the block. According to the Validation Guide, `F` is 16 mm (5/8 in) inside the front surface, `M` is 10 cm (4 in) from the surface, along the flanges, and `R` is 16 mm from the rear surface.
- `SNL_masonry_wall.csv`: `Location` and `Temperature` (°C) for the same 75 thermocouples. This is the 1800 s row of `masonry_wall_temps.csv`, copied exactly.

The validation plots use only the `M` (middle) row of `masonry_wall_temps.csv`. The Validation Guide includes a photograph from the report showing the thermocouple locations in the middle block.

## Notes

- `SNL_concrete_wall.csv` and `SNL_masonry_wall.csv` both hold the state at 1800 s (0.5 h). Neither they nor the two shroud files are read by the validation plotting scripts. The shroud temperatures are entered in the FDS inputs as `RAMP` values.
