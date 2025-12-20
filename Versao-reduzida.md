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

... Dá pau com CNEFE precisa reduzir array ou fazer a função detectar se nao existe arquivo.
Também dá diferença, antes era "28431 rows" agora são "28101 rows" na Mancha.

```sql
select pg_stat_file('/foo', true);
DO $do$
DECLARE
 i text;
 fname text;
 ibge_files text DEFAULT '/tmp/IBGE/'; -- please CHANGE HERE to your path!!
BEGIN
   FOREACH i IN ARRAY '{11_RO,12_AC,13_AM,14_RR,15_PA,16_AP,17_TO,21_MA,22_PI,23_CE,24_RN,25_PB,26_PE,27_AL,28_SE,29_BA,31_MG,32_ES,33_RJ,35_SP,41_PR,42_SC,43_RS,50_MS,51_MT,52_GO,53_DF}'::text[] LOOP
      -- raise notice ' Try %:', i;
      fname := ibge_files|| i ||'.csv';
      IF pg_stat_file(fname, true)::text > '' THEN
        CALL dpvd24.ins_on_t01filt(fname);
        COMMIT;
      ELSE
         raise notice ' File Not Found: %', fname;
      END IF;
   END LOOP;
END
$do$;
```