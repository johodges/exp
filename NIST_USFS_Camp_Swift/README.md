# NIST/USFS Camp Swift Fire Experiment

These data are taken from the following data set:

> B.W. Butler, D.M. Jimenez and C.C. Teske. Camp Swift Fire Experiment 2014: Fire behavior packages and videos. Forest Service Research Data Archive, Fort Collins, Colorado, 2018. https://doi.org/10.2737/RDS-2018-0042

The fires were ignited on January 15, 2014, at Camp Swift, Bastrop County, Texas (archive landing page). The five files are the records of the Fire Behavior Packages (FBPs) in burn block 1 (BB1). They were reduced from the archive's geodatabase by `data_processing/parse_FBP_data.py`, which selects columns, rounds the values and adds a time column. No values are filtered or corrected. The experiment is not described in the FDS Validation Guide, and no plot or script in the fds repository reads these files. The fds repository has FDS inputs for BB1 in `Validation/NIST_USFS_Camp_Swift`.

Data from the Camp Swift Fire Experiments can be found via [this storymap](https://usfs.maps.arcgis.com/apps/MapJournal/index.html?appid=aa3726577d9549a2a26b7d000fb98512) or from the [USFS Research Data Archive](https://www.fs.usda.gov/rds/archive).

## Fire Behavior Packages

Fire Behavior Packages (FBPs) provided in-situ measurement of heat flux and temperature. The full data are available [here](https://www.fs.usda.gov/rds/archive/catalog/RDS-2018-0042), while a simplified version with variables used for comparison to FDS has been created with the `./data_processing/parse_FBP_data.py` script. The 'time' column for each file is adjusted to match the experimental ignition time with the activation of the ignition `VENT` in FDS.

The following table provides a reference for the location of each sensor using the EPSG 26914 coordinate reference system:
| FBP ID   | Burn block   |     x (m) |      y (m) |
|:---------|:-------------|----------:|-----------:|
| 6C       | BB1          | 666328.35 | 3347260.83 |
| 13E      | BB1          | 666361.57 | 3347265.74 |
| 15W      | BB1          | 666299.91 | 3347252.81 |
| 17S      | BB1          | 666345.56 | 3347237.52 |
| 9N       | BB1          | 666318.67 | 3347290.30 |

### Columns

Each file `<ID>FBP.csv` has the following columns. The definitions and instruments are from the archive's metadata.

- `time` (s): time added by the script (see below).
- `UTCTime`: time of the measurement in UTC, hh:mm:ss.s, as in the archive.
- `Temperature_C` (°C): air temperature from a type K fine-wire thermocouple (about 0.05 mm wire).
- `MT_rad_kW_m_2` (kW/m²): peak instantaneous radiant heat flux from a Medtherm dual sensor heat flux gauge (Model 64-20T). All values in the files are whole numbers.
- `NAR_kW_m_2` (kW/m²): heat flux from a narrow-angle radiometer with a 7° field of view.

The data were logged at 10 Hz. Each file covers 360 s (3599 rows) or 420 s (4199 rows).

### What `parse_FBP_data.py` does

The script is a record of the processing. It needs the archive's `FireBehaviorPackage.gdb` geodatabase and `geopandas`, and it was not run as part of this documentation. It does the following:

1. Reads the geodatabase and loops over the FBP IDs.
2. Assigns each FBP to a burn block by its *y* coordinate: BB1 for *y* < 3347330 m, BB2 for *y* < 3347450 m, BB3 otherwise.
3. Keeps the columns `UTCTime`, `Temperature_C`, `MT_rad_kW_m_2` and `NAR_kW_m_2`, and rounds the last three to 0.01.
4. Processes only the BB1 packages. The ignition times for BB2 (19:43:21.0 UTC) and BB3 (21:01:35.0 UTC) are in the script but are not used.
5. Computes `time` from the UTC time of the first row plus 0.1 s per row. The zero is 9 s before the BB1 ignition time of 18:32:05.0 UTC, so t = 0 s is 18:31:56.0 UTC. According to the script's comments, 9 s is when the ignition line is activated in the FDS input. Every row of every file agrees with `UTCTime` − 18:31:56.0 (checked), so the records have no gaps.
6. Writes `<ID>FBP.csv` and prints the location table above. The coordinates are the FBP locations in the geodatabase.

## Notes

- The thermocouples of FBPs 6C and 13E were damaged, and the archive metadata says their readings appear incorrect. In `6CFBP.csv`, every `Temperature_C` value is between −5.0×10⁷ and −5.1×10⁴. In `13EFBP.csv`, `Temperature_C` is empty (null in the archive) until t = 129.7 s, and after that most values are below −50 °C or above 1500 °C, as low as −4.9×10⁶. These values are passed through unchanged.
