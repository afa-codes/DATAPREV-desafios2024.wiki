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
Antes porém precisamos preparar a Mancha:

## Mancha reduzida
```
cd tmp; mkdir mancha_inund; cd mancha_inund
wget https://dl.digital-guard.org/0e4ce549a257  --verbose
unzip 0e4ce549a257
ogr2ogr -f "ESRI Shapefile" output.shp /tmp/mancha_inund/ADA_SPGG_03092024.kml
shp2pgsql -I -s 4674 /tmp/mancha_inund/output.shp dpvd24.t02raw_mancha_inund | psql postgres://postgres@localhost/dbtest
```

Aqui um problema, não deu o esperado,
```
SELECT gid, tipo_ada, round(st_area(geom,true)/1000^2) km2, st_geometrytype(geom) as geomtype, ST_NumGeometries(geom) as n_geoms
FROM dpvd24.t02raw_mancha_inund;
 gid |   tipo_ada    |  km2  |    geomtype     | n_geoms 
-----+---------------+-------+-----------------+---------
   1 | Autodeclarada |  1076 | ST_MultiPolygon |    7191
   2 | SPGG          | 15210 | ST_MultiPolygon |   21809
```
Em n_geoms diminuiu de 21814 para  21809.

Seguir passos de instalação do README, começando por step01.

Depois de rodar dá novamente diferença na Mancha: antes o resultado do step02 era "28431 rows" agora são "28101 rows" na Mancha.

Por fim, a simplificação da Mancha consiste em eleger apenas polígonos e apenas aqueles com área maior ou igual a 1km arredondado.
```sql
CREATE TABLE dpvd24.t05dump_mancha_inund_simples AS
  SELECT *
  FROM dpvd24.t03dump_mancha_inund
  WHERE round(st_area(geom,true)/1000^2)>=1 AND st_geometrytype(geom)='ST_Polygon'
;
```