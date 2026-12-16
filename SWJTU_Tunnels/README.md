# SWJTU Tunnel Experiments

These data are associated with the following paper:

> K.H. Wang, J.M. Chen, Z.K. Wang, D.L. Gao, G.Y. Wang and P. Lin. An experimental study on self-extinction of tunnel fire under natural ventilation condition. Tunnelling and Underground Space Technology, 84:177–188, 2019. doi:10.1016/j.tust.2018.11.006

The paper is not in the FDS validation test reports folder on Google Drive, and the data were not checked against it.

The origin of `SWJTU_Tunnels_Gases.csv` is not documented. It was added in March 2019 with the commit message "New tunnel data". `SWJTU_Tunnels_Extinction.csv` was added three days later with the commit message "Add extinction time".

## Experiments

As stated in the FDS Validation Guide:

- Methanol and propane fires of 5.6 kW to 16.8 kW were burned in a 1:20 reduced-scale tunnel at Southwest Jiaotong University, Chengdu, China. The tunnel was 0.45 m wide, 0.23 m high and 20.8 m long, open at both ends, with the burner at its center.
- All of the fires self-extinguished except the 5.6 kW methanol fire.

The tests are labelled I-1 to I-6. In the FDS input files, I-1 to I-3 burn methanol and I-4 to I-6 burn propane.

## Gas concentrations

`SWJTU_Tunnels_Gases.csv`:

- Row 1 is the header. There is no units row.
- `Time` (s) runs every 3 s from −60 s to 1707 s.
- `I-n O2 d`, `I-n CO d` and `I-n CO2 d` are the volume fractions of O₂, CO and CO₂ in test I-*n* at the location `d` (`0.2m` or `5m`). O₂ and CO₂ are given to 0.0001, CO to 0.000001.
- The FDS input files put the burner at 10.0 m and the gas measurement points at 10.2 m and 15.0 m along the tunnel, so `d` appears to be the distance from the burner (inferred).
- Each record ends with NaN. The last values are at about 380 s (I-2 and I-5), 400 s (I-3), 630 s (I-4) and 230 s (I-6). The record of I-1 runs to the end of the file.

## Heat release rate and extinction

`SWJTU_Tunnels_Extinction.csv` gives the heat release rate (kW) of each test as a step function, in pairs of columns `Time_n` (s) and `HRR_n` (kW):

| Test | I-1 | I-2 | I-3 | I-4 | I-5 | I-6 |
|---|---|---|---|---|---|---|
| Heat release rate (kW) | 5.6 | 11.2 | 16.8 | 5.3 | 10.9 | 15.8 |
| Time of drop to zero (s) | 1000 | 351 | 319 | 592 | 307 | 204 |

I-1 did not self-extinguish, so its 1000 s is presumably the end of the step function rather than an extinction time (inferred). The source of the extinction times is not documented.
