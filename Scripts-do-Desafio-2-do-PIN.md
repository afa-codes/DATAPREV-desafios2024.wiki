"**Desafio 2**" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

> Permitir associar pontos aos respectivos municípios, conhecendo apenas as suas geometrias (within). 

Pode ser um simplificação do [desafio-4 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-4---determina%C3%A7%C3%A3o-do-munic%C3%ADpio-do-ponto). Portanto eliminaremos alguns inconvenientes dos dados brutos.

## Preparo da grade
O pontos de endereço do CNEFE já tiveram seu preparo de grade no [Desafio-1-do-PIN](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-do-Desafio-1-do-PIN).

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

CREATE UNIQUE INDEX rs_quadtree26_idx1 ON dpvd24.rs_quadtree26 (gid);
CREATE INDEX rs_quadtree26_idx2 ON dpvd24.rs_quadtree26 (gidmax);

-- Teste visual:
SELECT isolabel_ext, hbig_level(gid) as level, count(*) n
FROM dpvd24.rs_quadtree26 
GROUP BY 1,2 ORDER BY 1,2;

-- Testes de SUCESSO se resultarem em zero linhas:

SELECT count(*) n, count(distinct gid) n_gids, count(distinct gidmax) n_max 
FROM dpvd24.rs_quadtree26
HAVING count(*)!=count(distinct gid) OR count(*)!=count(distinct gidmax);

SELECT gid as celula_duplicada
FROM dpvd24.rs_quadtree26 
GROUP BY gid
HAVING COUNT(DISTINCT(gid))!=COUNT(*);

SELECT level, COUNT(*) n_munics, SUM(n) as n_tot, COUNT(DISTINCT isolabel_ext) as n_munics_diferente
FROM (
  SELECT hbig_level(gid) as level, isolabel_ext, count(*) n
  FROM dpvd24.rs_quadtree26 
  GROUP BY 1,2 ORDER BY 1,2
) t
GROUP BY 1
HAVING COUNT(DISTINCT isolabel_ext)!=COUNT(*);
```
As _queries_ de teste de sucesso precisam retornar zero linhas.  A _query_ de teste visual permite avaliar o perfil de Quadtree dos municípios:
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

## Desafio
Verificação dos pontos *p* de endereços do CNEFE interiores ao respectivo município *m*. Nesta consulta o resultado são os endereços interiores aos respectivos municípios. 

```sql
CREATE TABLE dpvd24.desafio2_ponto_no_municipio AS
 SELECT p.gid, m.isolabel_ext as municipio, p.gid_ghs9,
        hbig_to_hex(p.gid) AS code,  -- código científico
        hbig_to_32cep(p.gid) AS code32, -- Novo CEP
        br_decode(p.gid) AS geom
 FROM dpvd24.ptgrid_cnefe2022 p
 INNER JOIN dpvd24.rs_quadtree26 m
 ON p.gid BETWEEN m.gid AND m.gidmax
; -- 4688565 rows; Time: 79320,369 ms (01:19,320)

```
São 4688565 pontos de interseção municipal contra o total de 12335184 pontos na tabela do CNEFE, ou seja, 38% deles pertencem a RS. Vejamos na comparação com as atribuições cadastrais, ou seja, o número real esperado, bem como testes de consistência.

```sql
-- Teste visual:
CREATE VIEW dpvd24.vw1test_desafio2 AS
 SELECT cod_municipio, municipio, count(*) n 
 FROM dpvd24.desafio2_ponto_no_municipio p
 INNER JOIN dpvd24.vw1_ptgrid_cnefe2022 v
 ON v.gid=p.gid
 GROUP BY 1,2 ORDER BY 1, 3 DESC
;

-- Listagem das seleções corretas:
select * from dpvd24.vw1test_desafio2 where n>500;

-- Zero linhas confirmando de validade do threshold de 500:
select cod_municipio, count(*) n_mun 
from (select * from dpvd24.vw1test_desafio2 where n>500) t
group by 1 having count(*)>1;

-- Listagem contendo falhas por resolução de grade:
select * from dpvd24.vw1test_desafio2 where n<500;

-- Comparação em valores absolutos:
SELECT count(*) n_rs_real, count(DISTINCT cod_municipio) n_municipios_real 
FROM dpvd24.vw1_ptgrid_cnefe2022 
WHERE cod_municipio/100000=43;
-- n_rs_real=4689786;  n_municipios_real=497

SELECT count(*) n_municipios, SUM(n) as n  
FROM  dpvd24.vw1test_desafio2 
WHERE n>500;
-- n_municipios=497;   n=4672975  (99,64% de 4689786)

SELECT MIN(br_cell_side(hbig_level(gid))) resolucao_m from dpvd24.rs_quadtree26; -- 128
```

Obtivemos um critério estatístico (*threshold* de 500) e **efetividade de 99,64%** para uma resolução de grade de 128 metros.

Para demonstrar a convergência para 100% basta repetir o processo com uma quadtree de resolução maior.
