With the GeoDMS, the 2Burp project scripts, and a bunch of geographic source data, one can recalculate the global projections for built-up areas and population on a 1km Mollweide projection, and view and adjust the applied calculation rules and chosen parameters. Users can also update source data, such as population projections per UN member state.

### Installing components
[GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2). For information on how to install GeoDMS and load a configuration, look [here](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-0%2C-Install-GeoDMS-GUI-and-setup-a-configuration).

For cloning the 2Burp project scripts and other configuration files, type
```
git clone https://github.com/ObjectVision/2BURP.git
```
or download them in a .zip from [here](https://github.com/ObjectVision/2BURP/archive/refs/heads/main.zip).

The required geographic source data (link to sourcedrive to be added here)

### National projection data.
The 2Burp model can be used to disaggregate built-up area and population projections. It is set up so that projections per functional area (created in the [NetworkModel_World repo](https://github.com/ObjectVision/NetworkModel_World) ) are read in from a Comma Separated Values (CSV) file, which can be found in `/SourceData/Claims/Read_CSV`.

### Model Configuration
Several settings are available in the `/ModelParameters`, such as the study area. The model is usually run per continent, which can be chosen in the `StudyArea_manually` parameter.  

### How to run the model
1. First, choose your study area in the `ModelParameters`. If changed, reload the configuration (alt + r)
2. Generate pre-processed data in `/SourceData/MakeUnlinkedData`, first run b1 and b2, then reload, generate b3, reload, generate b4 and b5, and reload. 
3. Now you have all the necessary files. And the actual model can be run. Make sure the `ModelParameter/Use_TempTifFiles` is set to FALSE.
4. double-click on `/Analysis/Future/Indicators/Prep/Generate_All` to generate all model outcome files and write them to tiff files. This will generate population, built-up, and degree of urbanisation grid files for all decades.
5. When finished, if you want to analyse the different indicators, it would be efficient to set `ModelParameter/Use_TempTifFiles` to TRUE and reload. Now, the generated TIFF files are used instead of running the model again.
6. Now, a range of indicators can be assessed in the `/Analysis/Future/Indicators` container.

### Hardware requirements
- [GeoDMS 15.10.2](https://github.com/ObjectVision/GeoDMS/releases/tag/v15.10.2) and it's models run on Windows 10 or later versions.
- The 2Burp model, when used to project per continent, requires 128 GB on RAM memory. 
- To download and keep SourceData and store (intermediate) results, a HD or SSD with at least 1TB free space is required.
