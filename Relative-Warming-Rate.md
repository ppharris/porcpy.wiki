## Overview

The Relative Warming Rate (RWR) is a diagnostic for assessing the strength of soil moisture limitation on evapotranspiration, by quantifying how rapidly the land surface warms relative to the overlying atmosphere during dry spells of at least 10 days.  The RWR was described using global reanalyses and satellite observations by Gallego-Elvira et al ([2016](https://doi.org/10.1002/2016GL068178)) and used to evaluate CMIP5 models in Gallego-Elvira et al ([2019](https://doi.org/10.1029/2019GL082962)).  The RWR code in this repository is merged directly from the [`dry_spell_rwr` repository](https://github.com/ppharris/dry_spell_rwr) listed in the code availability statements of those papers.

Global observation-based estimates of soil moisture and evapotranspiration have large uncertainties and compatibility issues that make them difficult to use for climate model evaluation.  The RWR was designed to use more routinely available observed and modelled variables to assess soil moisture&ndash;evapotranspiration relationships.  The diagnostic calculates the difference between land surface and near-surface air temperature anomalies at 1200 LT on clear-sky days during rain-free dry spells.  Composite difference in temperature anomalies (TD) is then calculated by averaging across multiple events as a function of day of dry spell, from which **RWR is the slope of a linear regression of TD onto day number** over days 2 to 10 of the dry spell.  (The first dry day is labelled day 1, and is omitted to avoid the strong effect of interception evaporation on surface temperature.)

* Gallego‐Elvira et al (2016) Global observational diagnosis of soil moisture control on the land surface energy balance. Geophys. Res. Letts., 43, 2623–2631, https://doi.org/10.1002/2016GL068178

* Gallego-Elvira et al (2019) Evaluation of Regional‐Scale Soil Moisture‐Surface Flux Dynamics in Earth System Models Based on Satellite Observations of Land Surface Temperature, Geophys. Res. Letts., 46, 5480-5488, https://doi.org/10.1029/2019GL082962

## Outputs

Running this recipe will output for each dataset in the recipe (i) netCDF files containing daily input variables at 1200 LT, (ii) a text file of dry spell events and a netCDF file of a spatial field of RWR, and (iii) a standard plot of RWR:

[[images/CMIP5_CNRM-CM5_amip_r1i1p1_rwr.png]]

## ESMValTool Recipe
## Main interface