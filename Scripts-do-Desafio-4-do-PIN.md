"**Desafio 4**" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

> Permitir identificação de lotes com 40% ou mais de sua área sobreposta a outro lote (overlaps). 

Pode ser um simplificação do [desafio-3 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-3---lotes-com-sobreposi%C3%A7%C3%A3o-relevante-entre-si). Portanto eliminaremos alguns inconvenientes dos dados brutos.

## Preparo vetorial e grade
Usaremos os lotes SICAR já preparados para o Desafio 3.

## Desafio
Para conferir a interseção entre lotes SICAR, basta confrontar "todos contra todos" numa varredura onde os pares de identificadores não se repitam, e a cada par conferir se alguma das células (gid) é compartilhada entre os dois polígonos (cod_imovel).

```sql
CREATE TABLE dpvd24.desafio4_lote_no_lote AS
 SELECT i1.gid, i1.cod_imovel AS cod_imovel1, i2.cod_imovel AS cod_imovel2,
        hbig_to_hex(i1.gid) AS code,     -- código científico
        hbig_to_32cep(i1.gid) AS code32, -- Novo CEP
        br_decode(i1.gid) AS geom
 FROM dpvd24.sicar_grid26 i1         -- imovel1
 INNER JOIN dpvd24.sicar_grid26 i2   -- imovel2
 ON i1.cod_imovel<i2.cod_imovel AND i1.gid=i2.gid
; -- 20789 rows in 0.5 seconds
```
Como os lotes SICAR foram modelados pelas células da grade nível 26 (128 metros de lado) os lotes menores e as interseções menores deixam de ser contempladas nesta escala, como podemos notar pela ilustração abaixo.

<img width="620" src="https://github.com/user-attachments/assets/6a95566c-aa33-46a2-ac71-d9e07195d5b1" />

Para modelar as áreas de interseção e os lotes menores, seria necessário uma resolução maior, sugere-se por exemplo nível 31.

Para fornecer o percentual de área em interseção é simples, tendo em vista que a área de todas as células do nível 26 é a mesma, de 16384 m2, o que pode ser confirmado por `br_cell_area(26)`. A VIEW abaixo fornece o cálculo de percentual por imóvel:

```sql
CREATE MATERIALIZED VIEW dpvd24.vw1_desafio4_lote_no_lote2 AS
  SELECT t.*, n_cells_imovel,
         round(100*n_cells_sobrepostas::float/n_cells_imovel) as perc_sobrep,
         orig.geom
  FROM ((                                                     
    SELECT cod_imovel1 as cod_imovel,
           COUNT(DISTINCT gid) n_cells_sobrepostas
    FROM dpvd24.desafio4_lote_no_lote 
    GROUP BY 1                                 
  ) t INNER JOIN (
    SELECT cod_imovel,
           COUNT(DISTINCT gid) n_cells_imovel
           -- , ST_UNION(geom) as geom
    FROM dpvd24.sicar_grid26
    GROUP BY 1
  ) s
  ON s.cod_imovel=t.cod_imovel
  ) INNER JOIN (
    SELECT DISTINCT cod_imovel, geom
    FROM dpvd24.t08simp_sicar
  ) orig
  ON orig.cod_imovel=t.cod_imovel
; --  1639 rows
```
Abaixo os vetores de polígonos SICAR originais, porém destacando apenas aqueles que apresentaram sobreposição na modelagem de grade, e o valor percentual é  `perc_sobrep` com o percentual de células sobrepostas correspondendo ao percentual de área.

<img width="620" src="https://github.com/user-attachments/assets/a71aede3-59ad-4f57-a59d-6f34a714aa4d" />

<img width="620" src="https://github.com/user-attachments/assets/f69401e7-9c7e-4a3e-baca-527ffd8665da" />

Os lotes SICAR com 100% são aqueles cuja geometria era a mesma, aparecem em marrom escuro por serem dois vermelhos.
