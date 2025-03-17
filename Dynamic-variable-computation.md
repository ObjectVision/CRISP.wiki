The model entails a number of grid-based variables that are used in [[calibration]] to fit models describing the presence of built-up land. Most of the used variables are static, meaning they do not change throughout the modelling sequence. Some of those variables do require some preprocessing, as is described in [[prior variable preparation]]. This section describes variables that are computed dynamically, meaning that they are recomputed with results from the concurrent or prior model iteration.

## Degrees of urbanisation
Degrees of urbanisation are a method of discerning geography into levels of urbanisation. A summary of the technique is given by GHSL [here](https://human-settlement.emergency.copernicus.eu/degurba.php). They are computed based on 1km population grids. Depending on user inputs, the mechanism can also include built-up fractions as a secondary variable. This mechanism has been coded in a Matlab and an ArcGIS version, with tools available publicly [here](https://human-settlement.emergency.copernicus.eu/tools.php). The degrees of urbanisation either discern three levels of urbanisation (level 1) or six levels of urbanisation (level 2).
For this project the Matlab code has been reproduced as a GeoDMS template. This template is available through `/Preprocessing/Calculate_DegreeOfUrbanisation/Gen_T`. It requires total built-up surface, residential surface and total population in grids and produces a grid with level 2 degrees of urbanisation as a result. Considerable effort has been put into the accurate reproduction of the results yielded by the GHSL scripts (see e.g. issues #45 and #97). After the final round of improvements, tests with Asia yielded 3694 false negative urban grid cells (0.6% of all urban grid cells), 3053 false positives (0.5% of urban grid cells). The remaining false negatives seem to be due to different smoothing outcomes. See maps below from close to Calcutta (Figures 1 and 2).

_Figure 1 Degurba results from gen_T template in GeoDMS, close to Calcutta_
![image](https://github.com/user-attachments/assets/28884778-60b2-4200-aded-645f3ddede4f)

_Figure 2 Results from GHSL Matlab scripts, close to Calcutta_
![image](https://github.com/user-attachments/assets/a54360d2-87d6-4678-baf5-d8946b34f53a)

