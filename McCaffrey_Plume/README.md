# McCaffrey Plume Experiments

These data are based on the following report:

> B.J. McCaffrey. Purely Buoyant Diffusion Flames: Some Experimental Results. NBSIR 79-1910, National Bureau of Standards, Gaithersburg, Maryland, October 1979.

The report is in the FDS validation test reports folder on Google Drive as `McCaffrey_Plume_Test_Report.pdf` (a scan with no text layer).

McCaffrey measured centerline temperature and velocity above a 0.3 m square porous burner burning natural gas at heat release rates of 14.4, 21.7, 33.0, 44.9, and 57.5 kW (the values listed in the FDS Validation Guide). None of the files in this folder is an original measurement record. `McCaffrey_Plume.csv` is calculated from McCaffrey's power-law correlations. The other two files are digitized from figures in the report.

## Centerline profiles

`McCaffrey_Plume.csv` holds centerline temperature and velocity profiles for each of the five fires. `Height` (m) runs from 0 to 9.9 m in steps of 0.1 m. `Temp xx kW` is the temperature (°C) and `Vel xx kW` is the velocity (m/s). The column labels use the rounded heat release rates 14, 22, 33, 45, and 57 kW.

How the file was made is not documented. The commit that added it in 2008 says only "Add McCaffrey data". The values come from the correlations and not from the measured points. This is inferred from the data:

- Above 3 m, every column fits T = 19.85 °C + A z^(−5/3) and V = k z^(−1/3) to within 0.005, which is the rounding of the file. 19.85 °C is 293 K.
- The fitted k equals 1.1 Q^(1/5), McCaffrey's plume-region velocity constant, when Q is 14.4, 21.7, 33.0, 44.9, and 57.5 kW.
- Near the burner the temperature is 872.48 °C for every fire. This is the flame-region temperature rise of McCaffrey's correlation, with constants κ = 6.8 and C = 0.9 and T₀ = 293 K, added to 19.85 °C.
- Near the burner the velocity is 6.84 z^(1/2), for example 2.16 m/s at 0.1 m for every fire.

The FDS validation plots (`FDS_validation_dataplot_inputs.csv`) use every column of this file, with the legend "Exp", although the values are not measurements.

In 2017 the 57 kW velocity at 0.4 m was changed by hand from 4.32 m/s to 4.24 m/s. The commit message is "fix kink in McCaffrey 57 kW velocity plot". The quote marks around the column headers were removed in 2025.

The centerline data plotted as symbols with the correlations in the FDS Validation Guide are not in this folder. The script `McCaffrey_Plume.py` reads them from the MaCFP database submodule, as `McCaffrey_<Q>kW_T.csv` and `McCaffrey_<Q>kW_V.csv` in `Submodules/macfp-db/Gaseous_Pool_Fires/McCaffrey_Flames/Computational_Results/2017/Data/`. The burner surface temperatures in the Validation Guide are extrapolated from those data by the same script.

## Temperature contours

`McCaffrey_22kW.csv` and `McCaffrey_45kW.csv` were digitized from Figure 9 (Q = 22 kW) and Figure 10 (Q = 45 kW) of the report. These figures plot isotherms of the temperature rise in the vertical plane through the burner centerline.

- `X` (m) is the horizontal distance from the centerline, from 0 to 0.2 m.
- `Z` (m) is the height above the burner, from 0 to 1.5 m.
- `T` (°C) is the label of the isotherm on which the point lies. It is the temperature rise above ambient, not the temperature.

Each file is a list of points traced along the isotherms, with irregular spacing. In the 45 kW file the points of an isotherm are not in order along the curve. The 22 kW file has isotherms from 100 °C to 800 °C in steps of 100 °C. The 45 kW file also has the 750 °C isotherm drawn near the centerline in Figure 10. Its 100 °C isotherm is dashed in the figure.

The commit that added both files in 2025 says only "add impinging jet data and McCaffrey spatial". No dataplot row or script in the fds repository reads these two files.

## Notes

- The last two rows of `McCaffrey_45kW.csv`, (0.2, 0.08, 0) and (0.2, 1.5, 0), are not on any isotherm. They lie on the right edge of the figure (X = 0.2 m), and their purpose is not documented. They should not be read as a temperature rise of 0 °C.
- Spot check against Figure 9: on the centerline, the 100, 200, 300, and 400 °C isotherms in `McCaffrey_22kW.csv` are at 1.36, 0.89, 0.70, and 0.55 m. These match the figure.
- In 2016 a spreadsheet and several CSV files of data digitized from Figures 1, 2, 6, 7, and 8 of the report were committed and then reverted on the same day (commits `32164a50a` and `464442e8e`). The spreadsheet is `Validation/McCaffrey_Plume/Experimental_Data/mccafrey velocity figures 1-2 & 6-8 NBSIR-2.xlsx`. These files are not used. They can be recovered from the history.
