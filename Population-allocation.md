## Distributing population
Population is distributed according to stylised, universal rules that depend on 1) the simultaneous results of [[built-up allocation]], 2) the locational suitability functions for built-up land that are estimated in the [[calibration]] exercise, and 3) a number of general time and location-specific limitations. We msut concede that, ideally, the population distribution procedure is tied less stringently to built-up modelling than is currently the case (as discussed e.g. [here](https://link.springer.com/article/10.1007/s12061-023-09518-x)). To properly capture population changes, data is required that describes ground-truth, observed population changes. Unfortunately, such population data is still elusive at the global level. Available population data such as provided by GHSL are the result of dasymetric mapping that relies on built-up fractions or built-up volume as a proxy. We thus make use of these, and will later explore population changes in more detail in locations where the needed ground-truth population grids are available.

The distribution of the population proceeds in four steps:
1) The initial population is reduced to accommodate population decline and facilitate densification. This reduction approximates migration out of grid cells. The reduced population partially is moved to a functional-area specific population pool. Population is initially taken out of grid cells that are unattractive according to the logit transformation of locational suitabilities. 
2) If not enough people can be taken out of unattractive grid cells to obtain the expected number of outmigrants,  a blanket percenta of additional people are drawn out of still populated grid cells.
3) Then, the newly built-up areas will be populated based on the average initial built-up population density in the neighbourhood. This neighbourhood is defined using a 3x3 cell radius.
4) The remaining population claim is met by iteratively assigning the population to cells according to suitability with an increasing scaling factor. This assignment is limited by the maximum allowed density.

These steps are designed to allocate newcomers in a functional area and slowly reallocate the population, taking into account declines and the likely slight densification. 

[GHS-POP](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) data serve as the basis for population modelling, with 2020 as the reference year. However the aggregate populations in 2020 according to the GHSL layer do not match national populations in 2020 according to the population projections used in this study. To eliminate any inconsistencies due to agreement on aggregate population counts, Marcello Schiavina has prepared a tailored set of population grids 1975 - 2020 that are fully consistent with the population totals according to the used projections.

## Allocation of population

### Population and population density
First, we determine the number of persons per km2 of residential built-up area and truncate this to the maximum of 1 million people per km2 of residential built-up area (or one person per m2). Calculating this back to the number of persons per cell, we corrected discrepancies between the GHS and GHSL data layers. 

### Local maxima
We start by determining the maximum number of persons per cell that the population may grow in a timestep. A timestep entails a decade, and is noted here as T1 to T2. 

As a general rule, the model does not allow population densities to exceed 100,000 inhabitants per km2. Furthermore, the model applies timestep-specific constraints. These constraints are derived from an extensive analysis of historical population changes according to the 2023 release of [GHS-POP](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php).
* If a cell has the highest local population in a square of 3x3 in T1, it can only increase by 3,500 people per km2 built-up  in T2 (parameter in `/ModelParameters/Pop_r_if_LocalMax`);
* If a cell is populated but it doesn’t have the highest local population in a square of 3x3 in T1, it can only increase in T2 to the local maximum in T1 + 2,500 people per km2 (parameter in `/ModelParameters/Pop_r_if_notLocalMax`);
* If a cell is not populated in T1, it can only increase by 350 people per km2 built-up in T2 (parameter in `/ModelParameters/Pop_r_if_notPopulated`).
These constraints are multiplied with simultaneous built-up fractions; they are grid-cell specific and recomputed in every timestep. The decision tree for these constraints is coded in `/Analysis/Future/Allocate_Population/[YEAR]/LocalMaxima/MaxAllowed_Population`. Finally all constraints are expressed as room for additional population in e.g. `/Analysis/Future/Allocate_Population/Y2030/NewState/Room_for_Population`. This is done by taking the absolute constraint, and reducing it with the population present before allocation.

### Filling population pools
Every functional area has a population pool that contains foreseen population growth plus a parametrized percentage of the prior population. This parameter percentage represents internal migration and is adaptable through `/ModelParameters/Pop_Internal_Migration_Reduction_Rate_base`. In the reference application this internal migration parameter is set at 1%. 
* If the regional population increases, the pool size equals the population growth + the portion of the regional population that is set to migrate within the region.
* If the regional population shrinks, a larger portion of the prior population is taken out of grid cells, ensuring that the model reallocates the wanted internal migration rate. In this case the population pool equals the internal migrants.

Population is subsequently first taken out of locations weighted by unsuitability. This is done using the results from the logit probability function estimated in [[calibration]]. 

[CJC: to be continued]

First, the starting population is reduced with a proportional reduction rate. In most cases, the population in all cells is reduced by 2.5%. Then, we will apply an absolute reduction. We first calculate the average population per populated cell per region, which is then multiplied by the absolute reduction rate, for example, 2.5%. Then, this value is redacted from all populated cells up to zero. The proportional and absolute reduction rates are parameter settings that accommodate shrinking populations and internal movements. However, if there is projected shrinkage, the reduction factor is at least two times the projected shrinkage. Thus, we ensure the model always has a pool of people who must be allocated.

Next, we allocate the population to the newly built-up area. This is accomplished by first calculating the average local population density in a residential area multiplied by the freshly built-up area. This is what can maximally be allocated to the newly developed area. This maximum is scaled down if necessary to ensure that the reduced population plus the freshly built-up area population is no more than the regional projection. This additional population is added to the reduced population. In most cases, this has yet to satisfy the regional population projection. 

Next, an iterative process follows to allocate the regionally projected population proportional to the suitability times of the vacancy up to the local maxima as saturation levels. Proportions that are omitted due to the saturation are allocated in subsequent iterations.

To achieve this, we first calculate the remaining vacancy for population per cell, which is the difference between the population for the previous step and the maximum allowed population per cell. This vacancy is multiplied by the suitability and aggregated per region into the ‘sum_suitability’. We then calculate the scale factor, and the remaining claim is divided by ‘sum_suitability’. 

Per iteration, an initial scale factor is fed into the loop. Where we find the lowest value of the room for population, or the multiplication of the regional scale factor times the suitability, and the normalised room for population, this result is then rounded towards an integer to lose fractional people. Next, we must correct the scale factor to accommodate leftover claims by dividing the remaining claim by the realisation in that iteration. This is the rescale factor, which we multiply by the initial scale factor. The new scale factor is then fed into the next iteration. The population from the last iteration is then added to the population before the allocation procedure to obtain the population grid for that timestep. 



