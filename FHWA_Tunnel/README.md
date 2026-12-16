# FHWA Tunnel Experiments

These data are taken from the following report:

> M. Bilson, H. Raza and W. Connell. Fixed Fire Fighting and Emergency Ventilation Systems for Highway Tunnels – Research Report. FHWA-HIF-23-022, Federal Highway Administration, Washington, D.C., May 2023. https://www.fhwa.dot.gov/bridge/tunnel/pubs/hif23022.pdf

The report is not in the FDS validation test reports folder on Google Drive, and the data were not checked against it.

The files were added in October 2022 in a single commit ("FHWA_Tunnels and NIST_NRC_OLIVE-Fire"). The commit does not say how they were produced or what the suffix `_avg` means. The origin of the `IFAB-NN_avg.csv` files is not documented.

## Experiments

As stated in the FDS Validation Guide:

- The experiments were run at the Institut für Angewandte Brandschutzforschung (IFAB), Germany, in a tunnel of about 1/4 scale: 2.5 m wide, 1.25 m high and 12 m long.
- Three fans drove a longitudinal flow. The fuel was n-heptane or diesel in a pan of 0.3 m² or 0.5 m², under a partially open steel box.
- The heat release rate was measured with a load cell and with oxygen consumption calorimetry.
- The guide's table `tab:FHWA_Test_Matrix` lists the fuel, the nominal heat release rate and velocity, the nozzle type and the nozzle activation time of each test. IFAB-07, IFAB-22 and IFAB-24 had no nozzles.

## Test records

`IFAB-07_avg.csv`, `IFAB-08_avg.csv`, `IFAB-09_avg.csv`, `IFAB-10_avg.csv`, `IFAB-11_avg.csv`, `IFAB-13_avg.csv`, `IFAB-14_avg.csv`, `IFAB-15_avg.csv`, `IFAB-19_avg.csv`, `IFAB-22_avg.csv` and `IFAB-24_avg.csv` each hold one test.

- Row 1 is the header and row 2 is units.
- `Time` (s) runs every 10 s from 0 s to between 570 s and 780 s.
- `HRR-scale` and `HRR-O2` are the heat release rates (kW) from the load cell and from oxygen consumption calorimetry.
- `V015C` is a velocity (m/s). Its location is not documented.
- `T010` to `T115` are gas temperatures (°C). The plotting script `FHWA_Tunnel.py` in the FDS repository places them at 1.0 m, 1.5 m, … 6.5 m, 7.5 m, 9.5 m, 10.5 m and 11.5 m along the tunnel, with the fire at 5.5 m. The Validation Guide describes these as measurements made just below the ceiling.
- Temperatures are given to 0.1 °C, but many values are whole numbers.

The maximum heat release rates are consistent with the nominal values in the Validation Guide. For example, `HRR-scale` peaks at 3160 kW in IFAB-07 (3.0 MW nominal), 1256 kW in IFAB-08 (1.3 MW) and 930 kW in IFAB-13 (1.0 MW).

## Notes

- Where a heat release rate measurement is missing, the column is filled with zeros rather than left out or set to NaN. `HRR-O2` is zero throughout in IFAB-07 and IFAB-10. `HRR-scale` is zero throughout in IFAB-14, IFAB-15, IFAB-19, IFAB-22 and IFAB-24. Both columns of every test are listed in the validation plot inputs, so these zeros appear as measured curves.
- The Validation Guide says the load cell data were used in the simulations when available.
