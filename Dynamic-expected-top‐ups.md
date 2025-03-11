# Introduction
Expected Top-ups (ETs) are used in the CRISP modelling framework to ensure that prior development levels affect additions of built-up land. These are described in more detail in the section [[Built-up allocation]]. The ETs are based on transition matrices in which aggregate outcomes in 2000, 2010 and 2020 were aggregated by prior level of development (per 1% built-up bin in the preceding decade). These values reflect the distribution of built-up development given historical, presumably mostly unconstrained increases in aggregate built-up land. 
The projections applied in the reference application indicate very rapid population growth and even more rapid urbanisation in parts of the world. For some of the functional areas used in the reference application this leads to an absorption of available space that has no historical precedent. In these cases, the empirical ETs would cause entire regions to become developed mostly with mid-range built-up fractions. This seems implausible. The lack of precedent implies that we cannot verify historical responses to space limitations. 

# Definition
As a project-specific assumption, we therefore modify the ETs with a dynamic component. This dynamic component is based on the amount of space available in a functional area. This is defined in `/Analysis/Future/Allocate_Builtup/[YEAR]/Claims/Available_Space` as:

Available_Space = 1 - (total area expected built-up in year / area in compacted domain)

Subsequently, ET values are modified in [CJC: to be continued]
