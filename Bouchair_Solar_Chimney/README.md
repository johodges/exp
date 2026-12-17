# Bouchair Solar Chimney

These data are taken from the following thesis:

> A. Bouchair. Solar Induced Ventilation in the Algerian and Similar Climates. PhD thesis, University of Leeds, Leeds, England, 1989.

The thesis is in the FDS validation test reports folder on Google Drive as `Bouchair_Thesis.pdf`.

Bouchair measured the air flow induced through a room and a heated cavity (the "solar chimney") for two inlet heights (0.1 m and 0.4 m), five cavity gaps (0.1 m to 1.0 m) and wall temperatures 10 K to 40 K above a 20 °C ambient. Both files are transcribed from tables in the thesis. Neither contains time-resolved data.

## Mass flow rates

`Bouchair_Mass_Flow_Rates.csv` holds the 40 measured mass flow rates (kg/s) as columns `SC01` to `SC40`, each repeated at `Time` = 0 and 300 s so that the value can be drawn as a horizontal line against the FDS time history. The mapping from column to case is given by `fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`:

- `SC01`–`SC20`: 0.4 m inlet; cavity gaps 0.1, 0.2, 0.3, 0.5 and 1.0 m in groups of four; within each group wall temperatures of 30, 40, 50 and 60 °C (FDS cases `SC_p4_*`).
- `SC21`–`SC40`: 0.1 m inlet, in the same order (FDS cases `SC_p1_*`).

The values are those of Table 4.1 (0.1 m inlet) and Table 4.2 (0.4 m inlet) of the thesis, printed page 72 (PDF page 81), in kg/(m·s), multiplied by 1.5 m. All 40 values were checked against the tables and agree. The thesis states that the mass flow was calculated from the average air velocity, density and area measured at the air inlet, and divided by the length of the cavity to give a flow per unit length (printed page 71).

History of the scaling:

- The file was added by K. McGrattan on Nov 25, 2015, with the tabulated values multiplied by 1.4 m.
- On Oct 14, 2026 ("Bouchair Chimney: Fix scaling error") the values were replaced by the tabulated values multiplied by 1.5 m, the cavity span.

The thesis tabulates the mass flow for the same configurations in several places, and the tables do not all agree. Tables 4.25 and 4.26 (printed page 99) differ from Tables 4.1 and 4.2 in five cases (per unit length, kg/(m·s), Table 4.1/4.2 value first):

- 0.1 m inlet, 0.1 m gap, 60 °C (`SC24`): 0.087 vs 0.090
- 0.4 m inlet, 0.3 m gap, 30 °C (`SC09`): 0.067 vs 0.060
- 0.4 m inlet, 0.5 m gap, 40 °C (`SC14`): 0.083 vs 0.097
- 0.4 m inlet, 0.5 m gap, 50 °C (`SC15`): 0.108 vs 0.113
- 0.4 m inlet, 1.0 m gap, 40 °C (`SC18`): 0.080 vs 0.083

The mass flows printed with the heat transfer coefficients in Tables 4.29 and 4.30 differ from Tables 4.1 and 4.2 in three cases: 0.090 vs 0.087 (`SC24`, `SC_p1_p1_60`), 0.095 vs 0.097 (`SC31`, `SC_p1_p3_50`) and 0.053 vs 0.067 (`SC09`, `SC_p4_p3_30`). `Bouchair_Mass_Flow_Rates.csv` follows Tables 4.1 and 4.2, and `Bouchair_Heat_Transfer_Coefficients.csv` (below) follows Tables 4.29 and 4.30, so the two files disagree for these three cases.

The thesis also gives mass balances at the inlet, the window and the cavity outlet (Tables 4.3 to 4.10, printed pages 75 to 78). These are not in the repository.

## Global convective heat transfer coefficients

Source: A. Bouchair, thesis, `Bouchair_THESIS_uk_bl_ethos_329792.pdf`,
Tables 4.29 and 4.30, printed page 104 (PDF page 113). The CSV transcribes
all 24 HTC values and their accompanying mass flow rates as printed.
HTC units are W/(m2 K). `mdot_exp_kg_s_m` is mass flow per unit cavity
span in kg/(s m). `mdot_exp_kg_s` is the total mass flow in kg/s, calculated
as `mdot_exp_kg_s_m * 1.5 m`.

The four columns correspond to wall temperatures 10, 20, 30, and 40 K above
20 C ambient, mapped here to FDS case temperatures 30, 40, 50, and 60 C.
See also Tables 4.25 and 4.26 (printed page 99) and Tables 4.33 and 4.34
(printed page 107). The mass flows are retained from the HTC tables:
Table 4.29 gives 0.095 for the 0.1 m inlet, 0.3 m gap, 50 C case, whereas
Table 4.25 gives 0.097; Table 4.30 gives 0.053 for the 0.4 m inlet, 0.3 m
gap, 30 C case, whereas Table 4.26 gives 0.060. No corrections are applied.

Equation 4.3, printed page 103 (PDF page 112), defines

    hc = M cp (T_out - T_in) / [2 Y Z (T_wall - T_bulk)]
    T_bulk = (T_in + T_out)/2

For total mass flow M in kg/s, use cavity span Y=1.5 m and height Z=2.0 m,
giving a nominal two-wall area of 6 m2. Equivalently, flow per unit span
uses area per unit span 2Z=4 m. The companion FDS script uses total `mdot`,
cp=1000 J/(kg K), T_in=20 C, and separate temporal means of `mdot` and
the spatially averaged `T_outlet` over the last half of the available run.
The area follows Eq. 4.3 without deducting the cavity inlet opening.

Bouchair excludes 0.5 and 1.0 m gaps from these HTC tables because of
flow complexity (printed page 103); no experimental HTC is assigned to them.

The file was added by R. McDermott on Oct 15, 2026 ("add heat transfer coefficient data from Bouchair thesis"). The 24 HTC values and mass flows were checked against the text of Tables 4.29 and 4.30 and agree.

## Python comparison plot

`Utilities/Python/scripts/bouchair_htc.py` in the FDS repository writes
`Bouchair_HTC.csv` and `Bouchair_HTC.pdf`. The PDF plots positive matched
experimental/predicted HTC pairs on equal log scales. Black lines show
unity and experimental spread; red lines show model bias and model spread.
The statistics use the ten-bin weighting and log-ratio formulas from
`fdsplotlib.scatplot`. Dashed bounds use factors `1+2*sigma`, as in FDS.

Supply `--sigma-e` as a relative standard deviation (fraction) when an HTC
experimental uncertainty is available. If omitted, the FDS fallback sets
experimental and model variances equal to half the log-ratio variance;
the PDF explicitly labels the experimental uncertainty as estimated.
This fallback is not a thesis-reported uncertainty. The 0.08 mass-flow
uncertainty from the reference figure is not assigned to HTC.

## Notes

- The FDS Validation Guide (Heat Flux chapter, "Bouchair Solar Chimney") states that the thesis gives the mass flow per unit length of the 1.4 m inlet slot and that the plots show total mass flow. Since the Oct 14, 2026, change the file uses 1.5 m, and the thesis describes the division as by the length of the cavity.
- The FDS Validation Guide (Experiment chapter) describes the cavity as 1.5 m wide.
