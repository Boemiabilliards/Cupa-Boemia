# Cupa Boemia — 8-Ball & 9-Ball

Site static pentru cele două discipline, cu rezultate și clasamente sincronizate prin Supabase.

## Fișiere
- `index.html` — pagina principală cu alegerea disciplinei
- `8ball.html` — pagina competiției 8-Ball
- `9ball.html` — pagina competiției 9-Ball
- `admin.html` — administrarea rezultatelor
- `app.js` — încărcare rezultate, clasamente, playoff și piramida finală
- `style.css` — stilurile site-ului, inclusiv adaptarea pentru mobil
- `boemia-logo.png`, `home-hero.jpg` — imaginile proiectului

## Piramida finală — Top 8
După calificarea celor 8 jucători, se completează tragerea la sorți în Administrare:
1. Alege disciplina și una dintre fazele `Piramidă — Sfertul 1–4`.
2. Selectează cei doi jucători conform tragerii la sorți și salvează scorul.
3. După înregistrarea sferturilor, semifinalele preiau automat câștigătorii: Sfertul 1 cu Sfertul 2, respectiv Sfertul 3 cu Sfertul 4.
4. Marea finală preia automat câștigătorii semifinalelor.

Fiecare meci eliminatoriu se înregistrează o singură dată. Dacă trebuie corectat, folosește butonul `Editează` din lista meciurilor, nu crea încă un rezultat pentru aceeași fază.

## Publicare
Încarcă toate fișierele din folderul `Cupa-Boemia-main` în același director al găzduirii site-ului. Nu schimba numele fișierelor și păstrează imaginile lângă paginile HTML.
