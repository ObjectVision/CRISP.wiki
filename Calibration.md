Calibration is meant here as the process of fitting a statistical model that best describes the likeliness that a grid cell is built-upon. The results of calibration are used to describe the locational suitability of a grid cell for urban development. The calibration process has been performed by means of a logit model using the [AutoGLM](https://github.com/BPJandree/AutoGLM) package. This model describes the presence of at least 2.5% built-up land in a grid cell, so that any grid cell with 2.5% built-up land have the value one, and all grid cells with less than 2.5% built-up land have the value zero. An elaborate discussion of the calibration process and choices can be found [here](https://research.vu.nl/en/publications/calibration-of-the-2burp-model-a-global-assessment-of-local-built).

All data are collected in csv files internally within the modelling framework (through study-area specific files that can be generated via `/Analysis/Calibration/Export_DataForCalibration/Result`). A considerable amount of factors were tested during the model fitting process. These include static calibration factors, which are generally provided by other institutes or researchers, and loaded as exogenous datasources; and dynamic calibration factors, which are calculated on-the-fly in the modelling framework.

## Static calibration factors
- BU_RES_2000: Built-up area per cell in the year 2000
- BU_RES_2020: Built-up area per cell in the year 2020
- Pop_2000: Population per cell in the year 2000
- Pop_2020: Population per cell in the year 2020
- Elevation: Elevation in a cell in meters.
- Slope: Slope in degrees based on EROS 30 arc-second digital elevation model (EROS Center, 2018) using ArcGIS.
- Mean Terrain Roughness Index: (Riley, DeGloria, & Elliot, 1999) using ArcGIS on EROS 30 arc-second digital elevation model (EROS Center, 2018).
- IsProtectedArea: indicated whether a grid cell is within a protected area according to the World Database on Protected Areas (WDPA).
- IsFloodProneArea: indicates whether a grid cell is prone to being flooded, as indicated by an OECD inundation map with a return period of 100 years.
- Earthquakes Modified Mercalli Intensity Index: MMI index by UNEP/DEWA/GRID-Europe for the Global Assessment Report on Risk Reduction (GAR). Based on the Shakemap Atlas from USGS. Unit is the expected number of events per 1000 years.
- LandSlide_risk: indicates how likely a grid cell is affected by landslides, according to a recent ARUP study. The values range from 1 to 4, with 1 being the least likely subject to landslides, and 4 being the most likely.
Distance to coastline: This is a coastline data set obtained from Katarzyna Goch (JRC), and the distance is calculated in GeoDMS.
- Distance to rivers: data from Hydro Rivers v10 by Hydro Sheds, distance calculation in GeoDMS.
Distance to lakes: data from the Global Lakes and Wetlands Database (GLWD) at grid level 3, distance calculated in GeoDMS.
Distance to major roads: roads from the GRIP4 database. Road classes 1, 2, and 3 are major. The distance calculation is done in GeoDMS.
- Distance to secondary roads: roads from GRIP4 database. Road classes 4 and 5 are secondary. The distance calculation is done in GeoDMS.

## Dynamic calibration factors
- Pop_Density_2020_8dir: Average population density in directly surrounding cells.
- Travel costs to villages, towns, and cities: indicate the relative difficulty to reach the closest village (or town, or city), town (or city), and city, respectively. These variables are based on physical geography, country borders and the [degrees of urbanisation](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:Degree_of_urbanisation) definition of settlement types. 

For the composition of suitability factors related to accessibility to existing and future settlements, it has been decided not to depend too much on existing infrastructure. Instead we rely on abstract travel costs that are computed as the weighted cost-distance to a specific destination. In case of a flat domestic plain, these costs are roughly equivalent to Euclidean distance. Weights are applied to overcome slopes, waterbodies, high elevations and national boundaries, with the value of weights inspired by the JRC's [global accessibility map](https://forobs.jrc.ec.europa.eu/gam/sources). 

Two approaches have been developed to compute these weighted costs. The currently implemented version creates an explicit network that connects every grid cell to its 8 neighbours. GeoDMS's `impedance_table' function is subsequently used to get a cost estimate to reach the closest set of destination points, if any destination is within cutoff distance. 

The used network definition is given in `/Preprocessing/Calculate_GridDistances/Network` . Results with historical settlements can be found in `/Preprocessing/GridDistances/[Y____]/get_Grid_Costs_netw`

An alternative specification has been developed as well, which depends on grid-based distance search instead. To do this, an extended version of the griddistance operator has been implemented in GeoDMS. This version:
- Takes into account the latitude-specific aspect ratio of lat-long rasters.
- Allows the specification of a maximum impedance to prevent calculating more than necessary.
- Allows for the use of zones and a zonal boundary impedance specification.

This operator requires that the model's geographic coordinates system allows that the modelling grid is easily warped to an equidistant projection type (such as Mercator). The model currently runs in Mollweide, for which grids are not easily warped to an equidistant equivalent. The use of this operator has therefore been discontinued. In case of interest, the implementation is still present in older model versions. See the item: `costsgrid_zonal_untiled_maximp_latitude_specific` in the GridDists.dms file from Spring - Summer 2024.


