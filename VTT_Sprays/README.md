# VTT Water Spray Experiments (LN-2 Nozzle)

These data are taken from the following report:

> J. Vaari, S. Hostikka, T. Sikanen and A. Paajanen. Numerical simulations on the performance of water-based fire suppression systems. VTT Technology 54, VTT Technical Research Centre of Finland, Espoo, Finland, 2012.

The report is not in the Google Drive folder. VTT publishes it at <https://publications.vtt.fi/pdf/technology/2012/T54.pdf>.

The report takes the 62 cm profiles from the following paper:

> B. Ditch and H.-Z. Yu. Water mist spray characterization and its proper application for numerical simulations. *Fire Safety Science* 9, pp. 541–552, 2008.

`LN02.csv` holds radial profiles of drop size, mist flux and drop velocity below a single Spraying Systems LN-2 nozzle. Table 1 of the report gives the nozzle as hollow-cone, 74°, with a flow constant of 0.077 L/min/bar^½, operated at 2.0 MPa. The profile 40 cm below the nozzle is the direct-imaging (DI) measurement made in the VTT and Tampere University of Technology project that the report describes. The Validation Guide and the original header line of the file attribute it to Tampere University of Technology (TUT). The profile 62 cm below the nozzle is the Phase Doppler Analyser (PDA) measurement of Ditch and Yu. Both profiles are plotted in Fig. 7 of the report (p. 25), and the points in the file match the points in that figure by visual comparison.

## `LN02.csv`

The file has columns `Position40`, `Diam40`, `Flux40` and `Velo40` for the plane 40 cm below the nozzle, and `Position62`, `Diam62`, `Flux62` and `Velo62` for the plane 62 cm below it.

- `Position` (m): the radial position. The 40 cm profile has 11 points from −0.193 m to 0.193 m. The 62 cm profile has 17 points from −0.26 m to 0.26 m. The 40 cm columns are padded with `NaN` in the last six rows.
- `Diam` (m): the drop diameter. Figure 7 of the report labels it the volume median diameter D₅₀ (see Notes).
- `Flux` (kg/(m²·s)): the mist flux, negative (downward).
- `Velo` (m/s): the drop velocity, negative (downward).

How the 40 cm profile was processed:

- The report says the values at each radial distance are averages over the four measuring points at that distance, except at the spray axis.
- The report says data were analyzed only out to a radius of 19.3 cm, because the images from the outer points contained very few drops.
- The file lists each averaged value at both −r and +r, so the profile is symmetric. The one exception is the velocity at r = ±0.193 m, which is −0.386 m/s on one side and −0.48 m/s on the other.

The 62 cm profile is not symmetric.

History of the file:

- April 23, 2013 (commit `7da29ee26`, T. Sikanen): added. The first line read `% TUT transition region (40 cm) %FM gravitational region (62 cm)`, and diameters were in µm with positive fluxes.
- October 25, 2013 (commit `ef6ba4235`): diameters converted from µm to m.
- September 28, 2025 (commit `11f57b49a`): the comment line removed and the flux sign changed to negative.
- October 2, 2025 (commit `4314d23a2`): blank cells replaced by `NaN`.

No other values have changed.

At plot time, the dataplot configuration (`FDS_validation_dataplot_inputs.csv`) divides `Velo` and `Flux` by −1, so they plot as positive, and divides `Diam` by 10⁻⁶, so it plots in µm.

## Notes

- The diameter type is described three ways. Figure 7 of the report labels the measured diameter as the volume median D₅₀. Section 2.4.2 of the report and the Suppression chapter of the Validation Guide (plot label "Diameter d₃₂") call the compared quantity d₃₂. The Experiment chapter of the Validation Guide says "median diameter". The values in the file are those plotted as D₅₀ in Fig. 7.
- The Experiment chapter of the Validation Guide says the spray was measured at Tampere University of Technology using direct imaging. That is true only of the 40 cm profile. According to the report, the 62 cm profile is PDA data from Ditch and Yu. The original comment line in the file labels the 62 cm data `FM`.
- Whether the values were copied as numbers from the DI analysis and from Ditch and Yu, or digitized from a figure, is not documented. The 40 cm values are given to four or five significant figures (for example −5.9112 m/s), which suggests computed averages rather than digitized points.
