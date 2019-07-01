# Liner2 action — poleval2019

## Description

Converts a set of annotated documents into a dataset in a format used in PolEval 2019 Task 2.

## Usage

### Default

```
./liner2-cli poleval2019 -i batch:ccl -f kpwr_dump_r240/index_phrases.list -t kpwr_dump_r240_poleval2019
```

index.tsv content
```
(...)
343918  00100505        Zachodniego Okręgu Administracyjnego    Zachodni Okręg Administracyjny
343922  00100505        portu lotniczego Wnukowo        port lotniczy Wnukowo
99653   00100505        Wnukowo Wnukowo
343923  00100506        Gramatyka kombinatoryczna       Gramatyka kombinatoryczna
303757  00100506        Chomsky'ego     Chomsky

(...)
```