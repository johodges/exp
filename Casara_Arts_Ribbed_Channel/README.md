# Casara and Arts Ribbed Channel

These data are taken from the following papers:

> L. Casara and T. Arts. Aerodynamic Performance of a Rib Roughened Cooling Channel Flow with High Blockage Ratio. Eleventh International Symposium on Application of Laser Techniques to Fluid Mechanics, Lisbon, Portugal, 2002.

> L. Casara and T. Arts. Experimental Investigation of the Aerothermal Performance of a High Blockage Rib-Roughened Cooling Channel. Journal of Turbomachinery, 127:580–588, 2005.

The papers are not in the FDS validation test reports folder on Google Drive.

The experiments are particle image velocimetry (PIV) measurements of air flow in a square duct of height D = 0.1 m with square ribs of height h = 0.03 m at a pitch of 10 h, bulk velocity 6.2 m/s (Re ≈ 40,000), as described in the FDS Verification Guide (section "Ribbed Square Duct Flow"). `ribbed_channel_data.csv` holds four curves of mean and rms stream-wise velocity. It is not documented which figures of which paper the curves were taken from; the irregular, three-digit abscissas indicate that they were digitized from figures.

## ribbed_channel_data.csv

Four curves, each with its own abscissa; shorter columns are padded with empty cells. Lengths are normalized by the rib height h and velocities by the bulk velocity U_b (inferred from the plotting script, which plots the columns directly against FDS results divided by h and by U_b = 6.2 m/s).

- `x/h U strm`, `U strm`: mean stream-wise velocity, U/U_b, along a line near the floor of the duct between two ribs, x/h from 0.49 to 9.53 (135 points).
- `x/h urms strm`, `urms strm`: rms of the stream-wise velocity fluctuations, u_rms/U_b, along the same line, x/h from 0.49 to 9.53 (148 points).
- `y/h U prof`, `U prof`: profile of U/U_b above the center of the rib, from the rib top (y/h = 1) to y/h = 2.78 (52 points).
- `y/h urms prof`, `urms prof`: profile of u_rms/U_b above the center of the rib, y/h from 1 to 2.78 (90 points).

The location, x/h = 0 ("center of rib"), is from a comment in the plotting script `ribbed_channel.py`; the height of the near-floor line in the experiment is not recorded in the repository.

## Notes

- The file was added to the fds repository as `Verification/Turbulence/ribbed_channel_data.csv` by R. McDermott on Sep 27, 2012 ("experimental data"), and moved to this folder on Jan 13, 2022, when the case was moved from the verification to the validation suite. The content is unchanged by the move.
- The FDS Verification Guide notes that the mean profile above the rib disagrees with FDS partly because of an asymmetry in the PIV data (Figures 11 and 12 of the 2005 paper), and that the data are from the centerline plane, not spanwise means.
- The plotting script `fds/Utilities/Python/scripts/ribbed_channel.py` plots the columns as stored; its only experimental constant is U_b = 6.2 m/s, drawn as the target bulk velocity.
