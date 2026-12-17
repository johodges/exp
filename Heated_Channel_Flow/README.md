# Heated Channel Flow

These data are not measurements. They are direct numerical simulation (DNS) results for turbulent flow in a plane channel at a friction Reynolds number Re_τ ≈ 180, taken from:

> J. Kim and P. Moin. Transport of Passive Scalars in a Turbulent Channel Flow. NASA Technical Memorandum 89463, National Aeronautics and Space Administration, Moffett Field, California, September 1987.

> R. Moser, J. Kim and N. Mansour. Direct numerical simulation of turbulent channel flow up to Re_τ = 590. Physics of Fluids, 11:943–945, 1999.

Neither source is in the FDS validation test reports folder on Google Drive.

`heated_channel_dns_data.csv` is used in the FDS Verification Guide (section on the heated channel) to compare the FDS mean velocity and mean temperature profiles with DNS. Kim and Moin computed passive scalars with a uniform heat source and isothermal walls at molecular Prandtl numbers of 0.1, 0.71 and 2.0.

## heated_channel_dns_data.csv

The file holds several groups of columns, each with its own abscissa; shorter groups are padded with empty cells. All quantities are in wall units: y⁺ = y u_τ/ν, u⁺ = ⟨u⟩/u_τ, T⁺ = (⟨T⟩ − T_w)/T_τ.

- `yp_up_mean`, `up_mean`: mean stream-wise velocity u⁺ versus y⁺, 65 points from the wall (y⁺ = 0) to the channel center (y⁺ = 178). These are the y⁺ and Umean columns of the Moser, Kim and Mansour file `chan180/profiles/chan180.means` (Re_τ = 178.12, dated Dec 15, 1998, available from the public turbulence database at the University of Texas at Austin and its mirror at torroja.dmt.upm.es), rounded to three significant figures. This was checked against the published file: the first four rows and the last row agree to the three digits stored, and both have 65 points.
- `yp_Tp_mean`, `Tp_mean_Pr0p1`, `Tp_mean_Pr0p71`, `Tp_mean_Pr2p0`: mean temperature T⁺ for Pr = 0.1, 0.71 and 2.0 versus y⁺, 112 points from y⁺ = 1.33 to 181.2, with a single y⁺ column for the three Prandtl numbers.
- `yp_rms`, `Tp_rms_Pr0p1`, `Tp_rms_Pr0p71`, `Tp_rms_Pr2p0`: rms temperature fluctuation for the three Prandtl numbers versus y⁺, 294 points from y⁺ = 1.31 to 174.8.
- `y_delta_normal_heat_flux`, `TpWp_Pr0p1`, `TpWp_Pr0p71`, `TpWp_Pr2p0`: wall-normal turbulent heat flux versus y/δ (δ the channel half-height), 315 points from 0.014 to 0.996.
- `y_delta_TW_correlation`, `TpWp_cor_Pr0p1`, `TpWp_cor_Pr0p71`, `TpWp_cor_Pr2p0`: correlation coefficient between temperature and wall-normal velocity fluctuations versus y/δ, 331 points from 0.0056 to 0.990.

The temperature columns are attributed to Kim and Moin by the FDS Verification Guide (caption of the heated channel figure), which cites the 1987 NASA report. How they were obtained from that report (digitized from its figures or from an electronic data set) is not documented. The abscissas are irregular, not uniform, and carry up to ten significant figures, and the three Prandtl numbers share one abscissa in each group.

Only the mean velocity and mean temperature columns are used by the plotting script `fds/Utilities/Python/scripts/heated_channel.py`, which plots every third temperature point. The rms, heat flux and correlation columns are not used.

## Notes

- The file was added to the fds repository as `Verification/Turbulence/heated_channel_dns_data.csv` by R. McDermott on Aug 15, 2012 ("add dns data for heated channel cases"), with the temperature columns only. The next day (Aug 16, 2012, "updates to heated_channel cases") the columns `yp_up_mean` and `up_mean` were added at the front. The file was moved to the validation data in June 2016 and to this repository in August 2016 without change.
- The FDS input files for this series are in `fds/Validation/Heated_Channel_Flow`, although the comparison is published in the FDS Verification Guide.
