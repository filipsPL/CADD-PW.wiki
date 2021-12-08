# PROJEKT

Celem projektu jest analiza danych dotyczących aktywności małocząsteczkowych inhibitorów białek. Dla [wskazanego na liście celu molekularnego](knime2021-targetsB) należy pobrać dane z bazy danych ChemBlDb (najlepiej IC50) i za pomocą platformy KNIME dokonać odpowiednich analiz. Analizy te mają pomóc odpowiedzieć na postawione niżej pytania:

# Pytania

1. Jaka jest statystyka aktywności (IC50 lub alternatywna miara, np Kd, Ki itp) dla tych związków? Jaka jest wartość średnia, minimalna, maksymalna? (:bulb: proszę wkleić screen odpowiedniej tabeli)
1. Czy aktywność tych związków jest skorelowana z innymi deskryptorami (proszę policzyć wszystkie dostępne - `descriptor calculation`)? (:bulb: _wykres 3D? inny wykres? inny rysunek?_ - proszę wkleić i opisać obserwację jednym krótkim zdaniem)
1. Ile cząsteczek zawiera fragment tiofenu? (:bulb: proszę wkleić screen początku tabeli wynikowej)
1. Jaka jest struktura 10 najaktywniejszych związków? (:bulb: _tabela - screenshot_)



:bulb: **UWAGI:**

- odpowiedzi proszę umieścić w [pobranym dokumencie](https://github.com/filipsPL/CADD-PW/raw/master/testy/CADD_2-knime.odt)
- proszę pamiętać o normalizacji struktur chemicznych
- do przygotowanego workflow proszę dodać adnotację (`new workflow annotation`) ze swoim imieniem, nazwiskiem, nr indeksu.
- W tabeli pobranej z bazy ChemblDb aktywność związku (czyli najczęściej IC50) znajduje się w kolumnie *STANDARD_VALUE*
- Dla wartości IC50 - im niższa wartość, tym związek jest bardziej aktywny. Proszę pamiętać przy sortowaniu wyników, wyłanianiu związków najbardziej aktywnych itp. Patrz [wpis na wiki](https://github.com/filipsPL/CADD-PW/wiki/S%C5%82owniczek#aktywno%C5%9B%C4%87-ic50-ec50-ki).

# Odpowiedzi

Odpowiedzi należy przysłać na adres:

![emajl](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/info/email.png)

Należy załączyć:
- dokument z odpowiedziami w formie dokumentu LibreOffice (lub PDF) 
- wyeksportowany obrazek workflow'u jako svg (file -> export to SVG)


:warning: po wysłaniu odpowiedzi, proszę skasować pliki tymczasowe z komputera (dokument tekstowy i svg).