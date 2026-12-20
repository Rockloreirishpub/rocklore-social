# Rocklore Social v5

## Neu in v5
- Mehrfachauswahl von Bildern und Videos.
- Stapelbearbeitung mehrerer Bilder mit dem aktuell gewählten Text-Wasserzeichen.
- Lokale Mediathek für exportierte Dateien (IndexedDB), mit erneutem Download auch nach einem späteren App-Start.
- Einzelbearbeitung und Export von Videos bleibt über den bisherigen Video-Workflow verfügbar.

## Installation / Update über GitHub Pages
Die Dateien `index.html`, `manifest.webmanifest`, `sw.js` und `README.md` in das Hauptverzeichnis des Repositorys hochladen und vorhandene Dateien ersetzen. Danach Änderungen committen. GitHub Actions veröffentlicht die Aktualisierung.

## Hinweise
- Die Mediathek wird lokal im Browser auf dem jeweiligen Gerät gespeichert. Browserdaten löschen oder App-Daten entfernen kann die Mediathek löschen. Für geräteübergreifende Synchronisierung ist ein Backend mit Benutzerkonten und Speicher erforderlich.
- Mehrfach-Stapelbearbeitung ist in dieser Version für Bilder verfügbar. Videos können ausgewählt und weiterhin einzeln bearbeitet/exportiert werden.
- Die Stapelbearbeitung verwendet den Text-Wasserzeichenstil; Logo-Masken und Logo-Kacheln werden im Einzelworkflow angewendet.
