The principal aim is to forecast the population per grid cell through to the year 2100, commencing with modelling built-up areas and subsequently populating these areas based on suitability scores alongside local, regional, and temporal constraints.

## Distributing built-up area
This extension can be allocated to cells subject to local and temporal limitations to distribute the regional increment of built-up area (the difference between the baseline and forecasted states). Marcello Schiavina empirically establishes these limitations and prescribes the maximal increase per time step in the proportion of built-up area per cell, contingent on whether a cell represents a local maximum, is devoid of built-up area or has reached saturation. The difference between the maximal permitted built-up area in a time step, and the initial level denotes the potential addition to a cell. The most appropriate cells for the allocated built-up area are determined through logistic regression analysis conducted by the Vrije Universiteit Amsterdam, described in this study as the calibration. The resultant coefficients for each influencing factor are amalgamated with the geographical data of these factors to produce a probability map that delineates the likelihood of the presence of built-up areas.

These three components—the additional regional claims, potential additions per cell, and suitability scores per cell—are employed to derive a demarcation line that segregates the cells according to their suitability, ensuring that the potential increase in built-up area in the more suitable cells provides ample space to satisfy the regional claims.

##	Allocation of built-up area

### Model calibration
Model setup is a compromise that makes the best of available methods and limited data. The introduced modelling logic aims for the regionally projected new development to be located in the most likely locations while maintaining built-up value distributions close to historical value distributions. This setup is especially limited because available built-up data is unsuitable for grid-based comparisons over time. Statistical methods are more reliable when assessing land use's static presence than fractions' changes. The model setup, therefore, multiplies the results of two empirical elements (namely, estimated suitabilities and a moving-up probability) with a counterbalancing mechanism so that the equation is Weight = % Suitability * Moving-up probability * Balancing factor. 

### Suitabilities
The % suitability for the built-up area is determined using a logistic regression analysis performed by the Vrije Universiteit Amsterdam. This logistic regression explains the presence of grid cells at least 2.5% built-upon. In this study, this is referred to as the calibration. The resulting coefficients per attributing factor are combined with the geographical data of these factors to generate a map that shows the unscaled suitability values of built-up being present. Subsequently, this is transformed using a logit function to express the %suitability or probability of the built-up area being present. 


Variables | Africa | Asia | Australia Oceania | Europe | North America | South America
-- | -- | -- | -- | -- | -- | --
Intercept | 1.759 | 0.310 | 7.393 | -4.620 | 2.761 | 1.674
ln_PopulationDensity_2000_8dir | 0.706 | 0.846 | 1.090 | 1.754 | 0.865 | 1.604
Distance2Coastline | -0.004 | -0.003 | -0.015 | -0.003 | -0.008 | -0.016
Distance2LargeInlandWater | -0.003 | 0.001 | -0.005 | -0.002 | -0.004 | -0.004
Distance2MajorRoads | -0.003 | -0.013 | -0.008 | -0.036 |   | -0.017
Distance2SecundaryRoads | -0.005 | 0.001 | -0.004 | -0.003 | -0.006 | 0.008
gc_cities | -0.009 | -0.011 | -0.020 | -0.004 | -0.010 | -0.016
gc_towns |   |   | -0.008 | -0.012 | -0.012 |  
gc_villages | -0.070 | -0.010 | -0.011 | -0.042 | -0.037 | -0.018
Elevation | 0.0004 | -0.0004 | -0.001 | -0.001 | 0.0004 | 0.0002
slope | -0.022 |   | -0.150 |   |   | -0.035
TRI_mean | -1.458 | -1.941 | -2.110 | -0.446 | -1.566 | -1.486
IsProtectedArea | -0.204 | -0.170 |   |   | -0.415 | -0.193
IsFloodProneArea_RP100 | -0.165 |   |   | 0.128 | 0.667 |  
Earthquakes_MMI_Index | 0.084 | 0.055 | -0.113 | 0.020 | -0.022 | -0.131
Landslide_prone | -0.206 | -0.067 | -1.049 | -0.455 | -0.352 | -0.198



