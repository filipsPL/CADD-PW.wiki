# Przydatne komendy

| co napisać | co to robi |
|-----|------|
|`cartoon loop`|Pocienia cartoon ([więcej przykładów](http://pymol.sourceforge.net/newman/user/S0260cartoons.html))|
|`label n. CA, "%s%s" % (resn, resi)` | dodanie etykiet do aminokwasów|
|`set stereo_mode, 10`<br />`stereo`|obraz 3D do oglądania w okularach niebiesko-różnowych ([inne przykłady](http://www.pymolwiki.org/index.php/Stereo_Mode))|



# Inne, nie mniej ciekawe.

## Pocket finding

* To display the external surface of interior cavities and pockets, click on Setting →
Surface → Cavities & Pockets Only. 
* `show surface`
* By default, the cavity detection radius and cavity detection cutoff are set at 5 solvent radii
and 3 solvent radii, respectively. Adjust these settings to reveal potentially important
pockets and cavities of different sizes. 
* `set surface_color, orange`
* `set transparency, 0.2`

http://www.biochemistry.ucla.edu/biochem/Faculty/Hubbell/protocols/Displaying%20cavities%20with%20PyMOL.pdf

## Skrypty

`run /home/fstefaniak/sources/color_by_mutation_pymol.py`

## Triki i tipsy
- http://www-cryst.bioc.cam.ac.uk/members/zbyszek/figures_pymol


## APBS

- ustawić ścieżki do programów, np:
 - psize.py: `/usr/share/pdb2pqr/src/psize.py`
 - pdb2pqr.py: `/usr/share/pdb2pqr/pdb2pqr.py`
- Selection to use: nazwa makromolekuły
- `set grid`
- `run APBS`