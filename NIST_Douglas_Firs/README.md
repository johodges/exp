# NIST Douglas Fir Tree Burns

The experiments are described in the following paper:

> W. Mell, A. Maranghides, R. McDermott and S. Manzello. Numerical simulation and experiments of burning Douglas fir trees. Combustion and Flame, 156:2023–2041, 2009.

Single Douglas fir trees were burned at NIST: nine trees about 2 m tall and three about 5 m tall. The measurements were the tree mass and the heat flux at two vertical arrays 2 m and 3 m from the tree. The paper presents the results as averages over three groups: 2 m trees at 14 % moisture (6 trees), 2 m trees at 49 % moisture (3 trees) and 5 m trees at 26 % moisture (3 trees) (Validation Guide). The `Douglas_Fir_*_Test_*.csv` files are records of individual burns. The three `NIST_Douglas_Fir_*_pc.csv` files are group averages and are the files used in the validation plots. The repositories do not record where either set came from beyond the commit history below.

## Individual burns

There are `Douglas_Fir_2_m_Test_<n>.csv` files for *n* = 1 to 9 and `Douglas_Fir_5_m_Test_<n>.csv` files for *n* = 2 to 4. There is no 5 m Test 1. Columns:

- `Time` (s): 1 s intervals, starting at −9 s. The records end between 101 s and 497 s. The files do not say what t = 0 marks.
- `Mass` (kg): tree mass.
- `MLR` (kg/s): mass loss rate.
- `HF1` to `HF16` (kW/m²): heat fluxes.

The files carry no units row. The units are inferred: the initial masses (8 kg to 15 kg for the 2 m trees, 53 kg to 67 kg for the 5 m trees) match the average initial masses in the Validation Guide, and the validation plots label the heat flux in kW/m².

The tests can be assigned to the groups by their initial masses (inferred). The mean initial mass of 2 m Tests 1 to 3 is 13.5 kg, the 49 % group. That of 2 m Tests 4 to 9 is 9.7 kg, the 14 % group. That of 5 m Tests 2 to 4 is 57.9 kg, the 26 % group. These are the Validation Guide's average masses for the three groups.

In the 2 m tests, `MLR` agrees with a central difference of `Mass`, −(*m*(*t*+1) − *m*(*t*−1))/2, to within 0.007 kg/s. In the 5 m tests it agrees only to within about 0.07 kg/s, so the method used there is not known. The heat fluxes have small offsets before the fire (−1.3 kW/m² to +0.6 kW/m²) that are not removed.

The files were added on January 2, 2015 (`43c24b15a`, "FDS Validation: Add individual experimental datasets for NIST Douglas Firs").

## Group averages

The files are `NIST_Douglas_Fir_2_m_14_pc.csv`, `NIST_Douglas_Fir_2_m_49_pc.csv` and `NIST_Douglas_Fir_5_m_26_pc.csv`. The columns are `Time` (s), `MLR` (kg/s) and `HF1` to `HF16` (kW/m²), at 1 s intervals from −9 s to 100 s (2 m trees) or 180 s (5 m trees).

- `5_m_26_pc` equals the mean of 5 m Tests 2 to 4 to within rounding (0.0003 kg/s, 0.05 kW/m²). `HF9` is the mean of Tests 3 and 4 only.
- `2_m_14_pc` is close to the mean of 2 m Tests 4 to 9 but is not equal to it. `MLR` differs by up to 0.014 kg/s and the heat fluxes by up to 4 kW/m².
- `2_m_49_pc` differs more from the mean of 2 m Tests 1 to 3. Its peak `MLR` is 0.212 kg/s against 0.187 kg/s, and the heat fluxes differ by up to 8.6 kW/m² (`HF3`).

It is not documented how the two 2 m averages were formed: which tests went into them, how they were aligned in time, or whether they came from the individual records at all.

The first versions of these files (November 14, 2014, `18a8765b6`) held only `Time` and `MLR` at 14 irregularly spaced times (1.0, 4.1, 7.0, 10.0, 12.9 s, …), which suggests a curve digitized from a figure. The current 1 s data with heat fluxes replaced them on December 5, 2014 (`4c13bc0ed`, "FDS Validation: New NIST Douglas Firs results").

## Heat flux gauges

The validation plots use `HF4`, `HF6`, `HF7`, `HF9` and `HF10` for the array 2 m from the tree and `HF12` to `HF16` for the array 3 m from the tree. They label these gauges with heights of 0.2, 1.2, 2.3, 3.2 and 4.5 m. The positions of `HF1`, `HF2`, `HF3`, `HF5`, `HF8` and `HF11` are not documented in this repository.

## Notes

- In `Douglas_Fir_5_m_Test_2.csv`, `HF9` is `NaN` throughout.
- `Douglas_Fir_2_m_Test_3.csv` ends with a row of empty fields.
