Just a collection of SQL Queries that might be useful

Get the number of vehicles at each parcel

`SELECT * FROM 
(SELECT ogc_fid, parusedesc, parusedsc2 FROM parcels WHERE taz > 0) a
JOIN
(SELECT id, parusedesc, parusedesc2, count FROM vehiclesperparcel) b
ON a.parusedesc == b.parusedesc AND a.parusedsc2 == b.PARUSEDESC2`

Find types of parcels in the area of interest that doesn't have a vehicle count

`SELECT ogc_fid, parusedesc, parusedsc2, COUNT(*) FROM parcels WHERE taz > 0 AND NOT EXISTS (SELECT * FROM vehiclesperparcel 
WHERE vehiclesperparcel.PARUSEDESC == parcels.parusedesc AND vehiclesperparcel.PARUSEDESC2 == parcels.parusedsc2) GROUP BY parcels.parusedesc, parcels.parusedsc2`

Count the number of parcels with an unknown number of vehicles at each taz

`SELECT taz, COUNT(*) FROM 
(SELECT ogc_fid, parusedesc, parusedsc2, taz FROM parcels WHERE taz > 0) a
JOIN
(SELECT id, parusedesc, parusedesc2, count FROM vehiclesperparcel WHERE count=-1) b
ON a.parusedesc == b.parusedesc AND a.parusedsc2 == b.PARUSEDESC2
GROUP BY taz`

Compare the two different vehicle estimates 

`SELECT  taz, SUM(count), number_of_vehicles FROM 
(SELECT ogc_fid, parusedesc, parusedsc2, taz FROM parcels WHERE taz > 0) a
JOIN
(SELECT id, parusedesc, parusedesc2, count FROM vehiclesperparcel WHERE count>-1) b
ON a.parusedesc == b.parusedesc AND a.parusedsc2 == b.PARUSEDESC2
JOIN
(SELECT taz AS tz, number_of_vehicles FROM vehicle_data) c
ON a.taz = c.tz
GROUP BY taz
`

Get how parcels share the buses

`SELECT COUNT(*), parusedesc, bc FROM
(SELECT parusedesc, bus_id FROM parcels) a
JOIN
(SELECT COUNT(*) AS bc, bus_id FROM parcels WHERE bus_id > 0 GROUP BY bus_id) b
ON a.bus_id == b.bus_id 
GROUP BY parusedesc, bc`