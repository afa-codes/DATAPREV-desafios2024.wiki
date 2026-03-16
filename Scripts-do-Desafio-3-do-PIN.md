"**Desafio 3**" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

> Permitir a interseção entre polígonos (p. ex. subconjunto de lotes SICAR contidos completa ou parcialmente na Mancha). 

Pode ser um simplificação do [desafio-2 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-2---lotes-com-maior-parte-sob-a-mancha). Portanto eliminaremos alguns inconvenientes dos dados brutos.

## Preparo vetorial
As  tabelas da Mancha (preparo do [desafio 1](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-do-Desafio-1-do-PIN)) e do SICAR (`dpvd24.t08simp_sicar`) já se encontram preparadas.

## Preparo grade

A tabela `dpvd24.sicar_grid26` já se encontra preparada, mas para garantir que esteja "bem comportada" precisamos eliminar eventuais dados expurios, com duplicidade ou inconsistência:
```sql
DELETE FROM dpvd24.sicar_grid26
WHERE cod_imovel IN (
   SELECT cod_imovel FROM dpvd24.sicar_grid26
   GROUP BY 1 HAVING count(distinct gid)!=count(*)
); -- 34 rows. Por ex. "RS-4322004-FF33BAD58C244DB9B20EE3E006787A4A" que é multipoligono
```
Em seguida podemos conferir com essa consulta qual nível foi utilizado e se os modelos poligonais foram ou não comprimidos por quadtree:
```sql
select MIN(hbig_level(gid)), MAX(hbig_level(gid)) FROM dpvd24.sicar_grid26;  -- 26 | 26
select MIN(hbig_level(gid)), MAX(hbig_level(gid)) FROM dpvd24.quadtree26_mancha; -- 15 |  26
```
Pelo comando `\d` conferimos se já foram indexadas. Caso não hajam índices usar comandos abaixo, lembrando que os lotes SICAR podem ter sobreposições entre si, deveriam mas não formam um mosaico:
```sql
-- nao pode CREATE UNIQUE INDEX sicar_grid26_idx1 ON dpvd24.sicar_grid26 (gid);
CREATE INDEX sicar_grid26_idx1 ON dpvd24.sicar_grid26 (gid);
CREATE INDEX sicar_grid26_idx2 ON dpvd24.sicar_grid26 (gidmax);
```

## Desafio
Interseção dos pontos p de endereços do CNEFE com o polígono da Mancha m. Nesta consulta o resultado são os endereços sob a Mancha.
```sql
-- DROP TABLE dpvd24.desafio3_lote_na_mancha CASCADE;
CREATE TABLE dpvd24.desafio3_lote_na_mancha AS
 SELECT p.cod_imovel, p.gid, m.gid as gid_mancha,
        hbig_to_hex(p.gid) AS code,  -- código científico
        hbig_to_32cep(p.gid) AS code32, -- Novo CEP
        br_decode(p.gid) AS geom
 FROM dpvd24.sicar_grid26 p
 INNER JOIN dpvd24.quadtree26_mancha m
 ON p.gid BETWEEN m.gid AND m.gidmax -- correto p.gid>=m.gid AND p.gid<=m.gidmax
; -- 54799 rows in 1 second

-----------------------------------------------------------------------
CREATE or replace FUNCTION ROUND(float,int) RETURNS NUMERIC AS $wrap$
   SELECT ROUND($1::numeric,$2)
$wrap$ language SQL IMMUTABLE;
COMMENT ON FUNCTION ROUND(float,int)
  IS 'Cast for ROUND(float,x). Useful for SUM, AVG, etc. See also https://stackoverflow.com/a/20934099/287948.'
;

CREATE MATERIALIZED VIEW dpvd24.vw1sumario_desafio3_lote_na_mancha AS
  WITH rel AS (
      SELECT cod_imovel, SUM(br_hbig_to_area(gid)) as areacell_tot, COUNT(*) n_cells
      FROM  dpvd24.sicar_grid26
      GROUP BY 1
  ), tvec AS (
      SELECT *, st_area(geom,true) as area_m2
      FROM  dpvd24.t08simp_sicar
  ), tgrid AS (
     SELECT t.cod_imovel,
          COUNT(*) n_celulas_intersec, SUM(br_hbig_to_area(d.gid)) as area_intersec,
          MIN(hbig_level(d.gid_mancha)) as mancha_level_min,
          MAX(hbig_level(d.gid_mancha)) as mancha_level_max
    FROM dpvd24.desafio3_lote_na_mancha d
    INNER JOIN dpvd24.t08simp_sicar t
    ON t.cod_imovel=d.cod_imovel
    GROUP BY 1 ORDER BY 1
  )
  SELECT tgrid.cod_imovel, round(tvec.area_m2) area_m2, n_celulas_intersec,
         round(area_intersec) area_intersec,
         round(100*area_intersec/rel.areacell_tot,1) AS perc_intersec,
         round(100*area_intersec/rel.areacell_tot)::int::text || '%' AS perc_intersec_txt,
         mancha_level_min, mancha_level_max,
         tvec.municipio, tvec.geom
  FROM (
   tgrid INNER JOIN tvec
   ON tvec.cod_imovel=tgrid.cod_imovel
  ) INNER JOIN rel
  ON rel.cod_imovel=tgrid.cod_imovel
;
-- testes:
select percentile_cont ( '{0.025,0.05,0.1,0.2,0.3,0.4,0.5}'::float[] ) WITHIN GROUP ( ORDER BY perc_intersec )
FROM dpvd24.vw1sumario_desafio3_lote_na_mancha;
--  {6,10,22,50,75,100,100}  significa que a maioria foi coberta por 100% da Mancha. 
-- 20% dos pontos foram cobertos em 50%... a partir de 40% (fração percentil 0.4) cobertura em 100%.

SELECT cod_imovel, area_m2, n_celulas_intersec, perc_intersec, municipio
FROM dpvd24.vw1sumario_desafio3_lote_na_mancha ORDER BY perc_intersec,1;
```
Para analisar o resultado de forma numérica podemos fazer usar a VIEW vw1:

```
                 cod_imovel                  | area_m2  | n_celulas_intersec | perc_intersec |     municipio     
---------------------------------------------+----------+--------------------+---------------+-------------------
 RS-4301107-F6C459EC6372454CB2BB7126A07C24F9 |  8378183 |                  2 |           0.4 | Arroio dos Ratos
 RS-4309308-802F03FEB7B74BCC96C90355582231ED |  3096305 |                  1 |           0.5 | Guaiba
 RS-4301107-DC6D2ADAB3EA41BB9FACFF68AC20AC70 |  4613983 |                  2 |           0.7 | Arroio dos Ratos
 RS-4301909-970B74345CFB4A6FA93704E26307F7F0 |  4051492 |                  2 |           0.8 | Barra do Ribeiro
 RS-4301909-C2EF9426FFE74CE58DF3FA6CD7057D0C |  1787924 |                  1 |           0.9 | Barra do Ribeiro
 RS-4309308-47D2BFF448D74BA09010D92F5D39D9AC |  9749009 |                  6 |           1.0 | Guaiba
 RS-4301107-586A7DBAC5414681AD27A8775A135A6E |  4076587 |                  3 |           1.2 | Arroio dos Ratos
 RS-4309308-8C2E74100B454C6D811FAC36B540EC6C |  6598508 |                  5 |           1.2 | Guaiba
 RS-4318408-989C00400E1748F791D7B88A520E79FB | 14276393 |                 12 |           1.4 | Sao Jeronimo
 RS-4308805-4F99697458B24848BF67BEAF6A2FFBF5 |  9895561 |                  9 |           1.5 | General Camara
 RS-4308805-281D0B57D7304DF9B4309B19E2F59ED1 |  6604152 |                  7 |           1.7 | General Camara
 RS-4309308-6DFBB0C76B994DFAB0C090FFAAB9D11E |   873317 |                  1 |           1.8 | Guaiba
 RS-4308805-83CFE71360CF4E2BB2CF5D9A4A9930C0 |   818196 |                  1 |           2.0 | General Camara
 RS-4322004-71FACD00C5A24EF7B0F8606B7E4117DA |  4566444 |                  6 |           2.2 | Triunfo
...
 RS-4322608-B5194C9FB34F48EB929E10AFD8323B3A |    17863 |                  2 |         100.0 | Venancio Aires
 RS-4322608-BB4F67493CE64FC09650BF68663E0095 |    67702 |                  7 |         100.0 | Venancio Aires
 RS-4322608-BDA2550B259D47A79C96007A821C9F07 |    29101 |                  3 |         100.0 | Venancio Aires
 RS-4322608-D29F856C673B421D9DE949697C17A39B |    68164 |                  2 |         100.0 | Venancio Aires
 RS-4322608-DDA4C7330BB249358C93BD00E2C9C5A3 |     7796 |                  1 |         100.0 | Venancio Aires
 RS-4322608-F9B13A5E64EC4D38A050DB53B76FC7C0 |    26058 |                  3 |         100.0 | Venancio Aires
(1720 rows)
```
Ilustrando com mancha em azul e lotes em gradiente vermelho proporcional ao percentual de área sob a Mancha:

<img width="620" src="https://github.com/user-attachments/assets/67a6ffa2-38ae-4211-8c35-eb3d7c606ba5" />
<img width="620" src="https://github.com/user-attachments/assets/51d27c02-ac9c-40bd-9775-763fc332b5d5" />
<img width="620" src="https://github.com/user-attachments/assets/52f02d1a-c315-4078-b1d6-c25a7a165ed1" />



