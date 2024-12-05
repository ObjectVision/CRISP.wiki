## Distributing population
To distribute the population, we employ similar methodologies, albeit with nuanced adjustments. Once again, we utilise local and temporal constraints from Marcello Schiavina's research, focusing this time on population densities. The suitability for the population is again the result of the calibration study but augmented by truncating non-negative values. 

The distribution of the population proceeds in four steps:
1.	The initial population is shrunk to accommodate population decline and facilitate densification. First, all cells will lose 10% of their initial population. This proportional reduction has the most significant impact on dense cells. 
2.	All inhabited cells undergo a reduction based on a fixed quota set at 10% of the average initial population across these cells. This step predominantly affects cells with lower densities, as the reduction is absolute. 
3.	Then, the newly built-up areas will be populated based on the average initial built-up population density within the vicinity of a 3x3 cell radius.
4.	The remaining population claim is met by iteratively assigning the population to cells according to suitability with an increasing scaling factor. This assignment is limited by the maximum allowed density.

These steps are designed to effectively reallocate the population, taking into account declines and the need for densification. Adjustments are made for both high- and low-density areas. 

## Allocation of population

### Population and population density
First, we determine the number of persons per km2 of residential built-up area and truncate this to the maximum of 1 million people per km2 of residential built-up area (or one person per m2). Calculating this back to the number of persons per cell, we corrected discrepancies between the GHS and GHSL data layers. 

### Local maxima
Like built-up area simulation, we determine the maximum number of persons per cell that may grow per timestep. 

### Suitability
While local attractiveness for development is expressed as a logit probability for built-up, an unscaled suitability map is used for the population. This unscaled map is an intermediate result of the function used to compute built-up probabilities. However, the negative values are truncated to 0. 

### Allocation procedure
First, the starting population is reduced with a proportional reduction rate. In most cases, the population in all cells is reduced by 2.5%. Then, we will apply an absolute reduction. We first calculate the average population per populated cell per region, which is then multiplied by the absolute reduction rate, for example, 2.5%. Then, this value is redacted from all populated cells up to zero. The proportional and absolute reduction rates are parameter settings that accommodate shrinking populations and internal movements. However, if there is projected shrinkage, the reduction factor is at least two times the projected shrinkage. Thus, we ensure the model always has a pool of people who must be allocated.

Next, we allocate the population to the newly built-up area. This is accomplished by first calculating the average local population density in a residential area multiplied by the freshly built-up area. This is what can maximally be allocated to the newly developed area. This maximum is scaled down if necessary to ensure that the reduced population plus the freshly built-up area population is no more than the regional projection. This additional population is added to the reduced population. In most cases, this has yet to satisfy the regional population projection. 

Next, an iterative process follows to allocate the regionally projected population proportional to the suitability times of the vacancy up to the local maxima as saturation levels. Proportions that are omitted due to the saturation are allocated in subsequent iterations.

To achieve this, we first calculate the remaining vacancy for population per cell, which is the difference between the population for the previous step and the maximum allowed population per cell. This vacancy is multiplied by the suitability and aggregated per region into the ‘sum_suitability’. We then calculate the scale factor, and the remaining claim is divided by ‘sum_suitability’. 

Per iteration, an initial scale factor is fed into the loop. Where we find the lowest value of the room for population, or the multiplication of the regional scale factor times the suitability, and the normalised room for population, this result is then rounded towards an integer to lose fractional people. Next, we must correct the scale factor to accommodate leftover claims by dividing the remaining claim by the realisation in that iteration. This is the rescale factor, which we multiply by the initial scale factor. The new scale factor is then fed into the next iteration. The population from the last iteration is then added to the population before the allocation procedure to obtain the population grid for that timestep. 



