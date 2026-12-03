# Vorzeigeseite CV Canvas (statisch)

Inhalt: `index.html`, Ordner `img/` (Screenshots von Version 0.1.11, Beispiel-Lebenslauf), Ordner `fonts/` (Libre Franklin, selbst gehostet, keine Anfrage an Google), `.nojekyll`.

## Veröffentlichen mit GitHub Pages (Repo cv-canvas-releases)
1. Den Ordner `docs/` in das Wurzelverzeichnis des Repos legen (Pfade in der Seite sind relativ, es klappt auch unter `/cv-canvas-releases/`).
2. Commit und Push auf `main`.
3. Repo, Settings, Pages: Source = "Deploy from a branch", Branch = `main`, Ordner = `/docs`. Nicht den Wurzelordner wählen.
4. Nach ein bis zwei Minuten: https://pott-kontorei.github.io/cv-canvas-releases/

Voraussetzung: Das Repo ist öffentlich (kostenloses Pages).

## Vor der Veröffentlichung ersetzen
In `index.html` nach `[KONTAKT`, `[IMPRESSUM` und `[DATENSCHUTZ` suchen und durch echte Angaben bzw. Links auf Impressum und Datenschutzerklärung ersetzen. Die Texte selbst klärst du mit deinem Berater.

## Hinweise
- Die Seite ist bis 1120 px Inhaltsbreite ausgelegt. Auf breiten Bildschirmen bleibt der Inhalt so breit und es kommt links und rechts nur Rand.
- Nicht in den Suchmaschinen erscheinen (optional): in `<head>` die Zeile `<meta name="robots" content="noindex">` ergänzen.
- Die Schrift Libre Franklin steht unter der SIL Open Font License; bei Weitergabe die Lizenz beilegen.
- Der Update-Feed der App liegt im selben Repo: nur `docs/` anfassen, Repo nicht umbenennen und nicht auf privat stellen.
