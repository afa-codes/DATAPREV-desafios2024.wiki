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

...