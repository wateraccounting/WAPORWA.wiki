# Data
## Input Data
| Variable Name|Shortname|Timestep| DataType  |
| ------------- |:-------------:|:-------------:| -----:|
| Precipitation      | p | monthly| netCDF |
| Actual Evapotranspiration      | et|monthly| netCDF |
| Interception| i |   monthly| netCDF |
| Number of Rainy Days| nRD | monthly | netCDF |
| Reference Evapotranspiration| ret| monthly | netCDF |
| WaPOR Land Cover Classification | lcc| yearly| netCDF |
| WA+ Landuse Categories| luwa | yearly | netCDF |
| Saturated Water Content| thetasat | static| netCDF |

## Look-up tables
Root depth look-up table (Tang et al., 2016) 

| WaPOR Land Cover Class |Root depth (mm)|
| -------------:|-----:|
| Shrubland| p |
| Grassland| |
| Cropland, rainfed| i |  
| Cropland, irrigated or under water management| nRD |
| Cropland, fallow| ret|
| Built-up| lcc| 
| Bare/sparse vegetation| luwa | 
| Permanent snow/ice| thetasat |
| Water bodies| thetasat |
| Temporary water bodies| thetasat |
| Temporary water bodies| thetasat |
| Temporary water bodies| thetasat |
| Temporary water bodies| thetasat |
## Intermediate variables
| Variable Name|Shortname|Timestep| DataType  |
| ------------- |:-------------:|:-------------:| -----:|
| Surface Runoff      | etrain | monthly| netCDF |
| Incremental Surface Runoff| etincr |monthly| netCDF |
| Percolation| etincr |monthly| netCDF |
| Incremental Percolation| etincr |monthly| netCDF |
| Soil moisture storage| sm |monthly| netCDF |

## Output Data
| Variable Name|Shortname|Timestep| DataType  |
| ------------- |:-------------:|:-------------:| -----:|
| Rainfall ET      | etrain | monthly| netCDF |
| Incremental ET | etincr |monthly| netCDF |

# Methodology

# Reference
Yang, Y., Donohue, R.J., McVicar, T.R., 2016. Global estimation of effective plant rooting depth: Implications for hydrological modeling. Water Resour. Res. 52, 8260–8276. https://doi.org/10.1002/2016WR019392