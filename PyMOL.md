# PyMol - co jest czym?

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
### Menu dolne

![pymol viewer](https://raw.githubusercontent.com/filipsPL/CADD-PW/master/pymol/menu-dol.png)



# Przydatne komendy

| co napisać | co to robi |
|-----|------|
|`fetch 5CF8` | Pobiera z bazy PDB strukturę o podanym kodzie|
|`cartoon loop`|Pocienia cartoon ([więcej przykładów](http://pymol.sourceforge.net/newman/user/S0260cartoons.html))|
|`label n. CA, "%s%s" % (resn, resi)` | dodanie etykiet do aminokwasów|
|`set stereo_mode, 10`<br />`stereo`|obraz 3D do oglądania w okularach niebiesko-różnowych ([inne przykłady](http://www.pymolwiki.org/index.php/Stereo_Mode))|

