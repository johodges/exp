# Monin–Obukhov

This folder contains no data. It has never held a data file: its only content has been an empty `.gitignore`, added on June 13, 2015, to keep the empty directory in the repository (`194e16645`, "git: add the file .gitignore to empty directories"). The folder was at `Validation/Monin_Obukhov/Experimental_Data` until it was moved in August 2016.

The matching FDS cases were simulations of stable, neutral and convective atmospheric boundary layers (`stable_bl.fds`, `neutral_bl.fds`, `conv_bl.fds`) in `fds/Validation/Monin_Obukhov`. They were added on November 3, 2014 (fds `931528d8dc`) and removed on September 11, 2017 (fds `0700002f31`). No row of the FDS dataplot input files refers to this folder.

The Monin–Obukhov profiles that appear in the FDS manuals are calculated, not measured, and they are not read from this folder. Both `fds/Manuals/FDS_User_Guide/FIGURES/Monin_Obukhov_Profiles.py` and `fds/Utilities/Python/scripts/atmospheric_boundary_layer.py` (verification case `Atmospheric_Effects/atmospheric_boundary_layer`) state that they follow Monin–Obukhov theory as described in the *Falcon Series Data Report*, GRI-89/0138, June 1990.
