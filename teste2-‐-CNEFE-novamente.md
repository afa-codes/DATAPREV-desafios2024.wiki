todo o processo, do zero:

```sh
mkdir /tmp/sdc1 # /tmp/IBGE
cd /tmp/sdc1
wget -O ibge-daff5251f48d.zip https://dl.digital-guard.org/daff5251f48d
unzip ibge-daff5251f48d.zip
for file in *_*.zip; do unzip "$file"; done
ls /tmp/sdc1/*.csv
```

Usando o material de `/tmp/sdc1/*.csv` no script original de https://github.com/afa-codes/DATAPREV-desafios2024/blob/main/src/step02-ingest.sql . Usar por exemplo `psql -U postgres br_grid`.

```sql
DO $do$
DECLARE
 i text;
 fname text;
 ibge_files text DEFAULT '/tmp/sdc1/'; -- please CHANGE HERE to your path!!
BEGIN
   FOREACH i IN ARRAY '{11_RO,12_AC,13_AM,14_RR,15_PA,16_AP,17_TO,21_MA,22_PI,23_CE,24_RN,25_PB,26_PE,27_AL,28_SE,29_BA,31_MG,32_ES,33_RJ,35_SP,41_PR,42_SC,43_RS,50_MS,51_MT,52_GO,53_DF}'::text[] LOOP
      -- raise notice ' Try %:', i;
      fname := ibge_files|| i ||'.csv';
      IF pg_stat_file(fname, true)::text > '' THEN
        CALL dpvd24.ins_on_t01filt(fname); -- insert into dpvd24.t01filt_ibge_cnefe2022_point
        COMMIT;
      ELSE
         raise notice ' File Not Found: %', fname;
      END IF;
   END LOOP;
END
$do$;  -- demora algumas horas no disco lento.

SELECT count(*) n, count(distinct cod_unico_endereco) n_unic from dpvd24.t01filt_ibge_cnefe2022_point;
-- 106814877 | 106814877

CREATE MATERIALIZED VIEW grid_bronze.cnefe2022_point AS 
  SELECT fwa_br.encode(geom,36) as gid,  -- side 4 m
         array_agg(cod_unico_endereco) as coduniqs
  FROM dpvd24.t01filt_ibge_cnefe2022_point
  GROUP BY 1
  ORDER BY 1
; -- 83922381 rows = 79% de 106814877.
CREATE UNIQUE INDEX cnefe2022_point_idx1 ON grid_bronze.cnefe2022_point (gid)
;

create schema grid_silver;
CREATE MATERIALIZED VIEW grid_silver.cnefe2022_in_mancha AS
 SELECT p.gid
 FROM grid_bronze.cnefe2022_point p
 INNER JOIN grid_bronze.mancha_inund_cover m
 ON p.gid BETWEEN m.gid AND fwa_br.hbig_to_max(m.gid)
; -- 487097
-- falta testar com mancha quadtree.
```

Comparar performance de "pontos na mancha" usando versão ST_SimplifyPreserveTopology(geom,100) para reduzir pontos da mancha.

criar e comparar performance de ponto no municipio fixado por quadtree.

## Perfil e filtros

O dado bruto do CNEFE vem da nossa fonte no "desafio DATAPREV", 
<pre>
          Partitioned table "dpvd24.t01filt_ibge_cnefe2022_point"
       Column       |         Type         | Collation | Nullable | Default 
--------------------+----------------------+-----------+----------+---------
 cod_unico_endereco | bigint               |           | not null | 
 cod_municipio      | integer              |           | not null | 
 cod_uf_part        | smallint             |           | not null | 
 geom               | geometry(Point,4326) |           | not null | 
Partition key: LIST (cod_uf_part)
Indexes:
    "t01filt_idx1" gist (cod_uf_part, geom)
Number of partitions: 3 (Use \d+ to list them.)
</pre>
```sql
select count(*) n, count(distinct cod_unico_endereco) n_cod_uniq from dpvd24.t01filt_ibge_cnefe2022_point;
-- n = n_cod_uniq = 106814877

create materialized view grid_bronze.vw01ghs_t01filt_ibge_cnefe2022 as
  select ST_GeoHash(geom,9) as ghs9,
         array_agg(distinct cod_unico_endereco) cods,
         count(*)::int n_dups
  from dpvd24.t01filt_ibge_cnefe2022_point
  group by 1
  order by 1
;  -- 82256400 rows. Comparando: em 106814877 são 77%.

select *, round(100.0*n_dups/n_pts,1)||'%' as perc from (select cardinality(cods) as n_cods, count(*) n_pts, sum(n_dups) as n_dups
from grid_bronze.vw01ghs_t01filt_ibge_cnefe2022
group by 1 order by 1) t;
```
O filtro de pontos unicos por Geohash9  mostra que 23% dos endereços batizados com <code>cod_unico_endereco</code>, na prática, não são únicos.

n_cods |  n_pts   |  n_dups  |  perc 
-------|----------|----------|-------
1 | 72452774 | 72452774 | 100.0%
2 |  7252992 | 14505984 | 50.0%
3 |  1256537 |  3769611 | 33.3%
4 |   424020 |  1696080 | 25.0%
5 |   155740 |   778700 | 20.0%
6 |   127988 |   767928 | 16.7%
7 |    57599 |   403193 | 14.3%
8 |    77802 |   622416 | 12.5%
9 |    34411 |   309699 | 11.1%
10 |    28781 |   287810 | 10.0%
11 |    17759 |   195349 | 9.1%
12 |    42954 |   515448 | 8.3%
13 |    13054 |   169702 | 7.7%
14 |    14902 |   208628 | 7.1%
15 |    14609 |   219135 | 6.7%
16 |    77502 |  1240032 | 6.3%
17 |     8379 |   142443 | 5.9%
18 |    11297 |   203346 | 5.6%
19 |     6555 |   124545 | 5.3%
20 |    32063 |   641260 | 5.0%
...
1001 |        1 |     1001 | 0.1%
1009 |        1 |     1009 | 0.1%
1204 |        1 |     1204 | 0.1%



