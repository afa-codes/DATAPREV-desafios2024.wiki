"Desafio 1" conforme [Scripts 2026‐03 para rodar com afa_br_analitico](https://github.com/osm-codes/DATAPREV-desafios2024/wiki/Scripts-2026%E2%80%9003-para-rodar-com-afa_br_analitico). 

## Preparo
A tabela `dpvd24.t09filt_ibge_cnefe2022_point_ghs` original estava com inconsistências de fronteira, 
```SQL
DELETE FROM dpvd24.t09filt_ibge_cnefe2022_point_ghs 
WHERE cardinality( array_distinct(cod_municipio_list) )>1;
-- DELETE 229 rows
```
Com este UPDATE podemos incluir de volta as geometrias de ponto, e garantindo projeção compatível com o resto nas comparações vetoriais:
```sql
UPDATE dpvd24.t09filt_ibge_cnefe2022_point_ghs set geom = ST_Transform(
    ST_SetSRID(ST_PointFromGeoHash(gid_ghs9), 4326),
    10857
);
CREATE INDEX idx_t09filt_cnefe2022_gist
ON dpvd24.t09filt_ibge_cnefe2022_point_ghs
USING GIST (geom);
```