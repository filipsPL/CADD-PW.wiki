# PyMol

## Instalacja na zajęciach

Instalacja niezbędnego oprogramowania:

1. Uruchamiamy terminal

 - `sudo apt-get install subversion python-numpy build-essential python-dev python-pmw libglew-dev`
 - `sudo apt-get install freeglut3-dev libpng-dev libfreetype6-dev libxml2-dev`

:information_source: po wykonaniu `sudo` program poprosi o hasło - należy je podać (hasło takie jak do logowania)

1. nowy katalog: `mkdir pymol`; `cd pymol`
1. Pobranie źródeł: `svn co svn://svn.code.sf.net/p/pymol/code/trunk/pymol`
1. Kompilacja:
 1. ściągamy [ten plik](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/elementy/compile-pymol.sh) np tak: `wget https://raw.githubusercontent.com/filipsPL/CADD-PW/master/elementy/compile-pymol.sh`
 1. nadajemy mu prawo wykonalności: `chmod a+x compile-pymol.sh`
 1. uruchamiamy tenże plik: `./compile-pymol.sh`


1. Uruchomienie pymola: `/opt/pymol-svn/pymol`

More info: [tutaj](http://www.pymolwiki.org/index.php/Linux_Install#Get_latest_source_from_SVN)

## (Instalacja na windows)
[windows](pymol-windows)
