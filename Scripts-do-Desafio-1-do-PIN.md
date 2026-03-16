"**Desafio 1**" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

> Permitir interseção de pontos de endereços de uma base de dados de endereços e sua relação num polígono. 

Pode ser um simplificação do [desafio-1 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-1---pontos-dentro-da-mancha). Portanto eliminaremos alguns inconvenientes dos dados brutos.

## Preparo vetorial
A tabela `dpvd24.t09filt_ibge_cnefe2022_point_ghs` original estava com inconsistências de fronteira, 
```SQL
CREATE FUNCTION array_distinct (
  ANYARRAY,
  p_no_null boolean DEFAULT true
) RETURNS ANYARRAY AS $f$
  SELECT CASE WHEN array_length(x,1) IS NULL THEN NULL ELSE x END
  FROM (
    SELECT ARRAY(
        SELECT DISTINCT x
        FROM unnest($1) t(x)
        WHERE CASE
          WHEN p_no_null  THEN  x IS NOT NULL
          ELSE  true
          END
    )
 ) t(x)
$f$ language SQL strict IMMUTABLE;

DELETE FROM dpvd24.t09filt_ibge_cnefe2022_point_ghs 
WHERE cardinality( array_distinct(cod_municipio_list) )>1;
-- DELETE 229 rows

ALTER TABLE dpvd24.t09filt_ibge_cnefe2022_point_ghs add column cod_municipio integer;
UPDATE dpvd24.t09filt_ibge_cnefe2022_point_ghs SET cod_municipio=cod_municipio_list[1];
ALTER TABLE dpvd24.t09filt_ibge_cnefe2022_point_ghs DROP column cod_municipio_list;
```
Com este UPDATE podemos incluir de volta as geometrias de ponto, e garantindo projeção compatível com o resto nas comparações vetoriais:
```sql
ALTER TABLE dpvd24.t09filt_ibge_cnefe2022_point_ghs add column geom geometry;

UPDATE dpvd24.t09filt_ibge_cnefe2022_point_ghs set geom = ST_Transform(
    ST_SetSRID(ST_PointFromGeoHash(gid_ghs9), 4326),
    10857
);
CREATE INDEX idx_t09filt_cnefe2022_gist
ON dpvd24.t09filt_ibge_cnefe2022_point_ghs
USING GIST (geom);
```

## Preparo grade
Preparo dos pontos de endereço:
```sql
CREATE TABLE dpvd24.ptgrid_cnefe2022 AS
  SELECT * FROM (
    SELECT br_encode(geom,40) as gid, gid_ghs9 
    FROM dpvd24.t09filt_ibge_cnefe2022_point_ghs
  ) t ORDER BY gid
; -- 12335184 rows
CREATE UNIQUE INDEX ptgrid_cnefe2022_idx1 ON dpvd24.ptgrid_cnefe2022 (gid);

CREATE VIEW dpvd24.vw1_ptgrid_cnefe2022 AS -- para resgatar demais atributos por gid
SELECT * FROM dpvd24.ptgrid_cnefe2022 NATURAL JOIN dpvd24.t09filt_ibge_cnefe2022_point_ghs;
```

O polígono transformado em grade não pode ter duplicação nem sobreposição de identificadores de célula, ideal seria até usar a união ou união por quadrantes. Também interessante que seja otimizado: no caso de dois polígonos vizinhos poderem aglutinar suas células, haverá um pequeno ganho de compressão.

```sql
DROP TABLE dpvd24.quadtree26_mancha
;
CREATE TABLE dpvd24.quadtree26_mancha AS
 SELECT gid, hbig_to_max(gid) AS gidmax,
        hbig_to_hex(gid) AS code,
        -- hbig_to_32nvu(gid) AS code32,
        hbig_to_32cep(gid) AS code32, -- Novo CEP
        br_decode(gid) AS geom
 FROM (
   SELECT unnest( redux_hbig(array_agg(DISTINCT g.gid ORDER BY g.gid)) ) AS gid
   FROM dpvd24.t05dump_mancha_inund_simples q
   CROSS JOIN LATERAL polygon_to_grid_redux(ST_Transform(q.geom, 10857), 26) AS g(gid)
 ) tt
; --  185199 rows; ~33 segundos

CREATE UNIQUE INDEX quadtree26_mancha_idx1 ON dpvd24.quadtree26_mancha (gid);
CREATE INDEX quadtree26_mancha_idx2 ON dpvd24.quadtree26_mancha (gidmax);
```
Nas ilustrações abaixo o aspecto geral da Quadtree da Mancha, e ela sobreposta ao vetor original, destacando as falhas por limite de resolução.

<img width="620" src="https://github.com/user-attachments/assets/8b0083d5-321d-4ef2-a44a-01219cc9b91a" />
<img width="620" src="https://github.com/user-attachments/assets/c4fe3784-b691-450d-b8fe-67242d536392" />

O limite de resolução é dado por `SELECT MIN(br_cell_side(hbig_level(gid))) resolucao_m FROM dpvd24.quadtree26_mancha`, que é 128 metros, associado ao nível máximo L26 adotado na rasterização do polígono da Mancha. A relação desse limite com as feituras de quadra e detalhes da mancha foram ilustrados abaixo.

<img width="620" src="https://github.com/user-attachments/assets/4e95110a-959c-4c62-98bd-df64b1676948" />

Em vermelho os trechos de Mancha que ficaram descobertos da Quadtree, evidenciando que alguns endereços podem não ser contemplados. 

O teste com mais resoluções permitiria verificar a convergência. Importante lembrar que a convergência da cobertura quadtree com o polígono vetorial não é a meta: a análise de convergência aliada à estimativa de erro no polígono é que determina qual o erro do resultado final, ou seja, como o erro do polígono se propagou para a contagem de pontos de interseção.
 
## Desafio
Interseção dos pontos *p* de endereços do CNEFE com o polígono da Mancha *m*. Nesta consulta o resultado são os endereços sob a Mancha.

```sql
CREATE TABLE dpvd24.desafio1_ponto_na_mancha AS
 SELECT p.gid, 
        hbig_to_hex(p.gid) AS code,  -- código científico
        hbig_to_32cep(p.gid) AS code32, -- Novo CEP
        br_decode(p.gid) AS geom
 FROM dpvd24.ptgrid_cnefe2022 p
 INNER JOIN dpvd24.quadtree26_mancha m
 ON p.gid BETWEEN m.gid AND m.gidmax
; -- 358077 rows; Time: 6215,471 ms (00:06)
 -- gravando apenas gid teríamos Time: 947,335 ms
```
