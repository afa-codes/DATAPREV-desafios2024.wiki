Versão enxuta dos desafios, com dados reduzidos. Os dados principais virão de Roraima e Boa Vista, conforme escala. Os demais serão coadjuvantes conforme o tipo de teste, por exemplo a Mancha requer dados de RS e SC, e os testes de endereço no estado requerem vizinhanças de RR, ou sejam AM e PA.

## CNEFE reduzido

```sh
mkdir /tmp/IBGE; cd /tmp/IBGE
wget --verbose https://dl.digital-guard.org/daff5251f48d
unzip daff5251f48d
unzip 13_AM.*; unzip 14_RR.*; unzip 15_PA.*; unzip 42_SC.*; unzip 43_RS.*
ls *.csv | wc -l  # if 5 ok! can remove zips
wc -l *.csv | awk '{a=a+ $1-1;} END {print a;}' # must be 32937086! (~33 milhões)
rm *.zip
echo "ok, pasta IBGE preparada para step02-ingest.sql"
```
Antes porém de rodar os steps, precisamos preparar a Mancha.

## Mancha reduzida

Preparo revisado:
```
cd tmp; mkdir mancha_inund; cd mancha_inund
wget https://dl.digital-guard.org/0e4ce549a257  --verbose
unzip 0e4ce549a257
ogr2ogr -f "ESRI Shapefile" output.shp /tmp/mancha_inund/ADA_SPGG_03092024.kml
shp2pgsql -I -s 4674 /tmp/mancha_inund/output.shp dpvd24.t02raw_mancha_inund | psql postgres://postgres@localhost/dbtest
```
Como software ogr novo, pode não dar o valor esperado:
```
SELECT gid, tipo_ada, round(st_area(geom,true)/1000^2) km2, st_geometrytype(geom) as geomtype, ST_NumGeometries(geom) as n_geoms
FROM dpvd24.t02raw_mancha_inund;
 gid |   tipo_ada    |  km2  |    geomtype     | n_geoms 
-----+---------------+-------+-----------------+---------
   1 | Autodeclarada |  1076 | ST_MultiPolygon |    7191
   2 | SPGG          | 15210 | ST_MultiPolygon |   21809
```
Em n_geoms diminuiu de 21814 para  21809.

## Instalação com steps01 e 02

Seguir passos de instalação do README, começando por step01.

Depois de rodar, conferir a versão simplificada do CNEFE: `select count(*) from dpvd24.t01filt_ibge_cnefe2022_point` resulta em 15641463 rows.

Quanto à Mancha, dá novamente diferença: antes o resultado do step02 era "28431 rows" agora são "28101 rows".

Por fim, a simplificação da Mancha consiste em eleger apenas polígonos e apenas aqueles com área maior ou igual a 1km arredondado.
```sql
CREATE TABLE dpvd24.t05dump_mancha_inund_simples AS
  SELECT *
  FROM (
    SELECT gid, i,  tipo_ada, ST_BuildArea(geom) as geom
    FROM dpvd24.t03dump_mancha_inund
  ) t WHERE st_area(geom,true)>=500^2 AND st_geometrytype(geom)='ST_Polygon'
; -- 2528 rows.

select count(*), round(sum(st_area(geom,true))/1000^2) km2 from dpvd24.t05dump_mancha_inund_simples where st_isSimple(geom);
-- count | km2  
--  2528 | 15544
```
Vamos usar essa `dpvd24.t05dump_mancha_inund_simples` para tudo relativo à Mancha.

## SICAR simplificado
Pegar apenas RR, ou no maximo pegando também RS e SC. Se necessário restringir às geometrias bem comportadas.
```sh
mkdir /tmp/SICAR/; cd /tmp/SICAR/
wget https://dl.digital-guard.org/ea1f5678e59f
unzip ea1f5678e59f  # AREA_IMOVEL_1.*
rm ea1f5678e59f
shp2pgsql -I -s 4674 /tmp/SICAR/AREA_IMOVEL_1.shp dpvd24.t07raw_sicar | psql postgres://postgres@localhost/dbtest  -q
```
Só tem RS por hora. Falta trazer RR. Para simplificar geometria, ideal usar st_simplify_topo, e st_transform(albers)... Por hpra
```sql
create table dpvd24.t08simp_sicar as
  SELECT gid, cod_imovel, municipio, cod_estado, dat_atuali,
         ST_BuildArea(geom) as geom -- força ST_Polygon, estava em Multipopy
  FROM dpvd24.t07raw_sicar
  WHERE st_area(geom,true)>100 AND st_isSimple(geom) and ST_NumGeometries(geom)=1
; -- 647275 de 647415 rows
```

## Outras alterações 
... continuando ..  revisar 
```sql
-------------------------

INSERT into spatial_ref_sys (srid, auth_name, auth_srid, proj4text, srtext) VALUES (
 10857, 'EPSG:10857', 10857, '+proj=aea +lat_0=-12 +lon_0=-54 +lat_1=-2 +lat_2=-22 +x_0=5000000 +y_0=10000000 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs +type=crs', NULL
 ) ON CONFLICT DO NOTHING;
------
DROP TABLE IF EXISTS dpvd24.t09filt_ibge_cnefe2022_point_ghs CASCADE
;
CREATE TABLE dpvd24.t09filt_ibge_cnefe2022_point_ghs (
  gid_ghs9 text NOT NULL PRIMARY KEY,
  n_enderecos smallint NOT NULL,
  cod_unico_endereco_list bigint[] NOT NULL,
  cod_municipio_list int[] NOT NULL
) PARTITION BY RANGE (gid_ghs9)
;
CREATE TABLE dpvd24_partitions.t09_p0 PARTITION OF dpvd24.t09filt_ibge_cnefe2022_point_ghs
  FOR VALUES FROM ('0')   TO ('6fzzzzzzzz');
CREATE TABLE dpvd24_partitions.t09_p1 PARTITION OF dpvd24.t09filt_ibge_cnefe2022_point_ghs
  FOR VALUES FROM ('6fzzzzzzzz')   TO ('zzzzzzzzzz');
  -- ou de 0 a 6fzzzzzzz, 6fzzzzzzz ou 6g a 6wzzzzzzz, 6x a zzzzzzzzz

INSERT INTO dpvd24.t09filt_ibge_cnefe2022_point_ghs
 SELECT ST_GeoHash(geom,9) as gid_ghs9, count(*) n_enderecos, 
       -- VIEW for Albers st_transform(ST_PointFromGeoHash(geom),10857)
       array_agg(cod_unico_endereco) as cod_unico_endereco_list,
       -- array_agg(cod_municipio) as cod_municipio_list 
       array_agg(DISTINCT cod_municipio) as cod_municipio_list 
 FROM dpvd24.t01filt_ibge_cnefe2022_point
 GROUP BY 1
  -- ORDER BY 1
; -- 12335413 rows (12 milhões)
-----------------
```