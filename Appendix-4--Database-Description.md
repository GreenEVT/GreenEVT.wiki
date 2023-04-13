# Summary
This page contains descriptions of what each table is, what they are for, what fields they contain and other relative information regarding the SQLite database. For some tables, only relevant fields are described.

# Tables
## buses
Buses table contains information about electrical buses (not public transport buses :) ), including position information, load information, as well as which TAZ or sumo edge it should correspond to when doing integrated simulation.

**ID** -
Bus ID. Unique identifier, of integer type.
Examples: `1`, `310`

**joint_count** -
(???) number of joints associated with this bus, of integer type.
Examples: `1`, `2`

**bus** -
The name of the bus. 
Examples: `udm106`, `udt1348lv`

**long** -
Longitude of the bus, of double type.
Examples: `-79.83902327`, `-79.95929036`

**lat** -
Latitude of the bus, of double type.
Examples: `-79.83902327`, `-79.95929036`

**feeder** -
Feeder names for this bus, of string type.
Examples: `uhs15_1247--udt20824`, `ihs4_1247--idt1592`

**substation** -
Substation name for this bus, of string type.
Examples: `uhs0_1247`, `uhs9_1247`

**Active\_Load** -
The active load on the bus, in kiloWatts, of double type.
Examples: `2.82003`, `0`

**Reactive\_Load** -
Th reactive load on the bus, in kiloWatts, of double type.
Examples: `0.569673678`, `0`

**taz*** -
The TAZ number associated with this bus, of integer type.
Examples: `16103001`, `10100001`

**sumo\_edge** -
The sumo edge id that this bus associate with, of string type.
Examples: `840612371#4`, `609395455#1-AddedOnRampEdge`

**type** - 
Type of this bus, of varchar type.
Examples: `industrial`, `urban`


## ev_estimates
Contains different predictions of EVs for each TAZ, used when generating scenarios.

**taz** -
The TAZ the estimate is for.
Example: `10200001`

**prediction** -
Name of the prediction scenario.
Examples: `base`, `medium`

**year** -
Which year the prediction is done for.
Example: `2024`

**fractionevs**
The predicted fraction of EVs for the specific TAZ, prediction scenario, and year.
Example: `0.0017`

## manual\_vehiclecount
This table is supplemental to the "Parcels" tables as it provides the manual counts of the number of vehicles in areas/districts where such data is not available. The table also has parcel information since it was used with the manual counting web interface. 

**ogc\_fid** -
The same id as in the parcel table 
Examples: `572`, `462`

**siteadd** -
Site address, of string type.
Examples: `405 S MENDENHALL ST`, `3711 OAKWOOD DR`

**parusedesc** -
Description of this parcel, of string type.
Examples: `APART`, `RESIDENTIAL`

**parusedesc2** -
Supplemental description of the parcel, of string type
Examples: `03-GARDENAPT`, `74-RETIRMNT ASST LIV`

**householdcount** -
Number of households at this parcel, of integer type.
Examples: `20`, `0`.
(???) Note: -1 or -2 indicate that data is unavailable.

**altpartno** - 
Not used.

**old_count** -
Used during the counting, not used anymore.

## parcels
Parcel data for the city. Note: Most of the fields are unused.

**ogc_fid** -
unique id of integer type.
Examples: `1`, `10`

**GEOMETRY** -
binary geometry data of the parcel, of BLOB type, data stored in the WKB format, can be read by shapely

**parusedesc** -
Description of this parcel, of varchar type.
Examples: `APART`, `RESIDENTIAL`

**parusedesc2** -
Supplemental description of the parcel, of varchar type
Examples: `03-GARDENAPT`, `74-RETIRMNT ASST LIV`

**taz** -
TAZ number that this parcel belongs to, of integer type.
Examples: `16103001`, `10701001`

**bus_id** -
Bus id that this parcel is attached to, of integer type.
Examples: `110727`, `123270`

**sumo_edge** -
sumo edge name that this parcel resides on, of string type.
Examples: `335607394#6`, `-340750647#1`

## scenarios
The different scenarios that have vehicles stored in the database.



## TAZ
Traffic Analysis Zones. Contains the geometry of the TAZ, population, location and other details. Many of the fields are not used in the platform.
### ogc_fid
ID number of the TAZ. Note this is not the name of TAZ. of integer type.
Examples: `0`, `1`.
### tazce10
The identification that is used for each TAZ, i.e., the name of the TAZ. 
Example: `10100001`
### GEOMETRY
Geometric shape of this TAZ, of BLOB type, can be interpreted with Shapely.
### Population
Population in this TAZ, of integer type.
Examples: `7682`, `256`


## Vehicles
The vehicles table serves as a centralized place to store all data related to vehicles. It's generated with scripts. 
### vehicle\_id
Unique id for the vehicle.
Examples: `1`, `1231`

### taz
TAZ that this vehicle initially belongs to, of integer type.
Exmaples:
### bus\_name
Bus that this vehicle initially belongs to (and charges at, if electric), of string type.
### ev\_threshold
Threshold value that users use to generate scenarios with different EV penetration rates. If value specified above this threshold, then this vehicle becomes electric. Of integer type. __TODO__: convert to float type?
Examples: `2`, `30`
### charging\_start
When does charging start for this vehicle, in minutes. of integer type.
Examples: `-480`, `0`
### charging\_end
When does charging end for this vehicle, in minutes. of integer type.
Examples: `0`, `480`
### departure
When does the vehicle depart, in minutes. of integer type.
Examples: `1`, `481`

## vehiclesperparcel
### id
ID for this entry, of integer type.
Examples: `1`, `10`
### parusedesc
Description of this parcel, of string type.
Examples: `APART`, `RESIDENTIAL`
### parusedesc2
Supplemental description of the parcel, of string type
Examples: `03-GARDENAPT`, `74-RETIRMNT ASST LIV`
### count
Vehicle count for this parcel, of integer type.
Examples: `1`, `14`
### description
Description for this parcel, of string type.
Examples: `Empty lots, zoned for apartments`, `Utility`
