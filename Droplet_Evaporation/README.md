# Droplet Evaporation

These data are taken from five sources:

> A. Fujita, R. Kurose and S. Komori. Experimental study on effect of relative humidity on heat transfer of an evaporating water droplet in air flow. *International Journal of Multiphase Flow*, 36:244–247, 2010.

> P.M. Gavin. PROGRAM DROP: A Computer Program for Prediction of Evaporation from Freely Falling Multicomponent Drops. SAND96-2878, Sandia National Laboratories, Albuquerque, New Mexico, December 1996.

> D. Kolaitis and M. Founti. Comparing Evaporation Rates of Single Suspended Droplets. *10th Workshop on Two-Phase Flow Predictions*, European Research Community on Flow, Turbulence and Combustion, 2002.

> C. Maqua, G. Castanet and F. Lemoine. Bicomponent droplets evaporation: Temperature measurements and modelling. *Fuel*, 87:2932–2942, 2008.

> A. Snegirev, V. Talavov, I. Sheinman and S. Sazhin. An enhanced spray model for flame suppression simulations. *Proceedings of the European Combustion Meeting*, 2011. (Cited by the Validation Guide for the Taflin data.)

None of these publications is in the Google Drive folder, and none was checked against the files. The test conditions given below are from the Validation Guide, not from the files.

Every file holds one or more measured curves of droplet size, temperature or velocity against time. Only the Kolaitis files are recorded as digitized, in a commit message. The irregular time values of the Gavin, Maqua and Taflin files suggest that they were digitized too. The origin of the Fujita values is not documented.

J. Floyd added all the files on October 1, 2019 (commit `b3e27d5bf`). The next day (commit `f1cd14a81`) he removed byte-order marks, renamed the `Taflin` column to `d`, removed empty rows and corrected `fujita_T-T0.csv` (see below). The Maqua and Taflin files were renamed to lower case on October 2, 2019.

Each file has a row of column names followed by a row of units.

## Fujita et al.: `fujita_d2d02.csv` and `fujita_T-T0.csv`

These are water drops suspended in a heated vertical wind tunnel. The column names `Re60H30`, `Re150H30`, `Re60H0` and `Re150H0` give the drop Reynolds number, 60 or 150 (air speeds of about 0.8 m/s and 2.0 m/s), and the relative humidity, 30 % or 0 %.

- `fujita_d2d02.csv`: d²/d₀², the drop diameter squared and normalized by its initial value, at 5 s intervals from 0 s to 30 s.
- `fujita_T-T0.csv`: the change in drop temperature from its initial value (K), at 1.25 s intervals from 0 s to 30 s.

Both files use uniform time steps. In the first commit, the `Re150H30` column of `fujita_T-T0.csv` approximately repeated the time values (1.18, 2.50, 3.76, …). It was replaced with temperature changes the next day.

## Gavin: `gavin_557_ud.csv` and `gavin_769_ud.csv`

`Time` (s) and `U` (m/s) give the velocity of the vertical air stream that held a single water drop (557 µm or 769 µm initial diameter) at a constant height in a wind tunnel. The Validation Guide plots this as the drop terminal velocity. The times are irregular, given to 0.1 s, and start at 3.9 s and 5.8 s.

## Kolaitis and Founti: `kolaitis_<fuel>_d2.csv` and `kolaitis_<fuel>_T.csv`

These are suspended fuel drops in 94 °C air. The `<fuel>` in the file name is one of the following:

- `ethanol`: 1.26 mm drop, quiescent air.
- `decane`: 1.13 mm drop, quiescent air.
- `heptane_1`: 1.15 mm drop, quiescent air.
- `heptane_2`: 1.42 mm drop, air at 0.146 m/s.

`d^2` (mm²) is the square of the drop diameter and `T` (°C) is the drop temperature. Both are given at uniform time steps of 2 s, 5 s or 10 s.

The decane and heptane files were re-digitized on June 15, 2023 (commit `4b26ea4a8`, "redigitize Kolaitis plots"). Values changed by up to 0.6 °C and 0.03 mm², and the records were shortened:

| file | before | after |
|---|---|---|
| decane T | 100 s | 60 s |
| decane d² | 95 s | 60 s |
| heptane_1 T | 24 s | 20 s |
| heptane_1 d² | 25 s | 20 s |
| heptane_2 T | 95 s | 80 s |
| heptane_2 d² | 100 s | 80 s |

The commit message gives no reason for shortening them. The ethanol files are the 2019 versions.

`kolaitis_ethanol_T.csv` is not used. Its plot was removed from the Validation Guide and the dataplot configuration on June 15, 2023 (fds commit `b6fbbe8910`, "Edits to Kolaitis plots"), and the reason is not recorded. Its last point, 94 °C at 50 s, equals the air temperature.

## Maqua et al.: `maqua_acetone.csv` and `maqua_ethanol.csv`

`Time` (s) and `Data` (°C) give the temperature of a falling 140 µm drop of pure acetone or pure ethanol in 20 °C quiescent air, over the first 6 ms to 7 ms. The times are irregular, in steps of roughly 0.4 ms, given to 0.1 ms. The first point, 45.00 °C at t = 0, equals the initial drop temperature stated in the Validation Guide.

## Taflin: `taflin_43p9.csv` and `taflin_56p6.csv`

`t` (s) and `d` (µm) give the diameter of a suspended water drop, initially 43.9 µm or 56.6 µm, evaporating in dry air. There are 4 and 9 points with irregular times. In `taflin_56p6.csv` the diameter rises once, from 39.84 µm at 1.939 s to 40.42 µm at 2.009 s. The Validation Guide cites Snegirev et al. for these data, not an original publication by Taflin. Where the values were read from is not documented.
