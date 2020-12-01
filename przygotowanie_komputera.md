## Terminal

- uruchamiamy terminal (Start -> terminal) lub klawiszami <kbd>ctrl</kbd>+<kbd>alt</kbd>+<kbd>t</kbd>

## 1. Nowy użytkownik

- dodajemy nowego użytkownika:
  - `sudo adduser --gecos CADD2020 cadd2020`
  - Na pierwsze pytanie o hasło (password for...), wpisujemy: bieżące hasło
  - ustawiamy hasło dla użytkownika (Enter new UNIX password): **cadd2020**
  - i jeszcze raz to samo (Retype new UNIX password):  **cadd2020**
- ustawiamy parametry konta: `sudo adduser cadd2020 sudo`


## 2. Instalacja pymola

- `apt update`
- `apt install pymol` (jeśli są jakieś pytania, to potwiedzać `y`)


## 3. Uruchamianie pymola

- W terminalu wpisać `pymol` i enter.