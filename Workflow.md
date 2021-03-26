#### Workflow and notebooks
![](https://surfdrive.surf.nl/files/index.php/s/Iltin5kuOJ1ofCB/download?path=%2F&files=2_workflow.png)

**Example notebooks**: 
[Sample Case Study - Litani River Basin](./notebooks/)

#### 1. Pre-processing modules

[**:notebook: Notebook** Collect and Prepare data](./notebooks/0_Collect_Prepare_data.ipynb)

- Create Landuse categories reclassification maps from WaPOR Landcover maps and other global maps
- Create Rootdepth map from WaPOR Landcover map and lookup table
- Calculate monthly number of rainy days from daily precipitation layers
- Calculate monthly data layers from dekadal ones

[**:notebook: Notebook** Create input netCDF files](./notebooks/1_Create_NetCDF.ipynb)

#### 2. Monthly Pixel-based Soil Moisture Balance module 
![](https://surfdrive.surf.nl/files/index.php/s/Iltin5kuOJ1ofCB/download?path=%2F&files=3_pixelbased.png)

[**:notebook: Notebook** Run model](./notebooks/3_RunSMBalance.ipynb)

[**See Model Documentation**](https://github.com/trngbich/WAPORWA/wiki/Monthly-Pixel-based-Soil-Moisture-Balance)

#### 3. Basin fluxes calculation module

[**:notebook: Notebook** Calculate Basin Total Water Storage Change from GRACE](./notebooks/2_GRACE_dS.ipynb)

[**:notebook: Notebook** Calculate Sheet 1 fluxes](./notebooks/4_calc_Sheet1_fluxes.ipynb)