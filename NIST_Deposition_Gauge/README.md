# NIST Soot Deposition Gauge Experiments

The Validation Guide cites the following report for this series:

> A. Mensch and T. Cleary. A Soot Deposition Gauge for Fire Measurements. NIST Technical Note 1985, National Institute of Standards and Technology, Gaithersburg, Maryland, March 2018.

The report is in the FDS validation test reports folder on Google Drive as `Soot_Deposition_Gauge_for_Fire_Meas3-9.pdf`.

The files hold gravimetric measurements of soot deposited by thermophoresis on aluminum foil at four locations on the cold wall of a heated channel. The channel was 41 cm long with a 1 cm gap, and the soot came from a propene laminar diffusion flame (Validation Guide). The files cover 22 tests: nominal channel flows of 2.5, 5.0 and 10.0 SLPM, and nominal temperature differences of 100 °C and 200 °C. These tests are not the ones reported in Technical Note 1985 (see Notes), and where the values came from is not documented.

## `NIST_Deposition_Gauge_100.csv` and `NIST_Deposition_Gauge_200.csv`

The two files cover a nominal temperature difference of 100 °C and 200 °C. Each has one row per test:

- rows 1 to 4: 2.5 SLPM;
- rows 5 to 8: 5.0 SLPM;
- rows 9 to 11: 10.0 SLPM.

This matches the four, four and three replicate tests described in the Validation Guide. Following the order of its table, the rows are Tests 1 to 11 (100 °C file) and Tests 12 to 22 (200 °C file).

- `SLPM`: the nominal channel flow rate in standard liters per minute.
- `Sensor1` to `Sensor4`: the soot mass (mg) deposited on the foil at each of the four locations. The units come from the plot label "Measured Mass (mg)" in the scatterplot configuration and the mg units of the FDS devices compared with them. The file does not say which location is nearest the inlet.

Values range from 0.022 mg to 0.117 mg and are given to 0.001 mg. The measured temperature difference and inlet soot concentration of each test are not in the files. They are listed in the Validation Guide and used in the FDS inputs. The exposure time of each test is not recorded.

J. Floyd added the data on January 17, 2020 (commit `a8fb0fa89`, "NIST SDG: Add test data") as a single file, `NIST_Deposition_Gauge.csv`. That file had one column per test and sensor (for example `2p5_100a1` for 2.5 SLPM, 100 °C, replicate a, sensor 1) and two identical rows at t = 0 s and 30 s. The same day it was reshaped into the two current files (commit `89e6e2506`). The values did not change.

## Notes

- Technical Note 1985 describes deposition experiments at channel flows of 3 SLM and 10 SLM. Its temperature differences were about 100 °C and 200 °C, in horizontal and vertical orientations, with 60 min exposures. It measured mass gravimetrically on a single foil at the center of each of the four target boards, and reports foil deposits of 0.05 mg to 0.23 mg. The 2.5, 5.0 and 10.0 SLPM test matrix of these files and of the Validation Guide, with its four or three replicates per flow, does not appear in the report. The masses in these files (0.022 mg to 0.117 mg) also fall partly outside the range the report gives.
- The Validation Guide says the channel was mounted vertically for these tests.
