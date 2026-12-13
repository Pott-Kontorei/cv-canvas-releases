# Nordstern: cv-canvas-releases

Jede Aussage nennt ihre Quelle im Repo. Quellen: `README.md` (Commit b702220), `docs/README-SEITE.md` und `docs/index.html` (Commit 346c3b9, geändert in c11135f). Es gibt kein PLAN, PRD, PROJECT_STATE oder CLAUDE.md im Repo.

## Zweck
Das Repo ist die öffentliche Auslieferungsseite von CV Canvas: eine statische Vorzeigeseite (GitHub Pages, Ordner `docs/`) und der Update-Feed der App. (Quelle: `docs/README-SEITE.md`, Abschnitte "Veröffentlichen" und "Hinweise")

Die Seite stellt CV Canvas vor, eine Desktop-App für Mac und Windows, mit der man einen Lebenslauf aus Bausteinen baut, auf jede Anzeige anpasst und vor dem Export prüfen lässt. Die Vorgabe der App: ATS-tauglich bleiben und zugleich Recruiter und Hiring Manager ansprechen. (Quelle: `docs/index.html`, Abschnitte "Warum es das gibt" und Kopfbereich)

## Zielgruppe
- Interessenten und Tester der Closed Beta, die sich über die App informieren und Kontakt aufnehmen. (Quelle: `docs/index.html`, "Closed Beta, noch nicht öffentlich", "Interesse an der Beta?")
- Die installierte App, die den Update-Feed in diesem Repo liest. (Quelle: `docs/README-SEITE.md`, letzter Hinweis)

## Erfolgskriterien (prüfbar)
1. Die Seite ist unter https://pott-kontorei.github.io/cv-canvas-releases/ erreichbar (Pages: Branch `main`, Ordner `/docs`). (Quelle: `docs/README-SEITE.md`, Schritte 3 und 4)
2. In `docs/index.html` steht keiner der Platzhalter `[KONTAKT`, `[IMPRESSUM`, `[DATENSCHUTZ`; sie sind durch echte Angaben bzw. Links ersetzt. (Quelle: `docs/README-SEITE.md`, "Vor der Veröffentlichung ersetzen")
3. Das Repo ist öffentlich und heißt weiter `cv-canvas-releases`, damit der Update-Feed der App erreichbar bleibt. (Quelle: `docs/README-SEITE.md`, letzter Hinweis)
4. Die Seite lädt keine externen Schriften oder Anfragen an Google; Schrift und Bilder kommen aus `docs/fonts/` und `docs/img/`. (Quelle: `docs/README-SEITE.md`, "Inhalt")
5. Versions- und Datumsangabe der Seite stimmen mit den Screenshots überein (derzeit 0.1.11, Stand 03.12.2026). (Quelle: `docs/README-SEITE.md` "Screenshots von Version 0.1.11"; `docs/index.html`, "Stand und Ausblick")

## Abgrenzung
- Kein Quellcode der App in diesem Repo; nur `docs/` wird angefasst. (Quelle: `docs/README-SEITE.md`, letzter Hinweis)
- Keine Web-Fassung der App; sie ist nur Desktop. (Quelle: `docs/index.html`, "Nur Desktop, keine Web-Fassung")
- Rechtstexte (Impressum, Datenschutz) schreibt dieses Repo nicht selbst; sie werden mit dem Berater geklärt. (Quelle: `docs/README-SEITE.md`)
- Die Seite verspricht keine Aussage zum Ranking in Bewerbersystemen. (Quelle: `docs/index.html`, "Passt zur Anzeige?", "Näherung, keine Aussage zum Ranking")

## Offen (aus den Quellen nicht ableitbar)
- Format, Pfad und Veröffentlichungsweg des Update-Feeds: im Repo steht nur, dass er "im selben Repo liegt" (`docs/README-SEITE.md`), aber keine Datei dazu.
- Messgrößen und Dauer der Closed Beta, Zahl der Tester und Termin für die Öffnung.
- Ob die Seite in Suchmaschinen erscheinen soll (`noindex` ist laut `docs/README-SEITE.md` "optional").
- Echte Kontaktangabe, Impressum und Datenschutz (Platzhalter in `docs/index.html`).
- Wer das Repo pflegt und wie Releases hier ankommen; keine Aussage in den Quellen.
