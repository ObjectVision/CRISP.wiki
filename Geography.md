The model at hand is geographically explicit, and therefore depends critically on a number of definitions of geographic space. This section goes into more detail into how geographies are described and delineated in the model. 

# Geography in model mechanics
## Projection systems
The model can run in two separate projection systems, namely in [WGS84](https://epsg.io/4326) ('latlong') and [Mollweide equal area](https://epsg.io/54009) ('Mollweide'). Mollweide equal area is used in the reference projections to ensure consistent estimates of degrees of urbanisation, as those depend on equivalent neighbourhood sizes across the globe. 
Which projection system is ran is governed through `/ModelParameters/domain_EPSG`. If that parameter is set to '54009', the projection system is Mollweide; else it is WGS84. Do note that the choice of projection system also requires e.g. sourcedata and estimated parameters from [[calibration]] (a recent [calibration exercise](https://hdl.handle.net/1871.1/8c115e82-b8f1-4c00-9529-74033dc9259b) has provided parameters for models in both projection systems).

## Study areas
Because of memory limits, the model cannot be run for the entire globe in one go. Thus a study area needs to be defined in order to confine the model. This study area needs to be a continent or country as named with a parameter in `/sourcedata/RegionalUnits/Continents/V` or `/sourcedata/RegionalUnits/Countries/V` respectively. 
To change the study area, adapt `/ModelParameters/StudyArea_manually`. This is a manual setting, study areas can also be changed through an environment variable when accessing the model through a DOS batch file and GeoDMSrun.exe.
A large number of study area definitions are already available for both Mollweide and LatLong in `/Geography/StudyAreas`. If a wanted study area is not yet defined, users can add them by copy-pasting and then adapting code in that model section.

## Compacted domain
The model derives its observations and most data from tiled rasters. These rasters are designated as 'domain' (internal reference is `/geography/domain`). For the sake of computational simplicity, the model does not include all grid cells within a study area. We **exclude** grid cells that
* are not within the territorial boundaries for which exogenous expectations on built-up and population are defined;
* are permanently covered by surface water or ice; and
* are more than 5km away from a grid cell that has _any_ built-up development in 2020.

The resulting selection of grid cells that are included in the modelling are called the 'compacted domain'. This domain is defined here: `/geography/domain_Mollweide/IsCompactedDomain` 

The boundaries-based criterion ensures that grid cells are not somehow included if they are not covered in the exogenous regional projections for built-up and population. We exclude grid cells permanently covered water and ice as sustained built-up development is highly unlikely in such locations (thus we are not taking into account efforts to reclaim land from water). Finally, we exclude all grid cells that are more than 5km away from any known built-up development estmated by [GHSL built-up](https://human-settlement.emergency.copernicus.eu/ghs_buS2023.php) for 2020. This criterion was chosen to restrict the number of observations used for modelling in land-areas with very limited human occupation such as the Sahara desert. Historical analysis shows that, between 1975 and 2020, a negligible amount of built-up development occurred at places that were more than 5km away from a grid cell that had some built-up land in 1975. We therefore think that this selection for optimization does not negatively affect modelling outcomes by cutting out plausible locations for built-up development. As an example, the grid cells included in the compacted domain (1) and the unselected cells in the tiled raster domain (0) are shown for Africa in Figure 1.

_Figure 1 Result of selecting the compacted domain in Africa based on the criteria outlined in this section_
![image](https://github.com/user-attachments/assets/f3dbff89-1465-413a-bdb2-ff37403ef7b7)

## Internally used boundaries



