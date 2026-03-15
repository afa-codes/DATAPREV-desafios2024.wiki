A seguir passo a passo dos testes rodando com ***extension afa_br_analitico*  v1.0.0**.
## Desafios a implementar
Segundo [issue 3](https://github.com/osm-codes/DATAPREV-desafios2024/issues/3) esses são os desafios a implementar:


* **DESAFIO 1** - Permitir interseção de pontos de endereços de uma base de dados de endereços e sua relação num polígono. Pode ser um **simplificação** do [desafio-1 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-1---pontos-dentro-da-mancha).

* **DESAFIO 2** - Permitir associar pontos aos respectivos municípios, conhecendo apenas as suas geometrias (within). Pode ser um **simplificação** do [desafio-1 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-4---determina%C3%A7%C3%A3o-do-munic%C3%ADpio-do-ponto). 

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
CREATE TABLE dpvd24.quadtree26_mancha AS
SELECT  id_mancha::int, gid::bigint, code, code32, geom 
FROM polygon_to_grid_redux(geom, 26)
 hbig_to_hex(gid) 
hbig_to_32nvu(gid)
```
Resultados:
```
SELECT COUNT(*) n FROM dpvd24.quadtree26_mancha; -- 948754
\d dpvd24.t05dump_mancha_inund_simples
  Column  |   Type   | Collation | Nullable | Default 
----------+----------+-----------+----------+---------
 gid      | integer  |           |          | 
 i        | bigint   |           |          | 
 tipo_ada | text     |           |          | 
 geom     | geometry |           |          | 
```