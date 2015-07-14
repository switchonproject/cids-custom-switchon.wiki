### Import geometries from shape file
Import geometries from a .shp file with ogr2ogr into a temporary table. 

```Batchfile
ogr2ogr.exe -progress --config PG_USE_COPY YES -f PostgreSQL PG:"host=switchon.cismet.de port=5434 
dbname=switchon_dev password=password user=postgres" -lco DIM=2 E:/Download/EcrLak_sqlite/ECRINS_vs2_Lakes.shp 
ECRINS_vs2_Lakes -sql "select PK_UID from ECRINS_vs2_Lakes" -overwrite -lco OVERWRITE=YES -t_srs "EPSG:4326" -a_srs "EPSG:4326" -lco SCHEMA=import_tables -lco GEOMETRY_NAME=geom -lco FID=id -nln geosearch_import -gt 100 -nlt PROMOTE_TO_MULTI
 ```
