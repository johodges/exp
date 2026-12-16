# Waterloo Methanol Pool Fire Experiment

The experimental data for Waterloo Methanol is stored in the macfp-db submodule.  It can be found here:

`../../Submodules/macfp-db/Liquid_Pool_Fires/Waterloo_Methanol`

Relative to the root of the exp repository, the folder is `Submodules/macfp-db/Liquid_Pool_Fires/Waterloo_Methanol`, and the measurements are in its `Experimental_Data` subfolder. This folder in the exp repository has never held any data files, only this README. The FDS Validation Guide cites the experiments as:

> E.J. Weckman and A.B. Strong. Experimental Investigation of the Turbulence Structure of Medium-Scale Methanol Pool Fires. Combustion and Flame, 105:245–266, 1996.

The FDS validation plots read the following files from the MaCFP `Experimental_Data` folder:

- `Mean_and_rms_values*.csv`: mean and rms axial and radial velocity and thermocouple temperature
- `Estimated_correlations*.csv`
- `Estimated_HRR.csv`
- `Methanol_Surface_Temperature.csv`

The `*` stands for a suffix such as `_r0cm` or `_z2cm`. The folder also holds `Estimated_length_scales*.csv` and `Estimated_Turbulence_Intensity*.csv`, which the plots do not use. The files are described by the README in that folder, not here. The MaCFP README does not say who reduced the data or how. As of the version fetched in December 2026, it also does not cite a publication.

## Notes

- T. Sikanen added this README in August 2016 (commit `b939fe542`, "Add Experimental_Data directory to Waterloo_Methanol").
- The relative path in the first paragraph does not resolve from this folder: it has one `..` too many. Use the path from the root of the exp repository given above.
- The Validation Guide also mentions measurements on a 30.5 cm methanol pool fire by Hamins et al.: surface heat flux, centerline temperature and species, and a radial temperature profile 60 cm above the pool. The validation plots of this series also read temperature files from the MaCFP `Liquid_Pool_Fires/NIST_Pool_Fires/Experimental_Data` folder: `Methanol_30_cm_TC_r=0_Hamins_2016.csv` and `Methanol_30_cm_TC_z=41_cm_Sung_2024.csv`, `..._z=51_cm_...`, and `..._z=61_cm_...`. None of these data are in this folder.
