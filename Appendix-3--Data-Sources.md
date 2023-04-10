# Parcel data

- Parcel data for Greensboro, NC: http://gis.guilfordcountync.gov/FTP_Access/
- Parcel data for Guilford County (includes polygon and point): https://www.nconemap.gov/pages/parcels

## Description of data

We should use the point parcel data for Guilford County. The number of vehicles we should use for each parcel type (defined by "PARUSEDESC" and "PARUSEDSC2" ) is described in Sheet 2 in the spreadsheet saved here: https://www.dropbox.com/s/gngnnhuct2ibzgw/Parcel%20Definition%20to%20Number%20of%20Vehicles.xlsx?dl=0

## Importing shapefiles 
The shapefiles are most likely using the EPSG:2264 - NAD83 /North Carolina(ftUS) CRS.


# Vehicles Per Parcels Data
Estimating Number of Vehicles to Evacuate

**Notes**:

* Number of households in each census tract within the area of interest was found using data from the Census Bureau: https://data.census.gov/cedsci/table?q=Household%20and%20Family&g=0500000US37081.140000&tid=ACSDP5Y2018.DP02&hidePreview=false
* Census tracts are made up of 1 or more traffic analysis zones (TAZs). The area of interest was defined using TAZs. 
* In census tracts where less than all the TAZs are included in the area of interest, the number of households was scaled down linearly based on the land area of the included TAZs and the land area of the census tract.
* For census tracts with more than one TAZ included in the area of interest, the number of households in the census tract was distributed evenly between the TAZs.

**Assumptions**:
* Number of households is evenly distributed over a census tract. This assumption is due to limitation in the census data.
* Each household will use only 1 vehicle to evacuate. If you wanted to change this assumption, you could start with data regarding the number of households with a certain number of vehicles: https://data.census.gov/cedsci/table?q=vehicles&g=0400000US37_1600000US3728000&tid=ACSDT1Y2019.B25044&hidePreview=true


# Power Grid
Description https://www.nrel.gov/grid/smart-ds.html
Download https://egriddata.org/dataset/greensboro-synthetic-network


# TAZ data
Download https://www2.census.gov/geo/tiger/TIGER2010/TAZ/2010/ For North Carolina, the file is called  tl_2011_37_taz10.zip
