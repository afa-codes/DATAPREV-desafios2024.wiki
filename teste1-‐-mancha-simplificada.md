Revisando todo o processo do zero:
```sh
/tmp/mancha_inund
ogr2ogr -f "ESRI Shapefile" \
  -overwrite \
  -t_srs EPSG:4674 \
  -dim XY \
  /tmp/mancha_inund/ADA_SPGG_03092024.shp \
  /tmp/mancha_inund/ADA_SPGG_03092024.kml

shp2pgsql -I -s 4674 /tmp/mancha_inund/ADA_SPGG_03092024.shp tmp_t02raw_mancha_inund | psql -U postgres br_grid
```

em sql temos:
```sql
create table optim.t02raw_mancha_inund as select gid, id, name, descriptio , timestamp, tipo_ada, ST_Transform(geom,4326) geom from public.tmp_t02raw_mancha_inund;

drop table public.tmp_t02raw_mancha_inund;

create table optim.t02raw_mancha_inund_srid10857 as select gid, id, name, descriptio , timestamp, tipo_ada, ST_Transform(geom,10857) geom from optim.t02raw_mancha_inund;

drop TABLE grid_bronze.mancha_inund_cover;

CREATE TABLE grid_bronze.mancha_inund_cover (
  gid bigint PRIMARY KEY NOT NULL,
  is_border boolean NOT NULL default false,
  geom geometry  -- celula
);

---
DELETE FROM grid_bronze.mancha_inund_cover;

INSERT INTO grid_bronze.mancha_inund_cover
 WITH partes AS MATERIALIZED (
    SELECT ST_Subdivide(m.geom, 256) AS geom
    FROM optim.t02raw_mancha_inund_srid10857 m
 )
 SELECT DISTINCT g.gid, false, fwa_br.decode(g.gid)
 FROM partes m
 JOIN grid_bronze.scigrid_base_vw01extra g
   ON ST_Intersects(m.geom, g.geom_pt)
 WHERE g.level = 22
; -- 62171 rows


INSERT INTO grid_bronze.mancha_inund_cover
 WITH pontos AS MATERIALIZED (
    SELECT DISTINCT fwa_br.encode_equalarea((ST_DumpPoints(geom)).geom,28) AS gid
    FROM optim.t02raw_mancha_inund_srid10857
 )
 SELECT gid, true, fwa_br.decode(gid) as geom
 FROM pontos
ON CONFLICT (gid)
DO NOTHING
; -- 61609

select round(sum(st_area(geom))) as area_tot FROM optim.t02raw_mancha_inund_srid10857;
select count(*), sum (fwa_br.hbig_to_area(gid)) as tot_area  from grid_bronze.mancha_inund_cover;
-- select 19797135360.0/16286329804 = 1.22 , portanto razoável para uma visão didática da mancha.
```

Para comparar a performance com pontos do cnefe, poligonos de municipio (atingidos), etc. basta criar um poligiono para a versão vetorial.
```sql
create table optim.t03raw_mancha_inund_didatica_srid10857 as
 select ST_UNION( fwa_br.decode(gid) ) as geom
 from grid_bronze.mancha_inund_cover  ;

SELECT  COUNT(sub.geom) AS total_pontos
FROM optim.t03raw_mancha_inund_didatica_srid10857 t
LEFT JOIN LATERAL ST_DumpPoints(t.geom) sub ON true;
-- 1216724  contra 916512 celulas, elas representam ~70%.
```
