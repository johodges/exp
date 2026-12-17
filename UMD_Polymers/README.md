# UMD Polymers: CAPA Gasification Experiments

These data are taken from the following thesis:

> J. Li. A Multi-Scale Approach to Parameterization of Burning Models for Polymeric Materials. PhD thesis, University of Maryland, College Park, Maryland, 2014.

The FDS Validation Guide (section "UMD Polymers") points to these papers for details of the methods:

> J. Li, J. Gong, and S.I. Stoliarov. Gasification Experiments for Pyrolysis Model Parameterization and Validation. International Journal of Heat and Mass Transfer, 77:738–744, 2014. doi:10.1016/j.ijheatmasstransfer.2014.06.003

> J. Li and S.I. Stoliarov. Measurement of kinetics and thermodynamics of the thermal degradation for non-charring polymers. Combustion and Flame, 160:1287–1297, 2013.

> J. Li and S.I. Stoliarov. Measurement of kinetics and thermodynamics of the thermal degradation for charring polymers. Polymer Degradation and Stability, 106:2–15, 2014.

> J. Li, J. Gong, and S.I. Stoliarov. Development of pyrolysis models for charring polymers. Polymer Degradation and Stability, 115:138–152, 2015.

Seven polymers were exposed to several heat fluxes in the controlled atmosphere pyrolysis apparatus (CAPA) at the University of Maryland. The CAPA is a cone calorimeter with a nitrogen atmosphere, so the samples pyrolyze without burning. According to the Validation Guide, each sample was about 6 mm thick and sat on a wire mesh with no insulated backing, so its underside was open to ambient conditions.

The files hold measured mass loss rates on a 10 s time base, rounded to four decimals. Whether each file is a single test or an average of replicates, and how the rates were derived from the mass record, is not documented. The thesis was not available for checking.

## Mass loss rate (`<Polymer>_<HF>_exp.csv`)

- 20 files. `<HF>` is the nominal heat flux (kW/m²). The polymers and heat fluxes are:

  | Polymer | Heat fluxes (kW/m²) | Thickness (mm) |
  |---|---|---|
  | ABS | 30, 50, 70 | 6.4 |
  | HIPS | 30, 50, 70 | 6.0 |
  | Kydex | 30, 50, 70 | 6.1 |
  | PEI | 50, 70, 90 | 6.6 |
  | PET | 50, 70 | 6.7 |
  | PMMA | 20, 40, 60 | 6.0 |
  | POM | 30, 50, 70 | 6.6 |

  The thicknesses are from the dataplot titles in `fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`. Those titles call the apparatus "Gas. App.", but these are the CAPA tests.
- Columns: `Time` (s) and `MLR` (kg/(m²·s)). The second row holds the units (`s,kg/m2/s`). *t* = 0 is the start of exposure.
- Time step: 10 s. The exception is `POM_70_exp.csv`, which uses 0, 10, 21, 30, 41, 50, 60, 71, ... s. That is, every first and third interval in each 50 s is shifted by 1 s. This was not explained.
- A few values are slightly negative: seven in `HIPS_30`, two in `PET_70`, and one in `Kydex_30`.

## Notes

- All 20 files were added in one commit, `7e4061c77` (April 3, 2015, "FDS Validation: Add UMD_Polymer cases and write-up."). They were moved here from `Validation/UMD_Polymers/Experimental_Data` in August 2016 (`7257e993f`). Their content has not been changed since.
- The Validation Guide notes a change made for Kydex, which intumesces. Its surface moved closer to the heater during the tests, so the heat fluxes used in the simulations were changed slightly from the nominal 30, 50, and 70 kW/m². The data files still carry the nominal values.
