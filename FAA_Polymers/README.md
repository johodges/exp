# FAA Polymers

These data are taken from the following papers:

> S.I. Stoliarov, S. Crowley, R.E. Lyon, and G.T. Linteris. Prediction of the burning rates of non-charring polymers. Combustion and Flame, 156:1068–1083, 2009. doi:10.1016/j.combustflame.2008.11.010

> S.I. Stoliarov, S. Crowley, R.N. Walters, and R.E. Lyon. Prediction of the burning rates of charring polymers. Combustion and Flame, 157:2024–2034, 2010. doi:10.1016/j.combustflame.2010.03.011

Some groups come from other papers, which are cited in their sections. The Validation Guide's property tables credit S. Stoliarov (University of Maryland) and colleagues at the U.S. FAA, and the data came from the same group. The repository does not record how they were transferred.

The data are mass loss rates measured in the NIST Gasification Apparatus, where samples are heated in nitrogen and do not burn, and heat release or mass loss rates measured in the cone calorimeter. Most files appear to be reduced, either resampled or averaged, rather than raw instrument records. Apart from one deleted raw record (see Notes), the original records are not in this repository.

Each section below lists the dataplot entry for the files (`fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`), which gives the material, thickness, apparatus, and heat flux.

## Non-charring polymers, gasification (`HDPE.csv`, `HIPS.csv`, `PMMA.csv`)

- Columns: `Time` (s) and `MLR` (kg/(m²·s)), in scientific notation, at a 5 s step.
- Dataplot: HDPE 9 mm, HIPS 9 mm, and PMMA 8.5 mm, "Gas. App. at 50 kW/m²".
- Source: Stoliarov et al. (2009).
- The Validation Guide (Burning Rate chapter, non-charring polymers) says the heat flux was 52 kW/m², with a 1 cm layer of insulation under the sample.
- Added in `3694e6ac5` (April 25, 2011, "Add FAA_Polymers results.").

The same commit deleted `TKG497.csv`, which had been added two weeks earlier in `01fdb520e`. That file was a 0.5 s gasification record with the columns time, mass (g), d*M*/d*t* (g/s), normalized mass, and MLR (kg/(m²·s)). The initial mass was 65.9 g and the MLR column implies an area of 0.0064 m². Each value in `PMMA.csv` is the mean of the ten `TKG497` MLR samples in the preceding 5 s. The agreement is exact up to 100 s and within 2 % afterward. So `PMMA.csv` appears to be a 5 s average of test TKG497. No raw records for HDPE or HIPS are in the repository.

## Complex non-charring polymers, gasification (`PP.csv`, `PA66.csv`, `POM.csv`, `PET.csv`)

- Columns: `Time` (s) and `MLR` (kg/(m²·s)). Time steps are close to 10 s but irregular (for example 9.999, 20, 29.999, 40.499 s).
- Dataplot: 6.1 mm, "Gas. App. at 50 kW/m²".
- Source:

  > S.I. Stoliarov, R.E. Lyon, and G.T. Linteris. Prediction of the Gasification Rate of POM, PP, PA66 and PET in Fire-Like Environments. Fire and Materials, 2012.

- The Validation Guide says the heat flux was 50 kW/m², with aluminum foil and a 2.5 cm layer of Foamglas under the sample.
- Added by T. Myers in `6f6466646` (October 17, 2012). PET was removed the same day (`81fca2c97`) and re-added in `ba93d5fe9` (November 11, 2012).
- How the time series were reduced is not documented.

## PBT and glass-filled PBT (`PBT.csv`, `PBTGF.csv`, `PBT_<HF>.csv`, `PBTGF_<HF>.csv`)

- Columns: `Time` (s) and `MLR` (kg/(m²·s), four decimals).
  - `PBT.csv` and `PBTGF.csv`: gasification apparatus at 50 kW/m². Added in `9c8f7fa7f` (October 17, 2011).
  - `PBT_35/50/70.csv` and `PBTGF_35/50/70.csv`: cone calorimeter at 35, 50, and 70 kW/m². Added in `220cd8169` (December 12, 2011, "New data for FAA Polymers").
- Dataplot: 4 mm.
- Source:

  > F. Kempel, B. Schartel, G.T. Linteris, S.I. Stoliarov, R.E. Lyon, R.N. Walters, and A. Hofmann. Prediction of the Mass Loss Rate of Polymer Materials: Impact of Residue Formation. Combustion and Flame, 159:2974–2984, 2012. doi:10.1016/j.combustflame.2012.03.012

- Each of the eight files has exactly 101 rows on a uniform time grid. The step differs between files, from 2.4 s to 4.4 s, and times are rounded to 0.1 s. So they were resampled to 100 intervals. Who did this, and how, is not documented.
- The original column headers, `Time (s)` and `MLR (kg/s/m²)`, were shortened in `6594fefca`. `PBT_70.csv` was committed once with version-control conflict markers in it (`20ed4610e`), and that was corrected in `2705b1095`.

## Polycarbonate and PVC, cone calorimeter (`PC.csv`, `PVC.csv`)

- Column pairs: `Time_<t>_<HF>` (s) and `HRR_<t>_<HF>` (kW/m²), where `<t>` is the nominal thickness (mm) and `<HF>` is the heat flux (kW/m²). The pairs are `3_75`, `6_50`, `6_75`, `6_92`, and `9_75`.
- The step is 1 s, and the values include small negative numbers. These look like single instrument records, but that is not documented.
- Dataplot thicknesses: PC 3, 5.5, 5.5, 5.5, and 9 mm. PVC 3, 6, 6, 6, and 9 mm.
- Source: Stoliarov et al. (2010).
- The Validation Guide says a 1 cm layer of Kaowool was under the sample.
- PC was added in `ad7559a73` (June 7, 2011). PVC was added in `c8934b15f` (August 1, 2011).

## PEEK, cone calorimeter (`PEEK_50.csv`, `PEEK_70.csv`, `PEEK_90.csv`)

- Columns: `Time` (s) and `HRR` (kW/m²), at a 1 s step.
- 3.9 mm samples of VICTREX PEEK 450G (dried) at 50, 70, and 90 kW/m², with 1 cm of Kaowool underneath.
- Source:

  > E.S. Oztekin, S.B. Crowley, R.E. Lyon, S.I. Stoliarov, P. Patel, and T.R. Hull. Sources of Variability in Fire Test Data: A Case Study on Poly(aryl ether ether ketone) (PEEK). Combustion and Flame, 159(4):1720–1731, 2012. doi:10.1016/j.combustflame.2011.11.009

- The Validation Guide credits E. Oztekin (FAA) and S. Stoliarov.
- Added in `cdc8bbce7` (January 3, 2012).

## Corrugated cardboard, CAPA (`Cardboard_DW_20.csv`, `Cardboard_DW_40.csv`, `Cardboard_DW_60.csv`)

- Columns: `time` (s) and `MLR` (g/(m²·s)). The second row holds the units (`s,g/m2/s`).
- The time steps are irregular: 15 s to 17 s at 20 kW/m², 3 s to 7 s at 40 kW/m², and 2 s to 3 s at 60 kW/m².
- These are double-wall corrugated cardboard (69-23B-69-23C-69) tests at 20, 40, and 60 kW/m² in the controlled atmosphere pyrolysis apparatus (CAPA), a modified cone calorimeter in nitrogen. The sample was backed with 28 mm of Kaowool PM board.
- Source:

  > M.R. Semmes, X. Liu, M.B. McKinnon, S.I. Stoliarov, and A. Witkowski. A Model for Oxidative Pyrolysis of Corrugated Cardboard. Fire Safety Science – Proceedings of the 11th International Symposium, pp. 111–123, 2014. doi:10.3801/IAFSS.FSS.11-111

- The Validation Guide (section "Corrugated Cardboard") credits M. McKinnon (University of Maryland).
- Added in `22a23d892` (October 25, 2013). Trailing commas were removed from `Cardboard_DW_20.csv` and `Cardboard_DW_40.csv` in `b2ae3fcb3` (October 2, 2025).

## Notes

- **52 or 50 kW/m²?** The Validation Guide gives 52 kW/m² for the HDPE, HIPS, and PMMA gasification tests, but the dataplot titles say 50 kW/m². This was not checked against Stoliarov et al. (2009).
- **PC thickness.** The `PC.csv` column names say 6 mm, but the dataplot and the Validation Guide's SPyro table give 5.5 mm. For PVC, both say 6 mm.
- **Other copies.** `../Scaling_Pyrolysis` has copies of some of these data:
  - `FAA_pc.csv` and `FAA_pvc.csv` are identical to `PC.csv` and `PVC.csv`.
  - `FAA_peek.csv` combines the three PEEK files.
  - `FAA_pbt.csv` and `FAA_pbtgf.csv` are the cone MLR files multiplied by 19.5 MJ/kg to give HRRPUA.
  - Its `FAA_hdpe.csv`, `FAA_hips.csv`, and `FAA_pmma.csv` are cone data at three thicknesses that are not in this folder.
- Files from the CHRISTIFIRE series were once committed to this folder and were deleted in 2013. The folder was moved here from `Validation/FAA_Polymers/Experimental_Data` in August 2016 (`7257e993f`).
- `.gitignore` is empty.
