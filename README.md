# Strike City

Taktischer 3D-Team-Shooter im Browser (5 gegen 5), mit Kaufphase, Runden ohne Respawn und Übungsmodus gegen Bots.
Online-Modus über Firebase Realtime Database, Hosting über GitHub Pages.

## 1. Firebase einrichten (ca. 5 Minuten)

1. Auf https://console.firebase.google.com ein Projekt öffnen (oder ein neues anlegen, z. B. `strike-city`).
2. Links **Build → Realtime Database → Datenbank erstellen**. Standort: **europe-west1 (Belgien)**. Im **gesperrten Modus** starten.
3. Oben den Reiter **Regeln** öffnen, alles löschen, den Inhalt von `database.rules.json` einfügen und auf **Veröffentlichen** klicken.
4. Auf das Zahnrad → **Projekteinstellungen** → unten bei „Deine Apps“ auf **</>** (Web-App) klicken, einen Namen eingeben und registrieren.
5. Die angezeigte `firebaseConfig` kopieren und in `index.html` ganz oben bei `FIREBASE_CONFIG` eintragen.
   Wichtig: `databaseURL` muss dabei sein (z. B. `https://strike-city-default-rtdb.europe-west1.firebasedatabase.app`).
   Falls sie fehlt: in der Realtime Database oben die Adresse kopieren.

## 2. Auf GitHub Pages veröffentlichen

1. Auf GitHub ein neues Repository anlegen, z. B. `strike-city` (öffentlich).
2. `index.html` (mit eingetragener Firebase-Config) hochladen: **Add file → Upload files**.
3. **Settings → Pages → Branch: main / root → Save**.
4. Nach 1–2 Minuten ist das Spiel erreichbar unter `https://DEIN-NAME.github.io/strike-city/`.

## Spielen

- Einer klickt **Neuen Raum erstellen** und sagt den 4-Buchstaben-Code, die anderen geben ihn ein.
- Bis zu 10 Spieler, Teams werden automatisch verteilt.
- Ohne Firebase-Daten läuft nur der Übungsmodus gegen Bots.

## Gut zu wissen

- Der kostenlose Firebase-Tarif (Spark) reicht für Spiele mit Freunden. Bei vielen langen 10er-Runden kann das
  monatliche Datenlimit (10 GB Download) knapp werden – dann in der Firebase-Konsole unter „Nutzung“ nachsehen.
- Der `apiKey` in der Config ist kein Geheimnis, er darf in der öffentlichen Datei stehen. Geschützt wird die
  Datenbank durch die Regeln aus `database.rules.json`.
