# Loughborough Jet Fire Experiments

The FDS Validation Guide cites the following paper for these experiments:

> B.J. Lowesmith and G. Hankinson. Large scale high pressure jet fires involving natural gas and natural gas/hydrogen mixtures. Process Safety and Environmental Protection, 90:108–120, 2012.

The paper is not in the FDS validation test reports folder on Google Drive and could not be obtained for this review, so the values have not been checked against it. The origin of the values in this folder is not documented.

The tests are also described in Section 3.2 of the following report, which documents the Sandia model validation database (a spreadsheet) for fires at LNG facilities:

> A. Luketa. Model Validation Database for Fires Involving Fuels at Liquefied Natural Gas Facilities (Version 2). SAND2026-19311, Sandia National Laboratories, Albuquerque, New Mexico, April 2026.

That report also points to an HSE report with more heat flux data for the pipe: I. Bradley, A Review of the Applicability of the Jet Fire Resistance Test Method to Severe Release Scenarios, HSE Research Report RR1120, 2017.

Loughborough University ran six horizontal high-pressure jet fires at Spadeadam, three with natural gas and three with a natural gas/hydrogen mixture. The repo has the three natural gas tests, through 20 mm, 35 mm and 50 mm holes (Tests 1, 2 and 3). The test conditions are in the Validation Guide table. Each jet hit a 0.9 m diameter, 16 m long steel pipe.

## Data (`jetN.csv`)

Each file has two rows, at `Time` = 0 s and 100 s, with identical values. The time column is not a measurement. All values are steady values. Heat fluxes are in kW/m² (inferred from their magnitudes and the Validation Guide plots).

- `C01`–`C40`: total heat flux to the pipe from the calorimeters on its surface. SAND2026-19311 says the pipe carried 40 calorimeters. The Validation Guide (Heat Flux chapter) has a figure that shows the positions of C01–C08, C12–C21, C25–C30 and C32–C37 on the top, front, bottom and back of the pipe. The positions of C09–C11, C22–C24, C31 and C38–C40 are not shown.
- `top`, `bottom`, `front`, `back`: SAND2026-19311 says the pipe also carried four radiometers, and that their positions were not reported. These columns appear to be those radiometers, labelled by the face of the pipe (inferred from the names). Dataplot does not use them.
- `R1`–`R9`: incident heat flux at nine far-field wide-angle radiometers. The Validation Guide lists their positions relative to the pipe center for each test.
- `L_F`: flame length (m): 19.8, 37.8 and 49.9 m, as in the Validation Guide table. SAND2026-19311 defines it as the horizontal distance from the release point to the edge of the visible flame.

`NaN` marks a gauge with no value.

## History

The files were added in July 2021 (commit "Add Loughborough and Sandia Methane data"). The `L_F` column was added in August 2021 (commit "BGC/GRI LNG and Loughborough Jet"). No other values have changed.
