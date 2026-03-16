"**Desafio 2**" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

> Permitir associar pontos aos respectivos municípios, conhecendo apenas as suas geometrias (within). 

Pode ser um simplificação do [desafio-4 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-4---determina%C3%A7%C3%A3o-do-munic%C3%ADpio-do-ponto). Portanto eliminaremos alguns inconvenientes dos dados brutos.

## Preparo
É necessário criar uma tabela de quadtree de cada município. A título de simplificação usaremos apenas RS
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
--  437342 rows
```
