# Cup Burner Experiments

These data are a compilation of published cup-burner measurements of the minimum extinguishing
concentration (MEC) of inert gases. The compilation is the table "Summary of Cup Burner Data" in the
Cup Burner Experiments section of the FDS Validation Guide, which lists the references for each
fuel–agent pair. The references are:

> R.E. Tapscott. "Best Values" of Cup-Burner Extinguishing Concentrations. Halon Options Technical Working Conference, pp. 265–274, 1996.
>
> T.E. Moore, C.A. Weitz and R.E. Tapscott. An Update and NMERI Cup-Burner Test Results. Halon Options Technical Working Conference, pp. 551–564, 1996.
>
> I. Yamamoto, K. Saito and S. Yamashika. Flame Extinguishing Concentration by Cup Burner Method. Report of Fire Research Institute of Japan, 57, 1984.
>
> R. Sakei, N. Saito, Y. Saso and Y. Ogawa. Flame Extinguishing Concentrations of Halon Replacements for Flammable Liquids. Report of Fire Research Institute of Japan, 90, 1995.
>
> B.Z. Dlugogorski, E.M. Kennedy and K.A. Morris. Thermal Behavior of Cup Burners. Proceedings of the Seventh International Interflam Conference, pp. 445–457, 1996.
>
> R.S. Sheinson, J.E. Penner-Hahn and D. Indritz. The physical and chemical action of fire suppressants. Fire Safety Journal, 15:437–450, 1989.
>
> W.L. Grosshandler, R.G. Gann and W.M. Pitts. Evaluation of alternative in-flight fire suppressants for full-scale testing in simulated aircraft engine nacelles and dry bays. NIST SP 861, National Institute of Standards and Technology, 1994.
>
> N. Saito, Y. Ogawa, Y. Saso, C. Laio and R. Sakei. Flame-extinguishing concentrations and peak concentrations of N₂, Ar, CO₂ and their mixtures for hydrocarbon fuels. Fire Safety Journal, 27:185–200, 1996.
>
> NFPA 2001, Standard on Clean Agent Fire Extinguishing Systems. National Fire Protection Association, Quincy, Massachusetts, 2015.
>
> ISO 14520, Gaseous fire-extinguishing systems – Physical properties and system design. International Organization for Standardization, Geneva, 2006.
>
> J.A. Senecal. Flame extinguishment in the cup-burner by inert gases. Fire Safety Journal, 40:579–591, 2005.
>
> A. Hamins. Flame extinction by sodium bicarbonate powder in a cup burner. Twenty-seventh Symposium (International) on Combustion, pp. 2857–2864, 1998.
>
> R. Hirst and K. Booth. Measurement of Flame-Extinguishing Concentrations. Fire Technology, 13:296–315, 1977.
>
> F. Takahashi, G. Linteris and V. Katta. Extinguishment mechanisms of coflow diffusion flames in cup-burner apparatus. Thirty-First Symposium (International) on Combustion, pp. 2721–2729, 2007.
>
> E.A. Ural. Measurement of the Extinguishing Concentration of Gaseous Fuels Using the Cup-Burner Apparatus. Halon Options Technical Working Conference, pp. 278–283, 2007.

None of these sources is in the FDS validation test reports folder on Google Drive.

`Cup_burner_exp.csv` holds one value per fuel–agent pair, transcribed from the Validation Guide
table. It contains no individual measurements.

## `Cup_burner_exp.csv`

- One column per fuel–agent pair, named `<Fuel>_<Agent>`, for 46 pairs of 16 fuels and 5 agents
  (Ar, CO2, He, N2, SF6).
- The value is the MEC (mol/mol). It is the MEC column of the Validation Guide table divided by 100;
  all 46 values were checked and agree.
- According to the Validation Guide, 110 data sets were examined, and where a pair has more than one
  experiment the table gives the average extinguishing concentration. The individual values and the
  averaging are not in the repository, so a value cannot be traced to a particular reference from
  this folder.
- `Time` is not a measurement. The file has two identical rows at `Time` = 32 and 42 s, which place a
  constant MEC on the plot of the FDS agent volume fraction against time
  (`fds/Utilities/Python/FDS_validation_dataplot_inputs.csv`; inferred from that file).
- The critical flame temperature column of the Validation Guide table, calculated with STANJAN for a
  stoichiometric fuel–air–agent mixture at the MEC, is not in this file.

## Notes

- `Cup_burner_exp.csv` was added on 2018-04-15 by dr_jfloyd (commit 06fb5cac6, "Data for new cup
  burner files"). The commit message does not say how the values were compiled.
- An earlier file, `Cup_burner_data.csv`, added in 2010 with the first Cup_Burner validation cases
  (commit 6d89cc036, shostikk), held unlabelled MEC values for methane and heptane with He, Ar, N2 and
  CO2 (one row of mole fractions and one row whose meaning is not stated). It was removed as unused on
  2022-04-07 (commit 9137bc91f). Several of its values differ from the current file, e.g. methane–Ar
  0.373 versus 0.338 and heptane–Ar 0.4119 versus 0.395.
