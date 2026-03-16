"**Desafio 3**" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

> Permitir a interseção entre polígonos (p. ex. subconjunto de lotes SICAR contidos completa ou parcialmente na Mancha). 

Pode ser um simplificação do [desafio-2 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-2---lotes-com-maior-parte-sob-a-mancha). Portanto eliminaremos alguns inconvenientes dos dados brutos.

## Preparo vetorial
As  tabelas da Mancha (preparo do [desafio 1](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-do-Desafio-1-do-PIN)) e do SICAR (`dpvd24.t08simp_sicar`) já se encontram preparadas.

## Preparo grade
A tabela `dpvd24.sicar_grid26` já se encontra preparada, e podemos conferir com essa consulta qual nível foi utilizado e se os modelos poligonais foram ou não comprimidos por quadtree:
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
CREATE TABLE dpvd24.desafio3_lote_na_mancha AS
 SELECT p.cod_imovel, p.gid, 
        hbig_to_hex(p.gid) AS code,  -- código científico
        hbig_to_32cep(p.gid) AS code32, -- Novo CEP
        br_decode(p.gid) AS geom
 FROM dpvd24.sicar_grid26 p
 INNER JOIN dpvd24.quadtree26_mancha m
 ON p.gid BETWEEN m.gid AND m.gidmax -- correto p.gid>=m.gid AND p.gid<=m.gidmax
; -- 54799 rows in 1 second

CREATE or replace FUNCTION ROUND(float,int) RETURNS NUMERIC AS $wrap$
   SELECT ROUND($1::numeric,$2)
$wrap$ language SQL IMMUTABLE;
COMMENT ON FUNCTION ROUND(float,int)
  IS 'Cast for ROUND(float,x). Useful for SUM, AVG, etc. See also https://stackoverflow.com/a/20934099/287948.'
;

CREATE VIEW dpvd24.vw1sumario_desafio3_lote_na_mancha AS
  SELECT cod_imovel, round(area_m2) area_m2, n_celulas, round(area_intersec) area_intersec,
         round(100*area_intersec/area_m2,1) as perc_intersec
  FROM (
   SELECT s.cod_imovel,
          COUNT(*) n_celulas,
          SUM(br_hbig_to_area(d.gid)) as area_intersec
   FROM dpvd24.desafio3_lote_na_mancha d
   INNER JOIN dpvd24.t08simp_sicar s
   ON s.cod_imovel=d.cod_imovel
   GROUP BY 1,2 -- ORDER BY 1
  ) tt
;
```

st_area(geom,true) as area_m2 from  dpvd24.t08simp_sicar
