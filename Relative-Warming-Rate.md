## Overview

The Relative Warming Rate (RWR) is a diagnostic for assessing the strength of soil moisture limitation on evapotranspiration, by quantifying how rapidly the land surface warms relative to the overlying atmosphere during dry spells of at least 10 days.  The RWR was described using global reanalyses and satellite observations by Gallego-Elvira et al ([2016](https://doi.org/10.1002/2016GL068178)) and used to evaluate CMIP5 models in Gallego-Elvira et al ([2019](https://doi.org/10.1029/2019GL082962)).  The RWR code in this repository is merged directly from the [`dry_spell_rwr` repository](https://github.com/ppharris/dry_spell_rwr) listed in the code availability statements of those papers.

Global observation-based estimates of soil moisture and evapotranspiration have large uncertainties and compatibility issues that make them difficult to use for climate model evaluation.  The RWR was designed to use more routinely available observed and modelled variables to assess soil moisture&ndash;evapotranspiration relationships.  The diagnostic calculates the difference between land surface and near-surface air temperature anomalies at 1200 LT on clear-sky days during rain-free dry spells.  Composite difference in temperature anomalies (TD) is then calculated by averaging across multiple events as a function of day of dry spell, from which **RWR is the slope of a linear regression of TD onto day number** over days 2 to 10 of the dry spell.  (The first dry day is labelled day 1, and is omitted to avoid the strong effect of interception evaporation on surface temperature.)

* Gallego‐Elvira et al (2016) Global observational diagnosis of soil moisture control on the land surface energy balance. Geophys. Res. Letts., 43, 2623–2631, https://doi.org/10.1002/2016GL068178

* Gallego-Elvira et al (2019) Evaluation of Regional‐Scale Soil Moisture‐Surface Flux Dynamics in Earth System Models Based on Satellite Observations of Land Surface Temperature, Geophys. Res. Letts., 46, 5480-5488, https://doi.org/10.1029/2019GL082962

## Outputs

Running this recipe will output for each dataset in the recipe (i) netCDF files containing daily input variables at 1200 LT, (ii) a text file of dry spell events and a netCDF file of a spatial field of RWR, and (iii) a standard plot of RWR:

[[images/CMIP5_CNRM-CM5_amip_r1i1p1_rwr.png]]

## ESMValTool Recipe

The recipe for this diagnostic is `porcpy/recipes/recipe_rwr.yml`.  It require the following CMOR variables at a `3hr` frequency:

* `pr`: Preipitation flux (kg m-2 s-1)
* `tas`: Near-Surface Air Temperature (K)
* `tslsi`: Surface Temperature Where Land or Sea Ice (K)
* `rsds`: Surface Downwelling Shortwave Radiation (W m-2)
* `rsdscs`: Surface Downwelling Clear-Sky Shortwave Radiation (W m-2)

The recipe defaults to calculating daily total precipitation from 0900 to 0900 LT and interpolating other variables to 1200 LT, but both of these changed in the recipe via `local_time` setting under the `pr` and `tas` variables.  Similarly, the analysis period is chosen by setting the `start_year` and `end_year` of the `tas` variable, and both years are _included_ in the analysis:
```yaml
      tas: &var_opt
        start_year: 1979
        end_year: 1980
        local_time: 12.0
      pr:
        local_time: 9.0
```

Input data are specified by lines in the `datasets` section of the recipe:
```yaml
datasets:
  - {dataset: CNRM-CM5, project: CMIP5, exp: amip, ensemble: r1i1p1}
  - {dataset: MIROC5, project: CMIP5, exp: amip, ensemble: r1i1p1}
```
Additional lines can be added for different models, experiments, and rip variants. A particular model can be included on multiple lines, e.g., for analysing different rip variants or experiments. Including lines more than once is likely to result in an error as the ESMValTool preprocessor will try to generate intermediate files with the same name but is not permitted to overwrite existing files.

## Main interface
