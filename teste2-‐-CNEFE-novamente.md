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



