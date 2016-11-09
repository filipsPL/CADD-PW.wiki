
# MarvinSketch

![marvin logo](https://chemaxon.turbobytes.net/app/themes/chemaxon/images/chemaxon-logo.png)

> MarvinSketch allows users to quickly draw molecules through basic functions on the GUI and advanced functionalities such as sprout drawing, customisable shortcuts, abbreviated groups, default and user-defined templates and context-sensitive popup menus.

Program można pobrać za darmo (wymagana rejestracja) ze [strony producenta](https://www.chemaxon.com/download/marvin-suite/#mbeans) (Marvin Beans). Dostępne wersje na platformy Linux, Windows, Mac.

# Instalacja na zajęciach

### Sposób 1 - zalecany

* uruchamiamy terminal (Start - terminal) lub skrót klawiszowy `ctrl`+`alt`+`t`
* ściągamy MarvinBeans: `wget http://10.26.16.123/cadd/marvinbeans-16.10.31.0-linux_with_jre64.sh`
* uruchamiamy aktualizację: `bash marvinbeans-15.10.19.0-linux_with_jre64.sh`
* "Yes, update", "I accept the agreement", reszta bez zmian.
* pobieramy klucz licencyjny: `wget http://10.26.16.123/cadd/license.cxl`
* instalujemy klucz licencyjny `cp license.cxl ~/.chemaxon/`
* Uruchamiamy program klikając na ikonkę "MarvinSketch (64bit)" na pulpicie.

### sposób 2 - awaryjny

* uruchamiamy terminal (Start - terminal) lub skrót klawiszowy `ctrl`+`alt`+`t`
* Instalujemy javę: `sudo apt-get install openjdk-7-jre`
* tworzymy katalog: `mkdir marvin`
* `cd marvin`
* ściągamy marvina: `wget http://10.26.16.120/~wchem/MarvinBeans3.tar.gz`
* rozpakowujemy: `tar zxvf MarvinBeans3.tar.gz`
* `cd MarvinBeans3`
* Uruchamiamy program: `./MarvinSketch64`

## Chemaxon na widnowsach

* skopiować klucz licencyjny do `chemaxon\license.cxl`

# Pomoc

[MarvinSketch User's Guide](https://docs.chemaxon.com/display/marvinsketch/MarvinSketch+User's+Guide)