== CNEFE reduzido ==

```sh
cd tmp; mkdir ibge; cd ibge
wget --verbose https://dl.digital-guard.org/daff5251f48d
unzip daff5251f48d
unzip 13_AM.*; unzip 14_RR.*; unzip 15_PA.*; unzip 42_SC.*; unzip 43_RS.*
ls *.csv | wc -l  # if 5 ok! can remove zips
rm *.zip
```