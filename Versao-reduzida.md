Versão enxuta dos desafios, com dados reduzidos. Os dados principais virão de Roraima e Boa Vista, conforme escala. Os demais serão coadjuvantes conforme o tipo de teste, por exemplo a Mancha requer dados de RS e SC, e os testes de endereço no estado requerem vizinhanças de RR, ou sejam AM e PA.

## CNEFE reduzido

```sh
cd tmp; mkdir IBGE; cd IBGE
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
  FROM dpvd24.t03dump_mancha_inund
  WHERE round(st_area(geom,true)/1000^2)>=1 AND st_geometrytype(geom)='ST_Polygon'
; -- 1439 rows.

select count(*), round(sum(st_area(geom,true))/1000^2) km2 from dpvd24.t05dump_mancha_inund_simples where st_isSimple(geom);
-- count | km2  
--  1439 | 7486
```
Vamos usar essa `dpvd24.t05dump_mancha_inund_simples` para tudo relativo à Mancha.

## SICAR simplificado
Pegar apenas RR, ou no maximo pegando também RS e SC. Se necessário restringir às geometrias bem comportadas.
