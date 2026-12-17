# Askervein Hill Project, Run TU03-A

These data are taken from the following report:

> P.A. Taylor and H.W. Teunissen. The Askervein Hill Project: Report on the Sept./Oct. 1983, Main Field Experiment. Research Report MSRB-84-6, Meteorological Services Research Branch, Atmospheric Environment Service, Downsview, Ontario, Canada, December 1985.

The report is in the FDS validation test reports folder on Google Drive as `Askervein_1983.pdf`, a scan. The same folder holds the report on the 1982 experiment, `Askervein_1982.pdf`: P.A. Taylor and H.W. Teunissen, *ASKERVEIN '82: Report on the September/October 1982 Experiment to Study Boundary-Layer Flow over Askervein, South Uist*, Report MSRB-83-8, November 1983. These files do not use it.

Every file holds values averaged over turbulence run TU03-A (October 3, 1983, 1200–1300); none is a time series. Most values are transcribed from the tables in Appendix A1 of the 1983 report. The speeds along lines AA and B are digitized from a figure. `SIGM_SPEED`, and `UPWASH` in the `_TU` files, are calculated from the tabulated values. The experiment is not described in the FDS Validation Guide. The rows of `fds/Utilities/Python/FDS_validation_dataplot_inputs.csv` that would plot these data are switched off (`s`) and point to files named `*_16m.csv`, which do not exist in this folder.

This README documents the generation of EXP csv files for the Askervein Hill series.

The [Askervein 1983](https://drive.google.com/file/d/1gb21m8G6irryDDNEoKsXwXBETwlGnccK/view?usp=sharing) gives the relevant information.

All data is from run TU03-A

The page numbers below are pages of the PDF file. Pages 70, 74, 78, 82, 87 and 103 were checked.

## Column names

In general:
DZ= height off of ground
FSUP= Fractional speed up
uv, uw, vw = covariance

in the CSV data:
UPWASH = degrees upwash relative to the UV plane
AVGw = Mean vertical component
- in the report, UPWASH could mean either of these depending on the graph
DIRECTION = Wind direction in degrees, with North at 180 and East at 270

`DIST` (m) is the distance along the line from the hill top (HT), negative upwind. `SIGMu`, `SIGMv`, `SIGMw` (m/s) are rms velocities, and `INTu`, `INTv`, `INTw` are turbulence intensities. The units rows of `ASW60_TU03A_UK30m_tower.csv` and `RS-HT_TU03A_50m_tower.csv` give `m/s2` for some columns. The covariances are in m²/s² and the rms values in m/s.

## Line A: `ASW-ANE_TU03A_10m.csv` and the ASW60 tower

The data in the file ASW-ANE_TU03A_10m.csv is from Table A1.3 on page 70, and from DZ=10 on page78, and is plotted in Fig 4.3 on page 288(ledgend on page 278)
the Data is Described on page 66. (UPWASH = degrees upwash relative to the UV plane)
SIGM_SPEED was obtained, = (SIGMu.^2 +SIGMv.^2 +SIGMw.^2).^.5; for comparison with FDS 

The data in the file ASW60_TU03A_UK30m_tower.csv is from Table A1.4 on page 78, and described on page 74
SIGM_SPEED was obtained = (SIGMu.^2 +SIGMv.^2 +SIGMw.^2).^.5; for comparison with FDS 
"incd deg" in the data table is labeled UPWASH in the CSV file, as it refers to upwash angle relative to the u-v plane

Table A1.3 holds averaged data from the AES Gill UVW anemometers. Its rows R/S, ASW85, ASW50, ASW35, ASW20, ASW10, H/T, ANE10, ANE20 and ANE40 are at `DIST` = −100, −85, −50, −35, −20, −10, 0, 10, 20 and 40 m. The table gives no distance for the reference site, R/S. The files digitized from Fig. 4.3 in 2020 (see History) also have a point at −100 m with an amplification of 1.0, so the figure appears to plot the reference site there. The row at −60 m is the 10 m level of the ASW60 tower (Table A1.4). That table has no turbulence intensities.

## Lines AA and B: `AASW-AANE_TU03A_10m.csv`, `BNW-BSE_TU03A_10m.csv`

The data in the files AASW-AANE_TU03A_10m.csv and BNW-BSE_TU03A_10m.csv are from the plots in Fig 3.3 on page 213, Extracted with http://www.graphreader.com/ (in 2021) 
DIST was then modifided to the known tower locations, and NORM_SPEED was multiplied by 10.5m/s (from page 213)to obtain the Mean Speed (SPEED) for comparison with FDS

`SPEED` = 10.5 × `NORM_SPEED` holds in every row. Each file has two points at one distance: 0 m on line AA and 40 m on line B.

## Line AA and CP towers, FRG cup and Gill anemometers: `*_MF.csv`, `*_TU.csv`

The data in the files AASW-AANE_TU03A_10m_TU.csv, AASW-AANE_TU03A_10m_MF.csv, CP_TU03A_FRG17m_tower_MF.csv, and CP_TU03A_FRG17m_tower_TU.csv is
from Table A1.4 on page 87, and is plotted in Fig 4.4 on page 304(ledgend on page 298), and in Fig 4.2 on page 272(ledgend on page 266)
page 82 describes the data: DIF is 'hill wind directions minus refrence direction', FSUP is 'fractional speed up' and UPWSH is 'mean vertical component'(renamed to AVGw)
For AASW-AANE_TU03A_10m_TU.csv and CP_TU03A_FRG17m_tower_MF.csv SIGM_SPEED was obtained, SIGM_SPEEED = (SIGMu.^2 +SIGMv.^2 +SIGMw.^2).^.5; for comparison with FDS 
In the csv file UPWASH is in degrees relative to the UV plane, obtained UPWASH with UPWASH = atand(AVGw./(SPEED.^2 - AVGw.^2).^.5;);for comparison with FDS 
On page 87, the location AASW50 MF is mislabled as AASW40. The EXP File corrects this.

`MF` rows come from the FRG cup anemometers and `TU` rows from the Gill UVW anemometers. In `CP_TU03A_FRG17m_tower_MF.csv`, the 1.6, 3.0 and 7.4 m rows are the CP′ cups, which have no direction in the table. The 10 m row is the CP cup. `CP_TU03A_FRG17m_tower_TU.csv` holds the CP′ Gill anemometers at 5, 10 and 16 m. `AASW-AANE_TU03A_10m_TU.csv` has no point at 0 m. Until August 5, 2021, it had one, the CP′ 10 m Gill row, which was then removed (`c46b1318c`, "Fixed CP' tu mistaken for CP tu"). The report notes that the cup speeds at CP′ are about 9.8 % higher than the Gill speeds where the two overlap, and that no correction was made. None is made here.

## Reference site and hill top towers: `RS-HT_TU03A_50m_tower.csv`

The data in the file RS-HT_TU03A_50m_tower.csv is from Table A1.7 on page 103, described on page 102, and plotted in Fig 4.1 on page 256(ledgend on page 246)

`RS_SPEED` and `HT_SPEED` are the mean speeds *U* (m/s) at the reference site and hill top. `RS_SIGM_SPEED` and `HT_SIGM_SPEED` are the table's σ<sub>u</sub> (m/s), not the combined `SIGM_SPEED` of the other files. The table has no value for RS at 1 m or for HT at 49 m, and these are left empty. All values agree with the table.

## History

- 2009: `Validation/Askervein_Hill` held `Table1.3_A_data.xls`, a transcription of Table A1.3 for runs TU03-A and TU03-B, and `plot_wind_data.m`, which compared the 10 m speeds on line A with FDS. Both were deleted in 2014 (`22c9c1b7c`, "Remove cases that have not been fully developed. Save back-up."). They can be read with `git show b92031803:Validation/Askervein_Hill/Experimental_Data/Table1.3_A_data.xls`. The spreadsheet agrees with page 70 of the report.
- October 27, 2020: `Ask83_Fig4.3_TU03A_*.csv` (direction, speed amplification, rms velocities, *uw* along line A) were added (`e59936e7a`). Their irregular distances suggest they were digitized from Fig. 4.3. They were deleted on June 3, 2021 (`7eb479343`), when the current files replaced them.
- June to August 2021: the current files and this README were added by noellecrump2023.

## Notes

These values in `ASW-ANE_TU03A_10m.csv` differ from Table A1.3 (page 70) and Table A1.4 (page 78) of the report:

- `uw` at ASW85 (−85 m) is +0.263; the table gives −0.263.
- `uw` at ASW10 (−10 m) is +0.296; the table gives −0.296.
- `UPWASH` at H/T (0 m) is 2.09; the table gives 2.9.
- In the ASW60 row (−60 m), `INTv` = 0.118 and `INTw` = 0.516 do not equal `SIGMv`/`SPEED` = 0.113 and `SIGMw`/`SPEED` = 0.054. `uv` = −0.118, while Table A1.4 and `ASW60_TU03A_UK30m_tower.csv` give +0.118.

The other values of the TU03-A rows agree with the tables.
