# KNIME - sprawdzian

Zadanie: skonstruować schemat wg poleceń:
- przeczytać dane aktywności związków na kinazę JAK1 z pliku [dostępnego tutaj](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/JAK/JAK1.txt).
- Odfiltrować kolumny tak, żeby zostały jedynie:
 - `CMPD_CHEMBLID` (identyfikator związku)
 - `CANONICAL_SMILES` (struktura w smiles)
 - `STANDARD_VALUE` (% inhibicji w 1uM)
- zmienić nazwy kolumn:
 - `CMPD_CHEMBLID` -> `ID`
 - `CANONICAL_SMILES` -> `smiles`
 - `STANDARD_VALUE` -> `Inhibicja JAK1 @1uM`
- policzyć parametry fizykochemiczne: logP, TPSA, MW (AMW)
- policzyć przenikalność przez barierę krew-mózg wg wzoru (_wzór wg J. Chem. Inf. Comput. Sci., Vol. 43, No. 6, 2003_): ![logBBB](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/KNIME/JAK/BBB.png)
 - :bulb: użyć węzła _math formula_
- policzyć pareto rank dla związków maksymalizując inhibicję JAK1 oraz minimalizując masę molową (AMW)


### Dla tych danych:
1) **zrobić wykres 3D**: TPSA / logP / AMW; pokolorować punkty wg inhibicji JAK1; rozmiar punktów wg logBB
 - wykres zapisać jako png

2) wybrać 10 najlepszych związków w rankingu pareto (:bulb: sorter - sort by - pareto rank - ascending; partitioning) 
 - dla nich wyznaczyć murcko scaffolds
 - zapisać wynik do PDFa
   - :warning: w Report Author wpisać swoje imię i nazwisko!

### Zaliczenie

Aaaaaaby zaliczyć sprawdzian, proszę wysłać mi:
