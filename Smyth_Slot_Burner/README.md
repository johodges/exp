# Profiles in the methane/air diffusion flame at atmospheric pressure using the Wolfhard-Parker burner, 2D rectilinear geometry:

These data are from the Wolfhard-Parker slot burner experiments of K.C. Smyth and co-workers at NIST. The FDS Validation Guide cites:

> T.S. Norton, K.C. Smyth, J.H. Miller, and M.D. Smooke. Comparison of Experimental and Computed Species Concentration and Temperature Profiles in Laminar, Two-Dimensional Methane/Air Diffusion Flames. Combustion Science and Technology, 90:1–34, 1993.

> K.C. Smyth. NO Production and Destruction in a Methane/Air Diffusion Flame. Combustion Science and Technology, 115:151–176, 1996.

The `.txt` files are the experimenters' data set. The description below, down to "Other hydrocarbon concentrations", is written in the first person and appears to be the description that came with it. The three `Smyth_Slot_Burner_*mm_Exp.csv` files are extracted from the `.txt` files for use with FDS. See [Provenance and Processing](#provenance-and-processing) at the end.

The text (.txt) files contain profiles of species concentrations (mole fraction), temperature (K), and velocity (cm/s), as well as profiles of the mixture fraction and scalar dissipation rate. Species include Ar, CH, CH3, C2H2, C6H6, CH2O, CH4, CO, CO2, H2, H2O, H atom, N2, NO, O2, and O atom. A complete listing of literature citations is also included.  

Each file contains a one line of header, followed by two or more columns - lateral position (in mm) versus concentration, temperature, or velocity at one or more heights above the burner surface. The file label specifies the particular species, and "B" indicates the best data. When a file contains information at only one height, this height is also indicated - i.e., "-B9" stands for best data at 9 mm above the burner. In this best data set, all of the original data files have been centered and symmetrized (left and right hand sides averaged) with respect to the burner centerline. No smoothing has been carried out, except for the velocity files. Radiation corrections have been made for the thermocouple temperature data, but thermophoretic effects have not been included in the velocity profiles.

## Measurement Uncertainties. 

A detailed discussion of measurement uncertainties and database consistency checks can be found in T.S.
Norton, K.C. Smyth, J.H. Miller, and M.D. Smooke, Combustion Science and Technology 90:1-34 (1993), wherein our experimental results are compared to computations of Smooke. In addition, a discussion of radical concentrations (specifically H atom, O atom, OH, CH, triplet CH2, and CH3) has been presented in K.C. Smyth, Combustion Science and Technology 115:151-176 (1996).

## Analysis

Most of the data files are for heights of 7, 9, and 11 mm. This has been a convenient region in which to analyze hydrocarbon chemistry because the concentrations of acetylenic and aromatic hydrocarbons are appreciable, yet significant amounts of soot have not yet formed.  With a reasonably complete set of species concentrations, as well as data on temperatures and velocities, two types of analyses have been carried out: (1) net production and destruction rates and (2) reaction rates for specific elementary steps. The particular species are listed below:

C2H2, C4H6, and C6H J.H. Miller, W.G. Mallard, and K.C. Smyth, Twenty-First Symposium (International) on Combustion,
pp. 1057-1065 (1986) and K.C. Smyth and J.H. Miller, Science 236:1540-1546 (1987).

CH3 J.H. Miller and P.H. Taylor, Combustion Science and Technology 52:139-149 (l987).

OH K.C. Smyth, P.J.H. Tjossem, A. Hamins, and J.H. Miller, Combustion and Flame 79:366-380 (1990).

CH T.S. Norton and K.C. Smyth, Combustion Science and Technology 76:1-20 (1991).

NO K.C. Smyth, Combustion Science and Technology 115:151-176 (1996).

## Benzene concentration:

Since the original paper was written on profile measurements [K.C. Smyth, J.H. Miller, R.C. Dorfman, W.G.  Mallard, and R.J. Santoro, Combustion and Flame 62:157-181 (1985)], our toluene calibration procedure has been found to be in error because a significant M-1 daughter ion peak was not taken into account [see Fig. 2 of A.  Hamins, D.T. Anderson, and J.H. Miller, Combustion Science and Technology 71:175-195 (1990)]. This results in a lower maximum benzene concentration. Our revised estimate of the peak concentration at H = 9 mm is 450 ppm with an uncertainty of 40%. This value is somewhat higher than that given in Table I of the Hamins et al. paper.  There may also be an additional systematic error, since Phil Westmoreland has reported that only 72% of the mass
78 peak was due to benzene in similar mass spectrometric experiments [P.R. Westmoreland, A.M. Dean, J.B.
Howard, and J.P. Longwell, Journal of Physical Chemistry 93:8171 (1989)].

## Other hydrocarbon concentrations:

Profiles of C4H2 and C4H6 are reported in K.C. Smyth, J.H. Miller, R.C. Dorfman, W.G. Mallard, and R.J. Santoro, Combustion and Flame 62:157-181 (1985). Peak concentrations for additional hydrocarbon species are given by A.  Hamins, D.T. Anderson, and J.H. Miller, Combustion Science and Technology 71:175-195 (1990) - see their Table I.

## Provenance and Processing

K. McGrattan added the `.txt` files on April 11, 2018 (commit `83b6cd82f`, "Smyth Slot Burner: Add complete data set"). He added the first part of this README the same day. Where the files were obtained is not recorded.

The `.txt` files share a format:

- one or two title lines that name the quantity and the measurement method
- a header row
- rows of lateral position (mm) from −10 mm to 10 mm in 0.2 mm steps, followed by one column per height above the burner

The units are not stated in the files. The temperatures are in K. The species values are mole fractions, as stated above. The velocities are in cm/s, as stated above.

`Temperature-thermocouple-radiation-corrected-original.txt` holds radiation-corrected thermocouple temperatures at heights of 3 mm to 19 mm. The left and right sides differ in this file. `Temperature-thermocouple.txt` is its symmetrized form at 3 mm to 11 mm. Each value is the average of the values at +x and −x in the original file. For example, at ±1.0 mm and H = 3 mm, (422.3 + 381.7)/2 = 402.0 K. The centerline values are unchanged.

### Files used by FDS

`Smyth_Slot_Burner_7mm_Exp.csv`, `Smyth_Slot_Burner_9mm_Exp.csv`, and `Smyth_Slot_Burner_11mm_Exp.csv` hold the profiles at heights of 7 mm, 9 mm, and 11 mm above the burner. They contain the positive half of the symmetric profile only.

- `x (m)` is the lateral position, from 0 m to 0.01 m in steps of 0.0002 m. It is the `.txt` position converted from mm to m.
- `T` is the temperature (°C), equal to `Temperature-thermocouple.txt` minus 273.15.
- `CH4`, `O2`, `CO2`, `CO`, `Ar`, `C2H2`, `H2`, `H2O`, and `N2` are mole fractions. They come from `CH4-B.txt`, `O2-B.txt`, `CO2-B.txt`, `CO-MS-B.txt` (CO by mass spectrometry, not the TDL file), `AR-B.txt`, `C2H2-B.txt`, `H2-B.txt`, `H2O-B.txt`, and `N2-B.txt`. The `N2` profile is calculated, not measured, according to the title line of `N2-B.txt`.

Every value in the three files was checked against the `.txt` files. `T`, `CH4`, `O2`, `CO2`, `CO`, and `N2` are copied exactly. `Ar`, `C2H2`, `H2`, and `H2O` are rounded to three significant figures. The FDS validation plots use `T`, `CH4`, `O2`, `CO2`, `CO`, `H2`, and `H2O`.

History of the `.csv` files:

- J. Floyd first committed them in June 2008 with only the columns `x (m)`, `CH4`, `O2`, `CO2`, `CO`, and `T`.
- In January 2009 the 7 mm file was overwritten by mistake with the 11 mm data and extra columns, in a commit about FDS source code. It was restored to its original content in March 2009 (commit `c18bd4cb2`, "Restore 7 mm Smyth data to its original form").
- In April 2018 the three files were regenerated with the additional species and their present column order (commit `83b6cd82f`).
