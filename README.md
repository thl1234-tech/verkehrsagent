# Verkehrsagent

Persönliche Web-App: beste Bus- und Bahnverbindung ab dem aktuellen Standort, mit Echtzeit-Verspätungen, Ausfällen und Störungsmeldungen.

- Daten: [Transitous](https://transitous.org) (MOTIS-API), Quellen: https://transitous.org/sources/
- Karte: © OpenStreetMap-Mitwirkende, Leaflet
- Auto: Google Maps JavaScript API und Routes API; Schlüssel in config.js, auf diese Website beschränkt
- Private, nicht-kommerzielle Nutzung. Lizenz: MIT

## Aufruf mit Ziel (für Siri-Kurzbefehl)

    https://<benutzername>.github.io/verkehrsagent/?ziel=Connewitz%20Kreuz&mittel=oepnv

## Stand

- Schritt 1: Bus und Bahn mit Echtzeit (fertig)
- Schritt 2: Siri-Kurzbefehl für Sprachsteuerung (fertig)
- Schritt 3: Auto mit Live-Verkehr (Google), Fahrrad (Transitous/OpenStreetMap) (fertig)
- Schritt 4: DB-Detaildaten, Hinweise bei Störungen
