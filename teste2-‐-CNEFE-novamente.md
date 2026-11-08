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
-- estrutura nova
CREATE TABLE dpvd24.t01filt_ibge_cnefe2022_point (
 COD_UNICO_ENDERECO  bigint NOT NULL, -- PRIMARY KEY,
 COD_MUNICIPIO int NOT NULL,
 COD_UF_part smallint NOT NULL, -- obrigatório no SELECT WHERE
 cep int,
 n_originais smallint NOT NULL,
 geom geometry(Point, 4326) NOT NULL
) PARTITION BY LIST (COD_UF_part)
;
--CREATE INDEX t01filt_idx1 ON dpvd24.t01filt_ibge_cnefe2022_point USING GIST (COD_UF_part,geom);

SELECT dynamic_execute( format(
    'CREATE TABLE IF NOT EXISTS dpvd24_partitions.t01_p%s PARTITION OF dpvd24.t01filt_ibge_cnefe2022_point FOR VALUES IN (%1$s); ', p
  ) )
FROM (
  select DISTINCT dpvd24.partitioner_of_t01(uf) p from unnest('{11,12,13,14,15,16,17,21,22,23,24,25,26,27,28,29,31,32,33,35,41,42,43,50,51,52,53}'::int[]) t0(uf)
) t1
;
CREATE PROCEDURE dpvd24.ins_on_t01filt(p_filename text)
LANGUAGE SQL AS $p$
 SELECT dynamic_execute(
   format('ALTER FOREIGN TABLE dpvd24.f01_ibge_cnefe2022_get OPTIONS (SET filename %L)', $1 )
 );
 INSERT INTO dpvd24.t01filt_ibge_cnefe2022_point
  SELECT COD_UNICO_ENDERECO::bigint,
         MAX( COD_MUNICIPIO::int ), -- or FIRST as https://dba.stackexchange.com/q/63661/90651
         MAX( dpvd24.partitioner_of_t01(COD_MUNICIPIO::int) ), -- smallint
         MAX( cep::int ), -- comprovadamente 1 por grupo,
         COUNT(*)::smallint AS n_originais,
         MAX( ST_Point(LONGITUDE::float, LATITUDE::float, 4326) )         
  FROM (select *, substring(COD_MUNICIPIO,1,2) as ufcod from dpvd24.f01_ibge_cnefe2022_get) t
  GROUP BY 1
 ON CONFLICT DO NOTHING
 ;
$p$;
-----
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
```

### Funil dos endereços georreferenciados
Abaixo a definição de `dpvd24_cnefe2022_point`, que descarta endereços inconsistentes por sua duplicidade posicional. A identificação posicional por `gid`  garante a unicidade, e na tabela os identificadores `cod_unico_endereco` são reunidos.

```sql
CREATE MATERIALIZED VIEW grid_bronze.dpvd24_cnefe2022_point AS 
  SELECT fwa_br.encode(geom,40) as gid,  -- side L36=4m, L40=1m
         array_agg( DISTINCT cod_unico_endereco ) as coduniqs,
         array_agg( DISTINCT cep ) as ceps
         --,count(*)::smallint n_dups -- cardinality(coduniqs)=n_dups !!
  FROM dpvd24.t01filt_ibge_cnefe2022_point
  GROUP BY 1
  ORDER BY 1
; -- 89713517 rows. Comparando: em 106814877 são 84%
CREATE UNIQUE INDEX dpvd24_cnefe2022_point_idx1 ON grid_bronze.dpvd24_cnefe2022_point (gid)
;
------
select   sum(n) as n -- n=4162916
from (
  select cardinality(coduniqs) card, count(*) n
  from grid_bronze.dpvd24_cnefe2022_point group by 1 order by 2 desc, 1
) t where card>1;
-----
select case when card>10 then round(10+log(card)/log(2)) else card end as card_sqrt,
       sum(n) as n
from (
  select cardinality(coduniqs) card, count(*) n
  from grid_bronze.dpvd24_cnefe2022_point group by 1 order by 2 desc, 1
) t group by 1 order by 1;
```
```
cardinality|    n     
-----------|---------
         1 | 85550601
card>1:
         2 |  2684327
         3 |   477827
         4 |   248215
         5 |    90807
         6 |   107180
         7 |    42185
         8 |    73708
         9 |    28899
        10 |    25903
log2:
        13 |    15489
        14 |   234379
        15 |    81896
        16 |    37339
        17 |    11914
        18 |     2580
        19 |      263
        20 |        5
```
A soma de n é 4162916 (\~5%) em `card>1`;  em `card=1` temos n=85550601 (\~95%), onde 100% é 89713517=85550601+4162916, o total de linhas na tabela. Portanto **95% dos endereços do CNEFE é válido**, com posições distintas; e **5% com posições duplicadas**, a verificar.

As duplicações poderiam ser domicílios (complementos do mesmo endereço), mas por haver duplicidade de CEPs, outras hipóteses precisam ser verificadas: 
```
select cardinality(ceps) n_ceps, count(*) n_rows from grid_bronze.dpvd24_cnefe2022_point group by 1 order by 1;
 n_ceps |  n_rows  
--------+----------
      1 | 89674279
n_ceps>1:
      2 |    38271
      3 |      752
      4 |      146
      5 |       48
      6 |        6
      7 |        5
    ...
     15 |        1
     16 |        1
     tot:    39238
```
A quantidade 39238 é 0,04%  do total (89674279+39238=89713517), irrisória. 

### Contagem de CEPs desconhecidos no CNEFE

... grid_bronze.dpvd24_cnefe2022_point ...

```
select count(*) n_cep from cep_tipologia; -- 1605136
select count(*) n_cnefe from  grid_bronze.dpvd24_cnefe2022_point; -- 89713517

select count(*) n_fora_do_cnefe
from cep_tipologia c left join grid_bronze.dpvd24_cnefe2022_point p
on p.ceps[1]=cep::int
--where p.gid is null ;   -- 681049 no DNE mas nao no CNEFE
--where c.cep5 is null ;  -- zero no CNEFE mas nao no DNE


select count(*) n_fora_do_dne
from cep_tipologia c right join grid_bronze.dpvd24_cnefe2022_point p
on p.ceps[1]=cep::int
where c.cep5 is null;
 n_fora_do_dne 
---------------
       6557137

select p.ceps[1]
from cep_tipologia c right join grid_bronze.dpvd24_cnefe2022_point p
on p.ceps[1]=cep::int
where c.cep5 is null
limit 2;

select count(*) n_iguais
from cep_tipologia c inner join grid_bronze.dpvd24_cnefe2022_point p
on p.ceps[1]=cep::int
; -- n_iguais=83156380
```

### endereços na mancha
```sql
create schema grid_silver;
CREATE MATERIALIZED VIEW grid_silver.cnefe2022_in_mancha AS
 SELECT p.gid
 FROM grid_bronze.dpvd24_cnefe2022_point p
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

create materialized view tmp_lixo1 as
  select ST_GeoHash(geom,9) as ghs9,
         array_agg(distinct cod_unico_endereco) cods,
         count(*)::int n_dups
  from dpvd24.t01filt_ibge_cnefe2022_point
  group by 1
  order by 1
;  -- 82256400 rows. Comparando: em 106814877 são 77%.

select *, round(100.0*n_pts/n_dups,1)||'%' as perc from (select cardinality(cods) as n_cods, count(*) n_pts, sum(n_dups) as n_dups
from tmp_lixo1
group by 1 order by 1) t;
```
O filtro de pontos únicos por Geohash9  mostra que 23% dos endereços batizados com <code>cod_unico_endereco</code>, na prática, não são únicos. Todos com `n_cods>1` são posicionalmente duplicado. O Geohash9 faz um "snap to grid" com resolução da ordem de 5 metros, e a incerteza no posicionamento GPS das coletas de porta de endereço CNEFE apresentam média mínima 10 metros de diâmetro.

n_cods |  n_pts   |  n_dups  |  perc pts/dups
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

Repetindo o mesmo processo para `ST_GeoHash(geom,10)`, da ordem de 1 metro, temos, naturalmente, um numero maior de pontos (89899299 em 106814877 são **84,2%**), mas o mesmo perfil percentual é praticamente o mesmo:

n_cods |  n_pts   |  n_dups  |  perc pts/dups
-------|----------|----------|-------
1 | 85892323 | 85892323 | 100.0%
2 |  2544322 |  5088644 | 50.0%
3 |   466263 |  1398789 | 33.3%
4 |   245689 |   982756 | 25.0%
5 |    89613 |   448065 | 20.0%
6 |   106945 |   641670 | 16.7%
7 |    41862 |   293034 | 14.3%
8 |    73716 |   589728 | 12.5%
9 |    28785 |   259065 | 11.1%
10 |    25800 |   258000 | 10.0%
11 |    15446 |   169906 | 9.1%
12 |    43698 |   524376 | 8.3%
13 |    10657 |   138541 | 7.7%
14 |    14300 |   200200 | 7.1%
15 |    14582 |   218730 | 6.7%
16 |    82772 |  1324352 | 6.3%
17 |     7106 |   120802 | 5.9%
18 |    11313 |   203634 | 5.6%
19 |     6236 |   118484 | 5.3%
20 |    34208 |   684160 | 5.0% 
...
823 |        1 |      823 | 0.1%
874 |        1 |      874 | 0.1%
1001 |        1 |     1001 | 0.1%

Em função da melhora significativa de 77% para 84%, apesar do erro posicional não justificar plenamente, adotaremos Geohash10 na incerteza posicional. Os pontos de fato únicos, 85892323 = 80%, são bastante representativos.  As cardinalidades máximas 1001 a 1204, conforme incerteza adotada, pode ser suposta como múltiplas posições de entrevista do Censo numa mesma entrada de condomínio.

## CNEFE na grade do CEP alfanumerico

O nivel L40 da grade AFA.CODES/BR  corresponde ao 9o dĩgito do CEP alfanumérico, que correspondem à celula unitária, de 1m2. A construção é exatamente a mesma que no Geohash, e o  resultado estatístico muito próximo do "snap to Grid" do Geohash10. Os pontos de fato únicos, 85550601 em 106814877, continuam sendo 80%, apesar da quantidade efetiva menor.

```sql
create materialized view tmp_lixo2 as
  select fwa_br.encode(geom,40) as gid_l40,
         array_agg(distinct cod_unico_endereco) cods,
         count(*)::int n_dups
  from dpvd24.t01filt_ibge_cnefe2022_point
  group by 1
  order by 1
;  -- 89713517 rows. Comparando: em 106814877 são 84%

select *, round(100.0*n_pts/n_dups,1)||'%' as perc from (select cardinality(cods) as n_cods, count(*) n_pts, sum(n_dups) as n_dups
from tmp_lixo2
group by 1 order by 1) t;
```

n_cods |  n_pts   |  n_dups  |  perc pts/dups
-------|----------|----------|-------
1 | 85550601 | 85550601 | 100.0%
2 |  2684327 |  5368654 | 50.0%
3 |   477827 |  1433481 | 33.3%
4 |   248215 |   992860 | 25.0%
5 |    90807 |   454035 | 20.0%
6 |   107180 |   643080 | 16.7%
7 |    42185 |   295295 | 14.3%
8 |    73708 |   589664 | 12.5%
9 |    28899 |   260091 | 11.1%
10 |    25903 |   259030 | 10.0%
11 |    15489 |   170379 | 9.1%
12 |    43668 |   524016 | 8.3%
13 |    10717 |   139321 | 7.7%
14 |    14266 |   199724 | 7.1%
15 |    14529 |   217935 | 6.7%
16 |    82521 |  1320336 | 6.3%
17 |     7139 |   121363 | 5.9%
18 |    11315 |   203670 | 5.6%
19 |     6250 |   118750 | 5.3%
20 |    34069 |   681380 | 5.0%
...
823 |        1 |      823 | 0.1%
874 |        1 |      874 | 0.1%
1001 |        1 |     1001 | 0.1%

