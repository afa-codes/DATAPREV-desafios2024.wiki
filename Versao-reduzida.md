Versão enxuta dos desafios, com dados reduzidos. Os dados principais virão de Roraima e Boa Vista, conforme escala. Os demais serão coadjuvantes conforme o tipo de teste, por exemplo a Mancha requer dados de RS e SC, e os testes de endereço no estado requerem vizinhanças de RR, ou sejam AM e PA.

## CNEFE reduzido

```sh
cd tmp; mkdir IBGE; cd ibge
wget --verbose https://dl.digital-guard.org/daff5251f48d
unzip daff5251f48d
unzip 13_AM.*; unzip 14_RR.*; unzip 15_PA.*; unzip 42_SC.*; unzip 43_RS.*
ls *.csv | wc -l  # if 5 ok! can remove zips
wc -l *.csv | awk '{a=a+ $1-1;} END {print a;}' # must be 32937086!
rm *.zip
echo "ok, pasta IBGE preparada para step02-ingest.sql"
```
Seguir passos de instalação do README, começando por step01.