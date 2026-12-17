# Atmospheric Dispersion: Stack Plume Rise

This folder holds no measurements. `plume_rise.csv` holds the equilibrium plume rise heights of an empirical correlation in the following book:

> R.B. Stull. Meteorology for Scientists and Engineers, 2nd edition. Brooks/Cole, Pacific Grove, California, 2000.

The Validation Guide (section "Stack Emission Plume Rise") gives the example taken from Stull. A 75 m stack releases gas with an exit velocity of 20 m/s, 180 K above an ambient temperature of 293 K, through an orifice of 2 m radius, into a 5 m/s wind. There are three stably stratified cases with temperature gradients of −4.8, −8.8 and +5.2 K/km. The equilibrium height is

*z*<sub>c</sub> = *z*<sub>s</sub> + 2.6 (*I*<sub>b</sub> *U*² / *N*<sub>BV</sub>²)<sup>1/3</sup>,

where *I*<sub>b</sub> is a buoyancy length scale and *N*<sub>BV</sub> the Brunt–Väisälä frequency.

## `plume_rise.csv`

Columns: `Time` (s) and `z_CL_1`, `z_CL_2`, `z_CL_3` (m), the centerline height for Cases 1 to 3. The file has no units row. The heights, 290 m, 443 m and 224 m, are the approximate values quoted in the Validation Guide. Each is written at t = 400 s and 900 s, the interval over which the validation plots compare it with the simulated plume height. The file was added on February 27, 2019 (`e9d8ef83f`, "FDS Validation: Add plume_rise correlation results").

## Notes

- With the inputs listed above, the expression gives 291 m, 445 m and 225 m. The file holds the rounded values quoted in the Validation Guide, which differ by less than 0.5 %.
