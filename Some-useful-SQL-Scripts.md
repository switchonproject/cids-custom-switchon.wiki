### Find resources by bbox without search geometry
```SQL
SELECT count(distinct r.id) FROM resource r 
INNER JOIN geom g ON r.spatialcoverage = g.id 
AND g.geo_field && st_GeomFromEWKT('SRID=4326;POLYGON ((-9.194288369255645 54.72093488558994, -9.194288369255645 35.72093488558994, 13.805711630744355 35.72093488558994, 13.805711630744355 54.72093488558994, -9.194288369255645 54.72093488558994))') 
AND st_intersects(st_GeomFromEWKT('SRID=4326;POLYGON ((-9.194288369255645 54.72093488558994, -9.194288369255645 35.72093488558994, 13.805711630744355 35.72093488558994, 13.805711630744355 54.72093488558994, -9.194288369255645 54.72093488558994))'), geo_field) 
WHERE r.id IS NOT NUL
```

### Find resources by bbox with search geometry
Spatial search using the `geom_search` table
```SQL
SELECT  count  (distinct resource.id) FROM resource
INNER JOIN geom_search ON resource.id = geom_search.resource
AND geom_search.geo_field && st_GeomFromEWKT('SRID=4326;POLYGON ((-9.194288369255645 54.72093488558994, -9.194288369255645 35.72093488558994, 13.805711630744355 35.72093488558994, 13.805711630744355 54.72093488558994, -9.194288369255645 54.72093488558994))') 
AND st_intersects(st_GeomFromEWKT('SRID=4326;POLYGON ((-9.194288369255645 54.72093488558994, -9.194288369255645 35.72093488558994, 13.805711630744355 35.72093488558994, 13.805711630744355 54.72093488558994, -9.194288369255645 54.72093488558994))'), geom_search.geo_field) 
WHERE resource.id IS NOT NULL
```

### Find resources by bbox with search geometry (deprecated)
Spatial search using the `jt_resource_geom` table
```SQL
SELECT  count  (distinct r.id) FROM resource r 
INNER JOIN jt_resource_geom gr ON r.id = gr.resource 
INNER JOIN geom g ON gr.geom = g.id
AND g.geo_field && st_GeomFromEWKT('SRID=4326;POLYGON ((-9.194288369255645 54.72093488558994, -9.194288369255645 35.72093488558994, 13.805711630744355 35.72093488558994, 13.805711630744355 54.72093488558994, -9.194288369255645 54.72093488558994))') 
AND st_intersects(st_GeomFromEWKT('SRID=4326;POLYGON ((-9.194288369255645 54.72093488558994, -9.194288369255645 35.72093488558994, 13.805711630744355 35.72093488558994, 13.805711630744355 54.72093488558994, -9.194288369255645 54.72093488558994))'), geo_field) 
WHERE r.id IS NOT NULL
```

### Find unrelated geometries
Find geometries, that are not directly connected to resources (but that could be used in `jt_resource_geom` for geo search).
```SQL
SELECT count(geom.id)
FROM geom
WHERE geom.id NOT IN
    (SELECT spatialcoverage
     FROM resource)
```

### Insert imported geometries
Insert geometries 
[imported from a .shp file](https://github.com/switchonproject/cids-custom-switchon/wiki/Some-useful-Scripts#import-geometries-from-shape-file) from a temporary import table into the common `geom_search` table.
```SQL
INSERT INTO public.geom_search(resource, geo_field)
SELECT 4711,
       geom
FROM import_tables.geosearch_import;
```

### Insert imported geometries (deprecated)
Insert geometries 
[imported from a .shp file](https://github.com/switchonproject/cids-custom-switchon/wiki/Some-useful-Scripts#import-geometries-from-shape-file) from a temporary import table into the common `geom` table and create an entry in the `jt_resource_geom` table to allow for geo search for the respective resource (resource with id `4711` in the example below).

```SQL
WITH insert_geom AS
  (INSERT INTO public.geom(geo_field) SELECT geom
   FROM import_tables.geosearch_import RETURNING id)
INSERT INTO public.jt_resource_geom(resource, geom)
SELECT 4711,
       id
FROM insert_geom;
```

### Fill geom_searc with MultiPolygon resources
```SQL
INSERT INTO public.geom_search(resource, geo_field)
SELECT DISTINCT resource.id,
                geo_field
FROM resource
JOIN geom ON resource.spatialcoverage = geom.id
WHERE
    (SELECT ST_GeometryType(geo_field) IN ('ST_MultiPoint',
                                           'ST_MultiPolygon',
                                           'ST_Point'))
  OR (
        (SELECT ST_GeometryType(geo_field) = 'ST_Polygon')
      AND
        (SELECT ST_Area(geo_field) < 100));
```

### Find MultiPoint Resources

```SQL
SELECT name, description,
  (SELECT ST_GeometryType(geo_field)) AS mp
FROM resource
JOIN geom ON resource.spatialcoverage = geom.id
WHERE
    (SELECT ST_GeometryType(geo_field) = 'ST_MultiPoint')
ORDER BY resource.name;
```

### Fill t_resource_geom

```SQL
INSERT INTO public.jt_resource_geom(resource, geom)
SELECT resource.id,
       geom.id
FROM resource,
     geom
WHERE resource.spatialcoverage = geom.id
```

### Find used tags of a specific tag group
```SQL
SELECT DISTINCT tag.name
FROM tag
INNER JOIN jt_resource_tag ON jt_resource_tag.tagid = tag.id
WHERE taggroup IN
    (SELECT id
     FROM taggroup
     WHERE name ILIKE '%cuahsi%')
ORDER BY tag.name
```


### Find duplicate tags of a specific tag group
```SQL
SELECT tag.name,
    COUNT(tag.name) AS NumOccurrences
FROM tag
LEFT JOIN taggroup ON tag.taggroup = taggroup.id
WHERE taggroup.name = 'keywords - open'
GROUP BY 
    tag.name
HAVING ( COUNT(tag.name) > 1 )
ORDER BY tag.name;
```

### Find duplicate organisations
```SQL
SELECT DISTINCT n1.* FROM contact n1
inner join contact n2 on n2.organisation=n1.organisation
where n1.id <> n2.id
ORDER BY n1.organisation
```
### Import CUAHSI Tabluar Ontology

Import the CUAHSI Tabluar Ontology into new CUAHSI keyword list and skip duplicate keywords:

See https://github.com/switchonproject/cids-custom-switchon-server/blob/dev/src/model/scripts/import_import_cuashi_ontology.sql

### List all keywords

Get a list of all keywords in the Meta-Data Repository

```SQL
select name from tag 
where taggroup in 
(select id from taggroup where name ilike '%keyword%') 
group by tag.name order by tag.name
```
