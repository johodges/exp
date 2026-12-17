# CSIRO Grassland Fires

The experiments are described in the following paper:

> N.P. Cheney, J.S. Gould and W.R. Catchpole. The Influence of Fuel, Weather and Fire Shape Variables on Fire-Spread in Grasslands. International Journal of Wildland Fire, 3(1):31–44, 1993.

The two cases in this folder were first simulated with FDS in:

> W. Mell, M.A. Jenkins, J. Gould and P. Cheney. A physics-based approach to modelling grassland fires. International Journal of Wildland Fire, 16(1):1–22, 2007.

In 1986 CSIRO burned grassland plots near Darwin, Australia. Case C064 was a 100 m by 100 m plot of kerosene grass and Case F19 a 200 m by 200 m plot of kangaroo grass (Validation Guide). All files hold a few values read from the results of each fire. None of them is an instrument record. The repositories do not record which figure or table of which paper any of the files came from.

## Head fire position: `Case_C064_exp.csv`, `Case_F19_exp.csv`

Columns: `Time` (s) and `Front` (m), the distance of the head fire from the ignition line. Each file has three points:

- C064: 15 m at 27 s, 42 m at 53 s, 100 m at 100 s.
- F19: 80 m at 56 s, 120 m at 86 s, 200 m at 138 s.

The Validation Guide states that the experimental points were determined from aerial photography. The files were added on November 3, 2014 (`641e735e3`, "FDS Validation: Add CSIRO Grassland Fires").

## Fire perimeters: `Case_C064_flame_position_data.csv`, `Case_F19_flame_position_data.csv`

These are fire perimeters at the same three times as the head fire positions. Each time has a column pair `<t> x` and `<t> y` (m). Here *x* is the downwind distance from the ignition line and *y* the crosswind distance, as labeled by the plotting script. A perimeter has 8 to 19 points. The values carry 13 significant digits and the points are irregularly spaced, so they appear to be digitized from figures. The files were added on November 30, 2020 (`f34f4e694`, "EXP: add CSIRO flame position data"). They are read only by `fds/Utilities/Python/scripts/CSIRO_Grassland_Fires.py`, which overlays them on FDS results for a paper figure and is not run by Firebot.

## Head fire depth: `Case_C064_head_depth.csv`, `Case_F19_head_depth.csv`

Columns: `Time` (s) and `Depth` (m). Each file holds a single constant depth at 0 s and 200 s: 7.1 m for C064 and 10 m for F19. The files were added on April 24, 2023 (`63c6de587`, "CSIRO Grassland Fires: add value for head fire depth"). The source of the values is not documented. No script or plot in the fds repository reads them.

## Notes

- For C064 at 53 s, the digitized perimeter reaches *x* = 46.3 m on the centerline, while `Case_C064_exp.csv` gives 42 m. At the other five times, the head fire positions agree with the leading point of the perimeters to within 2.5 m.
