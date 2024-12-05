## Distributing population
To distribute the population, we employ similar methodologies, albeit with nuanced adjustments. Once again, we utilise local and temporal constraints from Marcello Schiavina's research, focusing this time on population densities. The suitability for the population is again the result of the calibration study but augmented by truncating non-negative values. 

The distribution of the population proceeds in four steps:
1.	The initial population is shrunk to accommodate population decline and facilitate densification. First, all cells will lose 10% of their initial population. This proportional reduction has the most significant impact on dense cells. 
2.	All inhabited cells undergo a reduction based on a fixed quota set at 10% of the average initial population across these cells. This step predominantly affects cells with lower densities, as the reduction is absolute. 
3.	Then, the newly built-up areas will be populated based on the average initial built-up population density within the vicinity of a 3x3 cell radius.
4.	The remaining population claim is met by iteratively assigning the population to cells according to suitability with an increasing scaling factor. This assignment is limited by the maximum allowed density.

These steps are designed to effectively reallocate the population, taking into account declines and the need for densification. Adjustments are made for both high- and low-density areas. 

