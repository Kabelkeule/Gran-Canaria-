# Gran Canaria Karte

Interaktive Karte von Gran Canaria für eigene Ausflugsziele: filtern, abhaken, merken, bewerten, Notizen, Sortierung nach dem eigenen Standort und Navigation mit Google Maps. Abgleich in Echtzeit zwischen mehreren Telefonen.

## Einrichten

1. Repository kopieren und unter Settings → Pages „Deploy from a branch“ mit `main` wählen.
2. In Firebase ein Projekt mit Firestore Database (Produktionsmodus) anlegen.
3. Unter Authentication „E-Mail/Passwort“ einschalten und den Nutzer `wir@packliste.example` anlegen. Das Passwort ist der Zugangscode (mindestens 12 Zeichen).
4. Unter Firestore → Rules veröffentlichen:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null
        && request.auth.token.email == 'wir@packliste.example';
    }
  }
}
```

5. In `config.js` die eigene `firebaseConfig` eintragen. Diese Angaben sind öffentlich gedacht, den Schutz übernehmen Zugangscode und Regeln.

6. Beim ersten Öffnen eine JSON-Datei mit den eigenen Orten auswählen. Aufbau:

```
{"orte": [{"id": "p1", "n": "Name", "u": "Untertitel", "c": "s", "r": "Region", "d": "Dauer", "t": "Beschreibung", "la": 28.0, "lo": -15.5, "f": [], "s": 1}], "touren": []}
```

`c` ist die Kategorie: `s` Strand, `a` Aussicht, `n` Natur, `o` Orte, `k` Kultur, `f` Freizeit.

Orte, Touren, Haken, Bewertungen, Notizen und der Startort liegen nur in der Datenbank, nicht in diesem Repository.

Kartendaten: © OpenStreetMap-Mitwirkende. Küstenlinie: geoBoundaries (CC BY 4.0). Kartenbibliothek: Leaflet, Leaflet.markercluster.
