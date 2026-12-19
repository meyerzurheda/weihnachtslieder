# Weihnachtslieder für Trompete

16 Weihnachtslieder als Notenblätter: Melodie für Trompete in B mit Liedtext, darunter eine einfache Basslinie.

**Ansehen:** https://meyerzurheda.github.io/weihnachtslieder/

## Aufbau

Eine statische Seite ohne Build-Schritt:

- `index.html` – die ganze Seite
- `scores/` – Noten als SVG, je Lied eine breite (`-wide`) und eine schmale Fassung fürs Handy (`-narrow`)
- `fonts/` – Alegreya und Playfair Display, lokal eingebunden, damit keine Anfragen an Google gehen (Lizenz: SIL Open Font License, siehe `OFL-*.txt`)

Lokal ansehen: `index.html` im Browser öffnen.

## Veröffentlichen

GitHub Pages liefert den Branch `main` direkt aus. Jeder Push auf `main` aktualisiert die Seite.
