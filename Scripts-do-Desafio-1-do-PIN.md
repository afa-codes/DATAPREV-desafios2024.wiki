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
```sql
CREATE TABLE dpvd24.quadtree26_mancha AS
 SELECT
    q.gid AS id_mancha,
    g.gid AS gid,
    hbig_to_hex(g.gid) AS code,
    hbig_to_32nvu(g.gid) AS code32
 FROM dpvd24.t05dump_mancha_inund_simples q
 CROSS JOIN LATERAL polygon_to_grid_redux(ST_Transform(q.geom, 10857), 26) AS g(gid);
--  195960 rows
CREATE VIEW dpvd24.vw1_quadtree26_mancha AS  -- Apenas para visualizar no QGIS 
    SELECT *, br_decode(g.gid) AS geom FROM dpvd24.quadtree26_mancha;
```
