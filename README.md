# Manhunt

Fangspiel mit GPS für Freunde: Manhunt und Eisfangen. Läuft im Browser und lässt sich installieren.

## So spielt ihr
1. Einer tippt auf **Spiel hosten**, legt auf der Karte das Feld fest, tippt auf **Weiter**, gibt dem Spiel einen Namen, wählt Modus und Vorlage (Kurz, Normal, Lang) und erstellt das Spiel. Feinheiten stehen unter **Erweitert**.
2. Die anderen scannen den QR-Code mit der Handykamera oder geben den 6-stelligen Code ein.
3. Der Host startet. Mindestens 2 Personen (mit Schiri 3).

## Fangen
- Der Fang-Knopf wird erst aktiv, wenn der Jäger ganz nah ist (5 m; bei ungenauem GPS bis höchstens 10 m).
- Der Läufer sieht „… hat versucht, dich zu fangen. Stimmt das?“ und einen QR-Code. Er lässt sich nicht wegtippen und verschwindet nach 15 Sekunden.
- Beim Jäger öffnet sich die Live-Kamera. Erst der gescannte Code zählt als Fang. Geht die Kamera nicht, tippt er die 4 Ziffern ein.

## Ping und Spielfeld
- Ping alle 15 Sekunden bis 20 Minuten, oder ganz aus. Die große Kachel unten links zählt herunter.
- Wer das Feld verlässt, bekommt Alarm und Vibration und hat 15 Sekunden. Danach ist er disqualifiziert; ein Läufer gilt als gefangen.

## Kisten und Power-ups
- **Münzkisten:** Näher als etwa 8 m herangehen. Die Anzahl ergibt sich aus Feldgröße und eingestellter Dichte (höchstens 60).
- **Läufer:** Tarnkappe (60 s nicht zu orten), Radar (20 s alle Jäger sehen), beim Eisfangen Frostschutz. Wer knapp entkommt, bekommt 10 Münzen.
- **Jäger:** Drohne (60 s Läufer in einem Kreis live), Spürnase (30 s Pfeil zum nächsten Läufer, danach 60 s Pause; Tarnkappe schützt davor).

## Einstellungen
Zahnrad oben rechts: Design (Klassisch, Mitternacht), Karte (Straßen, Nacht, Satellit), Vibrationsstärke, Ton, Tutorial, Testmodus.

## Standort und Vibration
- Die App fragt beim Start nach dem Standort. Android: „Beim Besuch der Website zulassen“ wählen. iPhone: „Erlauben“, dauerhaft unter Einstellungen → Apps → Safari → Standort.
- Du bist auf jeder Karte der blaue Punkt, der Kreis darum zeigt die Ungenauigkeit. „Aktualisieren“ misst neu.
- Eine Web-App bekommt den Standort nicht im Hintergrund. Bildschirm anlassen (die App hält ihn im Spiel wach).
- Vibration gibt es nur auf Android (Stärke in den Einstellungen). iPhones unterstützen sie im Browser nicht.

**Wichtig**
- Das Handy des Hosts ist der Server. Es bleibt an und die App offen. Lädt der Host neu oder schließt die App, ist die Runde weg.
- Alle brauchen Internet und Standort. GPS läuft nur bei eingeschaltetem Bildschirm, die App hält ihn wach.
- Der 5-m-Fang hängt vom GPS ab. Zwischen Häusern und unter Bäumen kann es länger dauern, bis der Knopf aktiv wird.
- Die Verbindung läuft über kostenlose öffentliche Vermittler (broker.emqx.io, ersatzweise test.mosquitto.org). Sie sind zum Testen gedacht und geben keine Garantie. Alle Nachrichten sind Ende-zu-Ende verschlüsselt; der Vermittler sieht nur unlesbare Daten und eure IP-Adressen.
- Alle Handys brauchen dieselbe Version (steht unten auf dem Startbildschirm).
- Positionen gehen an das Host-Handy. Jeder bekommt nur, was er im Spiel sehen darf. Name und Foto sehen die Mitspieler.

## Testmodus (allein mit Bots)
Startbildschirm → Zahnrad oben rechts → **Testmodus**.

## Auf GitHub Pages stellen
1. Repository anlegen. Mit GitHub Free muss es **öffentlich** sein. Jeder mit dem Link kann die Seite öffnen.
2. Diese 6 Dateien in die oberste Ebene hochladen (vorhandene überschreiben): `index.html`, `config.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`. Der Rest ist Quellcode.
3. Settings → Pages → „Deploy from a branch“ → `main`, `/ (root)` → Save.
4. Den Link in Chrome öffnen, Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

War die alte Version schon installiert: App vom Startbildschirm entfernen und neu installieren, damit Name und Icon stimmen.

## Google Maps
Der Schlüssel steht in `config.js` und ist damit öffentlich. Andere können ihn kopieren. Ein „Maps Demo Key“ erlaubt 100 Aufrufe pro Tag und ist nur zum Testen gedacht. Hängt ein Rechnungskonto am Schlüssel, beschränke ihn in der Google-Konsole auf deine `github.io`-Adresse. Ohne gültigen Schlüssel erscheint eine Platzhalter-Karte.

## Entwickeln (am Computer)
    npm install
    npm test          # Regeln, Lasttest mit 100 Bots
    npm run check     # Typprüfung
    npm run build     # baut index.html neu
    npm i -D playwright && npx playwright install chromium && npm run e2e

`src/` Spielregeln, `web/` Oberfläche und Verbindung, `test/` Tests.

Enthält jsQR (Apache-2.0) und qrcode-generator (MIT).
