# CW Trainer – Version 0.1

## Inhalt
- `index.html`: Trainingsanwendung
- `manifest.webmanifest`: Installations-Metadaten
- `sw.js`: Offline-Caching

## Start zum Testen
Die App kann lokal über einen kleinen Webserver gestartet werden. Im Ordner:
`python -m http.server 8000`
Dann im Browser `http://localhost:8000` öffnen.

## Installation
Für die Installationsfunktion muss die App über HTTPS oder localhost bereitgestellt werden:
- Android: in Chrome öffnen → Menü → „App installieren“ / „Zum Startbildschirm hinzufügen“
- Windows: in Edge öffnen → App-Menü → „Diese Website als App installieren“

## Hinweis
Dies ist ein erster funktionsfähiger Prototyp. Die Trainingsdaten werden im lokalen Browser-Speicher abgelegt. Für die nächste Version sind Farnsworth-Abstand, gezieltere QSO-Datenerfassung, detaillierte Lernstatistik und ein echter Tagesplan vorgesehen.