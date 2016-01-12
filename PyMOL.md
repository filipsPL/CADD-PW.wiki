# PyMOL - co jest czym?

## GUI Window

![pymol gui](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/window-gui.jpg)

- **File** - otwieranie, zapisywanie plików i sesji.
- **Wizard** - czarodzieje, np *pomiar odległości i kątów*

## Viewer window

### Menu górne

![pymol viewer](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/menu.png)

- **A** - Actions
- **S** - Show
- **H** - Hide
- **L** - Labels - etykiety
- **C** - Colors

#### Actions

![pymol viewer](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/menu-actions.png)

- **zoom, orient, center** - przybliża, centruje widok na wybranym obiekcie
- **preset** - predefiniowane widoki, np _pretty, publication, ligand sites_
- **align** - alignowanie = wyrównywanie dwóch obiektów, np dwóch białek.
- **rename object** - zmiana nazwy obiektu
- **duplicate object** - zduplikowanie obiektu
- **delete object** - usunięcie obiektu
- **hydrogens** - manipulacja wodorami - dodanie, usunięcie itp
- **remove waters** - usunięcie wód (H<sub>2</sub>O)

### Menu dolne

![pymol viewer](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/menu-dol.png)

- **Selecting** - co będzie zaznaczane podczas kliknięcia: reszty (residues), atoms (atomy), chains (łańcuchy)...
- **S** - pokaż sekwencję (interaktywne!)
- **F** Full screen

# Przydatne komendy

| co napisać | co to robi |
|-----|------|
|`fetch 5CF8` | Pobiera z bazy PDB strukturę o podanym kodzie|


## Look and feel

| co napisać | co to robi |
|-----|------|
|`bg_color white`|kolor tła - biały|
|`set transparency, 0.5`| przezroczystość|
|`ray`|raytracing|

## Inne

| co napisać | co to robi |
|-----|------|
|`png`|Zapisuje to co widać jako plik graficzny png|


## Zaawansowane
| co napisać | co to robi |
|-----|------|
|`cartoon loop`|Pocienia cartoon ([więcej przykładów](http://pymol.sourceforge.net/newman/user/S0260cartoons.html))|
|`label n. CA, "%s%s" % (resn, resi)` | dodanie etykiet do aminokwasów|
|`set stereo_mode, 10`<br />`stereo`|obraz 3D do oglądania w okularach niebiesko-różnowych ([inne przykłady](http://www.pymolwiki.org/index.php/Stereo_Mode))|

