A seguir passo a passo dos testes rodando com ***extension afa_br_analitico*  v1.0.0**.

PS: um dos ambientes de reprodução é a pk21, onde podemos usar `psql -U postgres -p 5440 -h localhost -d afa_br_analitico`.

## Desafios a implementar
Segundo [issue 3](https://github.com/osm-codes/DATAPREV-desafios2024/issues/3) esses são os desafios a implementar:


* **DESAFIO 1** - Permitir interseção de pontos de endereços de uma base de dados de endereços e sua relação num polígono. Pode ser um **simplificação** do [desafio-1 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-1---pontos-dentro-da-mancha).

* **DESAFIO 2** - Permitir associar pontos aos respectivos municípios, conhecendo apenas as suas geometrias (within). Pode ser um **simplificação** do [desafio-4 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-4---determina%C3%A7%C3%A3o-do-munic%C3%ADpio-do-ponto). 

* **DESAFIO 3** - Permitir a interseção entre polígonos (ex: quais lotes de uma base de dados de lotes, estão contidos num polígono).(afa_br_analitico)
Verificar lotes Sicar dentro completamente da mancha

* **DESAFIO 4** - Permitir identificação de lotes com 40% ou mais de sua área sobreposta a outro lote (overlaps).(afa_br_analitico) - Sugestão do Claiton: > se 40% ou mais da area do hBigs (funcao hbig_to_area) do lote estão entre os hBig do poligono
...

## Estado inicial 
O ponto de partida é uma base vazia com a *extension afa_br_analitico* e os dados deste git (schema *dpvd24*). Para conferir usar os comandos `psql`  indicados:
```
\d
 Schema |       Name        | Type  |  Owner   
--------+-------------------+-------+----------
 public | geography_columns | view  | postgres
 public | geometry_columns  | view  | postgres
 public | raster_columns    | view  | postgres
 public | raster_overviews  | view  | postgres
 public | spatial_ref_sys   | table | postgres
(5 rows)
\dn
  Name  |       Owner       
--------+-------------------
 dpvd24 | postgres
 prod   | postgres
 public | pg_database_owner
 raw    | postgres
(4 rows)
\dt dpvd24.*
 Schema |               Name               |       Type        |  Owner   
--------+----------------------------------+-------------------+----------
 dpvd24 | t05dump_mancha_inund_simples     | table             | postgres
 dpvd24 | t08simp_sicar                    | table             | postgres
 dpvd24 | t09_p0                           | table             | postgres
 dpvd24 | t09_p1                           | table             | postgres
 dpvd24 | t09filt_ibge_cnefe2022_point_ghs | partitioned table | postgres
(5 rows)
\dt raw.*
 Schema |       Name        | Type  |  Owner   
--------+-------------------+-------+----------
 raw    | amostra_quadra    | table | postgres
 raw    | jurisdiction      | table | postgres
 raw    | jurisdiction_geom | table | postgres
 raw    | quadra            | table | postgres
(4 rows)
\dt prod.*
 Schema |       Name       |       Type        |  Owner   
--------+------------------+-------------------+----------
 prod   | br_scientific    | partitioned table | postgres
 prod   | br_scientific_p1 | table             | postgres
 prod   | br_scientific_p2 | table             | postgres
 prod   | br_scientific_p3 | table             | postgres
 prod   | br_scientific_p4 | table             | postgres
(5 rows)
```
Além disso o script abaixo fornece as quantidades comentadas:
```sql
SELECT COUNT(*) n FROM dpvd24.t05dump_mancha_inund_simples; -- 2528
SELECT COUNT(*) n FROM dpvd24.t08simp_sicar; -- 647275
SELECT COUNT(*) n FROM dpvd24.t09_p0; -- 4691529
SELECT COUNT(*) n FROM dpvd24.t09_p1; -- 7643884
SELECT COUNT(*) n FROM dpvd24.t09filt_ibge_cnefe2022_point_ghs; -- 12335413
```

## quadtree26_mancha
Essa tabela foi criada para armazenar a Mancha de Inundação na forma de Quadtree de nível 26.
```sql
afa_br_analitico=# CREATE TABLE dpvd24.quadtree26_mancha AS
SELECT
    q.gid AS id_mancha,
    g.gid AS gid,
    hbig_to_hex(g.gid) AS code,
    hbig_to_32nvu(g.gid) AS code32,
    hbig_to_max(g.gid) AS gidmax,
    br_decode(g.gid) AS geom
FROM dpvd24.t05dump_mancha_inund_simples q
CROSS JOIN LATERAL polygon_to_grid_redux(ST_Transform(q.geom, 10857), 26) AS g(gid);
SELECT 195960
```
Resultados:
```
afa_br_analitico=# SELECT COUNT(*) n FROM dpvd24.quadtree26_mancha;
   n
--------
 195960
(1 row)

afa_br_analitico=# \d dpvd24.quadtree26_mancha;
           Table "dpvd24.quadtree26_mancha"
  Column   |   Type   | Collation | Nullable | Default
-----------+----------+-----------+----------+---------
 id_mancha | integer  |           |          |
 gid       | bigint   |           |          |
 code      | text     |           |          |
 code32    | text     |           |          |
 geom      | geometry |           |          |


ALTER TABLE dpvd24.quadtree26_mancha ADD column gidmax bigint;
UPDATE dpvd24.quadtree26_mancha set gidmax = hbig_to_max(gid);
```


Fiz isso para transformar um município do Rio Grande do Sul:

```sql
CREATE TABLE dpvd24.agudo_quadtree26 AS
SELECT 
    q.isolabel_ext,
    g.gid AS gid,
    hbig_to_hex(g.gid) AS code,
    hbig_to_32nvu(g.gid) AS code32,
    hbig_to_max(g.gid) AS gidmax,
    br_decode(g.gid) AS geom
FROM raw.jurisdiction_geom q
CROSS JOIN LATERAL polygon_to_grid_redux(ST_Transform(q.geom, 10857), 26) AS g(gid)
WHERE q.isolabel_ext = 'BR-RS-Agudo';

```

## quadtree26 municípios do RS
```sql
CREATE TABLE dpvd24.rs_quadtree26 AS
SELECT 
    q.isolabel_ext,
    g.gid AS gid,
    hbig_to_hex(g.gid) AS code,
    hbig_to_32nvu(g.gid) AS code32,
    hbig_to_max(g.gid) AS gidmax,
    br_decode(g.gid) AS geom
FROM raw.jurisdiction_geom q
CROSS JOIN LATERAL polygon_to_grid_redux(ST_Transform(q.geom, 10857), 26) AS g(gid)
WHERE q.isolabel_ext like 'BR-RS-%';
```

## grid de polígonos sicar dentro de uma célula level 8 da grade científica
```sql
CREATE TABLE dpvd24.sicar_grid26 AS
WITH celula_alvo AS (
    -- Transformamos APENAS a célula alvo para 4674 para cruzar com os dados do SICAR
    SELECT ST_Transform(geom, 4674) AS geom_4674
    FROM prod.br_scientific
    WHERE gid = 729847022424686612
)
SELECT
    q.cod_imovel,
    g.gid AS gid,
    hbig_to_hex(g.gid) AS code,
    hbig_to_32nvu(g.gid) AS code32,
    hbig_to_max(g.gid) AS gidmax,
    br_decode(g.gid) AS geom
FROM (
    -- Agora o cruzamento funciona, pois ambos estão em 4674
    SELECT s.cod_imovel, s.geom
    FROM dpvd24.t08simp_sicar s
    JOIN celula_alvo c ON ST_Intersects(s.geom, c.geom_4674)
) q
-- Na hora de gerar o grid, transformamos o imóvel de volta para 10857 conforme a função exige
CROSS JOIN LATERAL polygon_to_grid(ST_Transform(q.geom, 10857), 26) AS g(gid);
```
