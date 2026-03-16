"**Desafio 4**" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

> Permitir identificação de lotes com 40% ou mais de sua área sobreposta a outro lote (overlaps). 

Pode ser um simplificação do [desafio-3 do Readme](https://github.com/osm-codes/DATAPREV-desafios2024?tab=readme-ov-file#desafio-3---lotes-com-sobreposi%C3%A7%C3%A3o-relevante-entre-si). Portanto eliminaremos alguns inconvenientes dos dados brutos.

## Preparo vetorial e grade
Usaremos os lotes SICAR já preparados para o Desafio 3.

## Desafio
...
```sql
CREATE TABLE dpvd24.desafio4_lote_no_lote AS
 SELECT p.gid, p.cod_imovel AS cod_imovel1, m.cod_imovel AS cod_imovel2,
        hbig_to_hex(p.gid) AS code,  -- código científico
        hbig_to_32cep(p.gid) AS code32, -- Novo CEP
        br_decode(p.gid) AS geom
 FROM dpvd24.sicar_grid26 p
 INNER JOIN dpvd24.sicar_grid26 m
 ON p.cod_imovel<m.cod_imovel AND p.gid=m.gid
; -- 20789 rows in 0.5 seconds
```
Com os lotes SICAR modelados pelas células da grade nível 26 a impressão que temos é que os resultados fazem sentido, mas poderiam ser um pouco melhores:
<img width="620" src="https://github.com/user-attachments/assets/6a95566c-aa33-46a2-ac71-d9e07195d5b1" />

para modelar as áreas de interseção e os lotes menores, seria necessário uma resolução maior.

