# 1. Ankieta

Proszę o wypełnienie [krótkiej, anonimowej ankiety nt. zajęć](https://docs.google.com/forms/d/e/1FAIpQLSfbtIRKrxyeU_nMAKPDxQdLmvbO1FUC94GCVctPUASiIj76Qw/viewform?usp=sf_link).

=========

# 2. Zadania

Dla [wskazanej na liście struktury](pymol-kody-pdb) proszę:

- odnaleźć jej stronę w bazie PDB, zrobić i zapisać screenshot

W programie pymol wczytać strukturę a następnie:

- ustawić tło koloru **białego (white)**
- usunąć wodę ze struktury
- wyekstrahować ligand (jeśli mamy więcej niż jeden ligand to wybrać największy organiczny)
- ustawić reprezentację liganda: **spheres**
- reprezentacja białka: cartoon (kolor: **rainbow**)
- znaleźć wiązania wodorowe między ligandem a białkiem; zmienić ich kolor na widoczny (np niebieski)
- w białku pokazać (show lines) i podpisać (labels) aminokwasy, które tworzą wiązania wodorowe
- zmierzyć długość liganda (wybrać arbitralnie najbardziej oddalone od siebie atomy w ligandzie)
- ustalić **dwie** "ładne" pozy (takie, w których dobrze widać kieszeń wiązania oraz ligand), dla nich zrobić raytracing (`ray`) a rysunki zapisać jako `png`
- zmienić reprezentację białka na powierzchniową (surface) i wygenerować rysunek pokazujący całe białko w tej reprezentacji (również z raytracingiem).


# Pakiet do wysłania

- [x] screenshot z bazy pdb
- [x] trzy wygenerowane obrazki w formacie png

Treść maila powinna zawierać następujące informacje:

```
Imię, nazwisko:
Nr indeksu:
Kod białka:
```
- [x] Po wysłaniu pakietu proszę skasować wygenerowane pliki z komputera.

# Skróty klawiszowe

Zrzuty ekranu, okna lub obszaru:
-    Print Screen wykonuje zrzut ekranu.
-    Alt+Print Screen wykonuje zrzut okna.
-    Shift+Print Screen wykonuje zrzut zaznaczonego obszaru.

