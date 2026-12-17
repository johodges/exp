# LEMTA Spray Experiments

This folder holds two unrelated sets of data from the Laboratoire d'Énergétique et de Mécanique Théorique et Appliquée (LEMTA), Nancy.

The radiation attenuation data are taken from the following thesis:

> S. Lechêne. Étude expérimentale et numérique des rideaux d'eau pour la protection contre le rayonnement thermique. PhD thesis, Université Henri Poincaré, Nancy, France, 2010.

The spray cooling data are associated with the following paper:

> Z. Acem, R. Mehaddi, V. Drean, J. Laumesfeld, G. Parent, A. Collin, N. Proal and A. Wilhelm. Water Sprays Cooling of a Hot Metallic Plate. In *Proceedings of the Tenth International Seminar on Fire and Explosion Hazards*, pp. 576–584, University of South-Eastern Norway, Oslo, Norway, May 2022.

Neither publication is in the Google Drive folder, and neither was checked against the files.

`LEMTA_Spray_Test.csv` holds five attenuation values from the thesis. The six files `<Nozzle>_<Orientation>.csv` are time records of steel plate temperature from the spray cooling experiments.

## Radiation attenuation: `LEMTA_Spray_Test.csv`

According to the Validation Guide, a 30 cm by 35 cm radiant panel (close to a black body at 500 °C) was viewed by a heat flux gauge 3 m away, through a curtain of seven nozzles 1.5 m from the panel. The nozzles were 10 cm apart, 1.5 m high, and operated at 4 bar. The panel was moved vertically.

The first row holds units and the second holds column names.

- `case`: 1 to 5.
- `Nozzle`: 4 in every row. This is not a nozzle designation from the thesis. The `Nozzle` and `Pressure` columns were added on November 15, 2012 (commit `9c41d539e`, "combine the scatterplots for BRE_Spray and LEMTA_Spray cases"), giving the file the same layout as `../BRE_Spray/BRE_Spray_Test.csv`, where nozzles are numbered 1 to 3.
- `Pressure` (bar): 4 in every row, the operating pressure stated in the Validation Guide.
- `Attenuation` (%): (q₀ − q_s)/q₀, the reduction of the radiative heat flux at the gauge caused by the spray.
- `Distance` (cm): 20, 40, 60, 80 and 100. The Validation Guide describes this as the distance between the upper edge of the panel and the row of nozzles.

The attenuation values are given to 0.01 %. Where in the thesis they come from (a table or a figure) is not documented.

The values were added on May 13, 2011 (commit `47e52cc1c`, E. Blanchard). On May 24, 2011, the file was briefly replaced by a two-row table of heat fluxes, `Flux1` to `Flux5` (commit `fffc5ef07`). The attenuation values were restored unchanged on May 27, 2011 (commit `12dd2cea4`).

At plot time, `Utilities/Python/scripts/BRE_LEMTA_Sprays.py` in the fds repository reads the first four columns and adds `Attenuation` to the BRE attenuation scatter plot. `Distance` is not read by the script.

## Spray cooling: `PSD3_*.csv`, `SU42_*.csv`, `TPU_*.csv`

A 1 m by 1 m by 2 mm steel plate was heated by a radiant panel to a steady temperature. The panel was then switched off and a water spray was started (Validation Guide). The file name gives the nozzle and the plate orientation:

- `PSD3`: one Tyco Protectospray D3 conical nozzle, 34.5 L/min.
- `SU42`: one Spraying Systems SU42 conical jet nozzle, 4.6 L/min.
- `TPU`: four Spraying Systems TPU400067 flat-jet nozzles, 1.6 L/min in total.
- `Horizontal`: panel 20 cm below the plate, spray 50 cm above it.
- `Vertical`: panel and spray to the sides of the plate.

Each file has columns `Time` (s), `T_top` (°C) and `T_bottom` (°C), with a second row of units. `T_top` and `T_bottom` are the plate temperatures at the center of its two faces. The Validation Guide says the temperature was measured "at the center on top and bottom".

- **Time base.** t = 0 is the start of the record. The records include the heating phase and the cooling phase. The files do not mark when the panel was switched off or when the spray started. The spray start shows as a sudden fall in temperature, for example at 384.8 s in `SU42_Horizontal.csv`. In `PSD3_Vertical.csv` the plate cools slowly from about 700 s, and the sudden fall begins near 815 s.
- **Sampling.** The interval is a uniform 0.4 s for `PSD3_Horizontal`, `PSD3_Vertical`, `SU42_Horizontal` and `TPU_Horizontal`. For `SU42_Vertical` and `TPU_Vertical` it is about 1.15 s, with times rounded to 0.1 s. Temperatures are given to 0.1 °C. The records run 495 s to 1008 s.
- **Start of record.** `PSD3_Horizontal.csv` starts at 188.6 °C (top) and 194.8 °C (bottom), part way through the heating. The other five records start near ambient temperature, 10 °C to 19 °C.

The uniform sampling and the sharp transients suggest that these are the instrument records rather than digitized curves. Whether any filtering, time shift or channel correction was applied is not documented, and the commit messages do not say who supplied the files.

The six files were added on February 17, 2024 (commit `1c9115bee`, message "LEMTA_Spray"). They replaced `LEMTA_Spray_Cooling.csv`, which was added on February 14, 2024 (commit `3d59bdbe4`) and held one column labeled `T_bottom`. That column is identical, value for value, to the `T_top` column of the current `SU42_Horizontal.csv`. In the current `SU42_Horizontal.csv` and `TPU_Horizontal.csv`, `T_bottom` is 16 °C to 107 °C higher than `T_top` from 60 s until the spray starts. That is consistent with the panel being below the plate. In `PSD3_Horizontal.csv` the difference ranges from −14 °C to +58 °C over the same period.

At plot time, the dataplot configuration (`FDS_validation_dataplot_inputs.csv`) plots both columns of each file against time.
