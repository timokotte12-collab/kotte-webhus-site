# CMS-Markierungen

Texte, Preise und Kontaktdaten dieser Website werden im **Webhus Dashboard** gepflegt (Bereich *Website*). Beim Veröffentlichen ersetzt das Dashboard die markierten Stellen in `index.html` und lädt das Ergebnis hoch. Ohne Dashboard bleiben die Texte zwischen den Markierungen stehen, die Seite funktioniert also auch direkt aus diesem Ordner.

## Formate

| Markierung | Wirkung |
|---|---|
| `<!--cms:SCHLÜSSEL-->Text<!--/cms:SCHLÜSSEL-->` | Inhalt dazwischen wird ersetzt |
| `<a href="…" data-cms="href:contact.email_href">` | genannte Attribute bekommen neue Werte (mehrere mit `;` trennen) |
| `/*cms:contact.email*/'wert'/*/cms*/` | JavaScript-Zeichenkette wird ersetzt |

Schlüssel und Bausteintypen stehen im Dashboard in `server/site/content.js` (`BLOCKS`, `PACKAGE_DEFAULTS`). Preise kommen aus der Preisliste des Dashboards (dieselbe wie für Rechnungen).

## Regeln beim Bearbeiten von index.html

- Markierungen nicht löschen oder umbenennen. Fehlt eine, meldet das Dashboard beim Veröffentlichen „Markierung fehlt“ und bricht ab.
- Neue bearbeitbare Stellen: Markierung hier einfügen **und** im Dashboard in `BLOCKS` eintragen.
- Design, Layout und Skripte frei ändern, committen und pushen. Das Dashboard holt den Stand beim nächsten Update.

## Ablauf

1. Design oder Struktur ändern: hier bearbeiten → `git commit` → `git push`.
2. Texte oder Preise ändern: im Dashboard unter *Website*.
3. Online bringen: im Dashboard *Website › Veröffentlichen*. Holt den neuesten Commit, baut die Seite mit den Inhalten aus der Datenbank und lädt sie hoch.
