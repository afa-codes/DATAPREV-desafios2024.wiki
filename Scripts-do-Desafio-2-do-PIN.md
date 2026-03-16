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

-- Teste visual:
SELECT isolabel_ext, hbig_level(gid) as level, count(*) n
FROM dpvd24.rs_quadtree26 
GROUP BY 1,2 ORDER BY 1,2;
```
A query  permite avaliar o perfil de quadtree dos municípios:
```
        isolabel_ext         | level |  n   
-----------------------------+-------+------
 BR-RS-Acegua                |    12 |    1
 BR-RS-Acegua                |    14 |    7
 BR-RS-Acegua                |    15 |    5
 BR-RS-Acegua                |    16 |   11
 BR-RS-Acegua                |    17 |   12
 BR-RS-Acegua                |    18 |   31
 BR-RS-Acegua                |    19 |   28
 BR-RS-Acegua                |    20 |   53
 BR-RS-Acegua                |    21 |   59
 BR-RS-Acegua                |    22 |  105
 BR-RS-Acegua                |    23 |  143
 BR-RS-Acegua                |    24 |  276
 BR-RS-Acegua                |    25 |  300
 BR-RS-Acegua                |    26 |  601
 BR-RS-AguaSanta             |    15 |    1
 BR-RS-AguaSanta             |    16 |    7
 BR-RS-AguaSanta             |    17 |    1
 BR-RS-AguaSanta             |    18 |   12
 BR-RS-AguaSanta             |    19 |    9
 BR-RS-AguaSanta             |    20 |   22
 BR-RS-AguaSanta             |    21 |   23
 BR-RS-AguaSanta             |    22 |   29
 BR-RS-AguaSanta             |    23 |   64
 BR-RS-AguaSanta             |    24 |   87
 BR-RS-AguaSanta             |    25 |  115
 BR-RS-AguaSanta             |    26 |  198
...
```
