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

CREATE VIEW dpvd24.vw1sumario_desafio3_lote_na_mancha AS
  SELECT tgrid.cod_imovel, round(tvec.area_m2) area_m2, n_celulas_intersec,
         round(area_intersec) area_intersec,
         round(100*area_intersec/tvec.area_m2,1) as perc_intersec,
         mancha_level_min, mancha_level_max,
         tvec.municipio, tvec.geom
  FROM (
   SELECT t.cod_imovel,
          COUNT(*) n_celulas_intersec, SUM(br_hbig_to_area(d.gid)) as area_intersec,
          MIN(hbig_level(d.gid_mancha)) as mancha_level_min,
          MAX(hbig_level(d.gid_mancha)) as mancha_level_max
   FROM dpvd24.desafio3_lote_na_mancha d
   INNER JOIN dpvd24.t08simp_sicar t
   ON t.cod_imovel=d.cod_imovel
   GROUP BY 1 ORDER BY 1
  ) tgrid INNER JOIN (
      SELECT *, st_area(geom,true) as area_m2
      FROM  dpvd24.t08simp_sicar
  ) tvec
  ON tvec.cod_imovel=tgrid.cod_imovel
;
-- testes:
select round(avg(mancha_level_min)) level_acima_100perc
from dpvd24.vw1sumario_desafio3_lote_na_mancha where perc_intersec>100; -- 18
select round(avg(mancha_level_min)) level_abaixo_100perc
from dpvd24.vw1sumario_desafio3_lote_na_mancha where perc_intersec<100; -- 20

SELECT cod_imovel, area_m2, n_celulas_intersec, perc_intersec, municipio
FROM dpvd24.vw1sumario_desafio3_lote_na_mancha;
```
Para analisar o resultado de forma numérica podemos fazer usar a VIEW vw1:

```
                 cod_imovel                  | area_m2  | n_celulas_intersec | perc_intersec |     municipio     
---------------------------------------------+----------+--------------------+---------------+-------------------
 RS-4322608-B3798EE3BE684D8E8D1A360D2EBF3EAE |    13013 |                  7 |         881.3 | Venancio Aires
 RS-4321303-3A16A225919D41E28F15FC869A2C0363 |     2552 |                  1 |         642.1 | Taquari
 RS-4321303-08BBB7078596465B828845E87B582146 |     3161 |                  1 |         518.2 | Taquari
 RS-4321303-A7FFB3A1D7A24238ACFE7EC834AF1036 |     7159 |                  2 |         457.7 | Taquari
 RS-4322004-8F4A2278F2BA4A63957D8DB9EBDEBE8C |     7505 |                  2 |         436.6 | Triunfo
 RS-4321303-2B76C904CD3E464A99F6CFCCFFD4194C |    13351 |                  3 |         368.2 | Taquari
 RS-4322608-96A429B2518349A6BA919294B4D2B808 |     8904 |                  2 |         368.0 | Venancio Aires
 RS-4321303-1A0122152A384255B6F4043D4F969EF4 |     4608 |                  1 |         355.6 | Taquari
 RS-4308805-EB16F0AF15B44DC196EBBAA9F288B2ED |     9273 |                  2 |         353.4 | General Camara
 RS-4322004-098A36067B2C4DB1BB6228C5D2E8A4DC |     4893 |                  1 |         334.9 | Triunfo
 RS-4321303-4DFB8CA652E64350931E5A33FA506C2C |     5011 |                  1 |         327.0 | Taquari
 RS-4308805-A133F350004342B98430768D6BF63E3D |     5018 |                  1 |         326.5 | General Camara
 RS-4322004-0D021603496F48E5B5ED3FCE7D6CBA0C |    10204 |                  2 |         321.1 | Triunfo
 RS-4321303-C6F0BEEA76174ECCB9BD6E7D41B4DB1D |     5116 |                  1 |         320.2 | Taquari
 RS-4321303-672B7DE0AF48460BBC412CBB69BCA425 |     5422 |                  1 |         302.2 | Taquari
 RS-4321303-F918403C73594D8E929A53E08366623A |     5490 |                  1 |         298.5 | Taquari
...
 RS-4322004-8AE005B19722460383D81E494247EA7C |  4619707 |                280 |          99.3 | Triunfo
 RS-4321303-3016826B1A2A47468689EA579A0C3256 |   280689 |                 17 |          99.2 | Taquari
 RS-4322004-5B704F2774F84242B91EA5CDEB229459 |    33016 |                  2 |          99.2 | Triunfo
 RS-4312401-09162640CE514952BB8C29CB684C0DDE |   264509 |                 16 |          99.1 | Montenegro
 RS-4321303-168C029D8CFF41E4B1F4CC3C742051CC |    16530 |                  1 |          99.1 | Taquari
 RS-4322004-2E94C72C287A4A2C8C52C303AAA1A757 |   132256 |                  8 |          99.1 | Triunfo
 RS-4322004-8790A4A22E44431DA49BDF2DCB71C731 |  2926486 |                177 |          99.1 | Triunfo
 RS-4306767-07E8E328013E494CA9B22BDD57ED70ED |   281287 |                 17 |          99.0 | Eldorado do Sul
 RS-4306767-94189CD8C6054A4B89977B6A9524D1D3 |  5462528 |                330 |          99.0 | Eldorado do Sul
 RS-4308805-0C042E09F2DD443987B74886C56F0BCB |   463507 |                 28 |          99.0 | General Camara
 RS-4308805-588AC7FEB414441BBE5AFE6DFDC9F362 |    49663 |                  3 |          99.0 | General Camara
 RS-4321303-3CCEF85B708742A4BCFC92A167E3E416 |   248151 |                 15 |          99.0 | Taquari
 RS-4322004-06179C311F0345C896D27F6AB5502AE7 |   132383 |                  8 |          99.0 | Triunfo
...
 RS-4318408-989C00400E1748F791D7B88A520E79FB | 14276393 |                 12 |           1.4 | Sao Jeronimo
 RS-4301107-586A7DBAC5414681AD27A8775A135A6E |  4076587 |                  3 |           1.2 | Arroio dos Ratos
 RS-4309308-8C2E74100B454C6D811FAC36B540EC6C |  6598508 |                  5 |           1.2 | Guaiba
 RS-4309308-47D2BFF448D74BA09010D92F5D39D9AC |  9749009 |                  6 |           1.0 | Guaiba
 RS-4301909-C2EF9426FFE74CE58DF3FA6CD7057D0C |  1787924 |                  1 |           0.9 | Barra do Ribeiro
 RS-4301909-970B74345CFB4A6FA93704E26307F7F0 |  4051492 |                  2 |           0.8 | Barra do Ribeiro
 RS-4301107-DC6D2ADAB3EA41BB9FACFF68AC20AC70 |  4613983 |                  2 |           0.7 | Arroio dos Ratos
 RS-4309308-802F03FEB7B74BCC96C90355582231ED |  3096305 |                  1 |           0.5 | Guaiba
 RS-4301107-F6C459EC6372454CB2BB7126A07C24F9 |  8378183 |                  2 |           0.4 | Arroio dos Ratos
```

FOTOS? usar perc_intersec como coloração e mancha vetorial no fundo.
