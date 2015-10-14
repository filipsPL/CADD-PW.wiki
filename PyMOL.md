# PyMol

## Getting pymol
### windows
[on windows](pymol-windows)

### Linux - dla prawdziwych bioinformatyków!

Instalacja niezbędnego oprogramowania:

1. Uruchamiamy konsolę

 - `apt-get install subversion python-numpy build-essential python-dev python-pmw libglew-dev`
 - `apt-get install freeglut3-dev libpng-dev libfreetype6-dev libxml2-dev`

1. nowy katalog: `mkdir pymol`; `cd pymol`
1. Pobranie źródeł: `svn co svn://svn.code.sf.net/p/pymol/code/trunk/pymol`
1. Kompilacja:
 1. ściągamy [ten plik](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/elementy/compile-pymol.sh) np tak: `wget https://raw.githubusercontent.com/filipsPL/CADD-PW/master/elementy/compile-pymol.sh`
 1. nadajemy mu prawo wykonalności: `chmod a+x compile-pymol.sh`
1. Uruchomienie pymola: `/opt/pymol-svn/pymol`

More info: [tutaj](http://www.pymolwiki.org/index.php/Linux_Install#Get_latest_source_from_SVN)


# Pocket finding

* To display the external surface of interior cavities and pockets, click on Setting →
Surface → Cavities & Pockets Only. 
* `show surface`
* By default, the cavity detection radius and cavity detection cutoff are set at 5 solvent radii
and 3 solvent radii, respectively. Adjust these settings to reveal potentially important
pockets and cavities of different sizes. 
* `set surface_color, orange`
* `set transparency, 0.2`

http://www.biochemistry.ucla.edu/biochem/Faculty/Hubbell/protocols/Displaying%20cavities%20with%20PyMOL.pdf

## Triki i tipsy
- http://www-cryst.bioc.cam.ac.uk/members/zbyszek/figures_pymol

