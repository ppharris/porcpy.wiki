## Overview

This is a diagnostic for assessing the impact of soil moisture on the generation of daily near-surface air temperature extremes in Asia during the East Asian Summer Monsoon months of June to August (JJA).  We define hot days to be JJA days with temperatures warmer than the 90th percentile of all JJA days in all years under analysis, from which we calculate the number of hot days (NHD) per calendar year.  The NHD is then regressed onto antecedent precipitation over a set of accumulation periods: JJA (concurrent), May (one-month accumulation), Apr-May (two-month accumulation), and Mar-May (three-month accumulation).  Regressions are calculated globally for each model grid box and for three regions of Asia: north-east China (110 to 120&#176;E, 30 to 40&#176;N), Tibet (80 to 95&#176;E, 29 to 37&#176;N), and south-east Asia (100 to 110&#176;E, 10 to 20&#176;N).

## Outputs

Running this recipe will output for each dataset in the recipe (i) netCDF files of annual NHD and seasonal antecedent mean precipitation, and (ii) precipitation vs NHD maps of correlation coefficient for each season and scatter plots for each of the three regions:

[[images/CMIP5_HadGEM2-A_amip_r1i1p1_rmaps_1980_2000.png]]
[[images/CMIP5_HadGEM2-A_amip_r1i1p1_scatter_1980_2000.png]]
[[images/CMIP5_BNU-ESM_amip_r1i1p1_rmaps_1980_2000.png]]
[[images/CMIP5_BNU-ESM_amip_r1i1p1_scatter_1980_2000.png]]

## ESMValTool recipe

The recipe for this diagnostic is `porcpy/recipes/recipe_hot_days.yml`.  It requires the following CMOR variables at a `day` frequency:

* `pr`: Preipitation flux (kg m-2 s-1)
* `tas`: Near-Surface Air Temperature (K)

All calculations and output files are made on the native grid of the respective model; no spatial interpolation is performed on the data.  By default the recipe defines a hot day using the 90th percentile of daily temperature, but this can be in the recipe via the `quantile` setting to the `tas` variable.  Similarly, the analysis period is chosen by setting the `start_year` and `end_year` of the `tas` variable, and both years are _included_ in the analysis
```yaml
      tas: &var_opt
        start_year: 1980
        end_year: 1983
        quantile: 0.9
```

Input models are specified by lines in the `datasets` section of the recipe:
```yaml
  - {dataset: CNRM-CM5, project: CMIP5, exp: amip, ensemble: r1i1p1}
  - {dataset: HadGEM2-A, project: CMIP5, exp: amip, ensemble: r1i1p1}
```

## Main interface
