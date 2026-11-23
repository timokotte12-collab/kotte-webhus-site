KOTTE DAT WEBHUS - Website
==========================

Inhalt
- index.html            komplette Website (Start, Leistungen, Ablauf, Über mich, Kontakt, Impressum, Datenschutz)
- beispiele/            drei Beispiel-Websites, die sich per Klick auf die Referenz-Kacheln als Popup öffnen
- fonts/                alle Schriftarten lokal (woff2), keine Verbindung zu Google Fonts
- bilder/timo.jpg       Porträt für die Seite "Über mich"

Wichtig: Die Ordner "beispiele", "fonts" und "bilder" müssen neben index.html liegen.
Die Website braucht KEINE Internetverbindung zu Fremdservern: Schriften und CSS sind lokal eingebunden.

Online stellen
- Den kompletten Inhalt (index.html und die drei Ordner) ins Hauptverzeichnis von kotte-webhus.de hochladen.
- HTTPS (SSL-Zertifikat) beim Hoster aktivieren. Die Datenschutzerklärung setzt das voraus.

Vor dem Livegang erledigen (Rechtstexte)
1. Datenschutz, Abschnitt 3: Name und Sitz des Hosting-Anbieters sowie die Speicherdauer der Logfiles eintragen
   (in index.html nach "Name und Sitz des Hosting-Anbieters" suchen, gelb markierte Stellen).
2. Mit dem Hosting-Anbieter einen Auftragsverarbeitungsvertrag (AVV, Art. 28 DSGVO) abschließen.
   Die meisten Hoster bieten ihn im Kundenbereich als Klick-Vertrag an.
3. Wenn du später einen Formular-Dienst (Formspree, Netlify Forms o. ä.), Karten, Videos, Analyse oder
   Cookies einbaust: Datenschutzerklärung anpassen (Abschnitte 5, 6, 8) und ggf. Einwilligung einholen.
4. Rechtstexte einmal von einer Fachperson (IT-Recht-Kanzlei, Anwalt) prüfen lassen. Sie sind sorgfältig
   erstellt, ersetzen aber keine Rechtsberatung.
5. Gewerbeanmeldung und Anmeldung beim Finanzamt (Fragebogen zur steuerlichen Erfassung) nicht vergessen.

Weitere Anpassungen
- Bilder: nach "Hier eigenes Bild einfügen" suchen (Hero, Referenzen). Dort steht jeweils eine auskommentierte <img>-Zeile.
- Beispiele: Die drei Beispiel-Seiten sind frei erfundene Entwürfe. Ersetze sie, sobald du echte Referenzen hast.
- Kontaktformular: erstellt eine fertige E-Mail (mailto) bzw. kopierbaren Text und überträgt nichts an einen Server.

Inhalte und Veröffentlichen (seit 11/2026)
- Texte, Preise, Kontaktdaten und ein Hinweis-Banner werden im Webhus Dashboard gepflegt (Bereich "Website").
- Das Dashboard baut daraus die fertige Seite und lädt sie hoch. Details: cms/README.md
- Dieser Ordner ist ein eigenes Git-Repository. Design-Änderungen hier committen und pushen,
  dann im Dashboard "Veröffentlichen" klicken.

Technik
- Tailwind CSS (fertig gebaut, inline), lokale Schriften (Inter, Bricolage Grotesque, JetBrains Mono u. a.)
- Lucide-Icons als Inline-SVG, kein weiteres Framework, kein Tracking, keine Cookies
- Seitenwechsel über URL-Hash (#home, #leistungen, #ablauf, #ueber-mich, #kontakt, #impressum, #datenschutz)
