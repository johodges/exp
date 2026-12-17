# Moody Chart

These files are not measurements. `moody_chart.csv` is calculated from the analytical laminar friction factor and the Colebrook equation, and `moody_fds.csv` holds FDS results from 2009. The FDS Verification Guide (section "The FDS Moody Chart") cites the following for the Moody chart and the Colebrook equation:

> L.F. Moody. Friction Factors for Pipe Flow. Transactions of the ASME, 66, 1944.

> B.R. Munson, D.F. Young and T.H. Okiishi. Fundamentals of Fluid Mechanics. John Wiley and Sons, 1990 (bibliography key `MYO`).

Neither is in the FDS validation test reports folder on Google Drive.

## moody_chart.csv

Friction factor, f, versus Reynolds number based on the duct height (hydraulic diameter), `Re_H`.

- `f(laminar)`: f = 24/Re_H for laminar flow between parallel plates, at Re_H = 100 (0.24) and 1990 (0.012).
- `f(RR=0)` to `f(RR=1.00e-1)`: f from the Colebrook equation, 1/√f = −2.0 log₁₀[(s/H)/3.7 + 2.51/(Re_H √f)], for relative roughness s/H = RR = 0, 1.00×10⁻⁶, 1.78×10⁻⁵, 3.16×10⁻⁴, 5.62×10⁻³ and 0.1, at 100 values of Re_H spaced evenly in log₁₀(Re_H) from 1995.3 (10^3.3) to 10⁸. The values have five significant figures.
- The row at `Re_H` = 1992 is empty.

This was checked by solving the Colebrook equation for every entry: all agree within 0.07 %, which is the rounding of the stored values. How the file was generated is not recorded.

## moody_fds.csv

Twelve pairs of `Re_H` and `f`, written in Fortran E format (three significant figures). These are friction factors computed by FDS for the turbulent and laminar channel cases. The file was committed by K. McGrattan on May 3, 2009 ("Commit moody cases") and replaced by new results on Jun 25, 2009 ("Change moody input files and commit results"), which is the version in this folder. They are not experimental data.

## Notes

- Neither file is read by the current plotting script, `fds/Utilities/Python/scripts/fds_moody_chart.py`, which computes the Colebrook curves itself (for RR = 0, 10⁻⁴, 10⁻³, 10⁻² and 10⁻¹) and reads the FDS results from the `out` repository.
- History: `moody_chart.csv` was added by R. McDermott on Apr 27, 2009, in `fds/Verification/Flowfields/channel` and then `fds/Verification/Flowfields`; the laminar column and the empty row were added on May 3, 2009. Both files were moved to `Validation/Moody_Chart/Experimental_Data` on Sep 16, 2009 ("Move Moody cases from Verification") and to this folder in August 2016, without change.
