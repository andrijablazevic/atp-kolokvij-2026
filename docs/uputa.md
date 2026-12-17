# Kako Pandocom pretvoriti Markdown datoteku u HTML

## Cilj
Pretvoriti Markdown datoteku u HTML datoteku pomoću Pandoca.

## Preduvjeti
- Pandoc je instaliran.
- Markdown datoteka `uputa.md` postoji u trenutnoj mapi.
- Terminal je otvoren u toj mapi.

## Koraci
1. Otvorite terminal.
2. Provjerite je li Pandoc instaliran:
```bash
pandoc --version
```
3. Pokrenite pretvorbu:
```bash
pandoc uputa.md -o uputa.html
```
4. Pričekajte da naredba završi.
5. Provjerite je li datoteka `uputa.html` nastala.

# Očekivani rezultat
U mapi se nalazi datoteka `uputa.html` s pretvorenim sadržajem iz `uputa.md`.
