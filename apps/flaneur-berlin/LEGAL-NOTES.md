# Flaneur: Berlin · Grundlage und Veröffentlichungsgrenzen

Stand: 01.12.2026. Informations-, Support- und Datenschutzwebsite zur App in
Vorbereitung. `status: published` bedeutet eine indexierbare Website nach
Merge und Deploy; keine App-Store-Verfügbarkeit oder Apple-Freigabe.

## Betreiberangaben

`config.json` ist eine unveränderte Kopie von `apps/health-export/config.json`
(gleiche Herausgeber). Diese stammt wiederum aus der öffentlichen
`apps/uebergabe/config.json`. Einzige Abweichung: `lastUpdated` = `2026-12-01`.
`appStoreURL` bleibt `null`; es gibt keinen Download-Button. Website- und
Support-Betreiber werden nicht mit der Verkäuferrolle im späteren
Store-Angebot gleichgesetzt.

## Produktangaben

Die Texte beruhen ausschließlich auf der Produktbeschreibung der App und wurden
stichprobenartig mit dem App-Quellcode abgeglichen:

- 16 kuratierte Spaziergänge durch Berliner Kieze; Karte mit Laufweg,
  nummerierten Stationen, Geschichten und Tipps. Nur Deutsch, iPhone,
  iOS 26.1 oder neuer, kostenlos ohne Käufe und Werbung.
- Audioguide: Aufnahmen vor der Veröffentlichung mit ElevenLabs erstellt und
  in der App enthalten. Die App sendet keine Daten an ElevenLabs.
  Wiedergabe im Hintergrund (`UIBackgroundModes: audio`).
- Standort: Zugriff „Beim Verwenden der App“
  (`NSLocationWhenInUseUsageDescription`), im Hintergrund nur während eines
  laufenden Spaziergangs (`UIBackgroundModes: location`). Nur auf dem Gerät,
  nicht gespeichert, nicht übertragen.
- Lokale Mitteilung bei Ankunft nur, wenn die App nicht aktiv ist
  (`ArrivalNotifier`). Keine Push-Mitteilungen.
- Fortschritt und Einstellungen nur in `UserDefaults`; Zurücksetzen pro
  Spaziergang („Fortschritt zurücksetzen“).
- Karte: Apple Karten (MapKit). „Route“ öffnet den Fußweg zur Station in
  Apple Karten (`openInMaps`, Modus zu Fuß). Apples Datenschutzbestimmungen
  gelten.
- Kein Konto, keine Analyse, kein Tracking, keine Drittanbieter-SDKs, kein
  eigener Server. Inhalte funktionieren offline.

Die Datenschutzseite entspricht dem App-Store-Datenschutzlabel
„Keine Daten erfasst“ (Data Not Collected). Ändert sich eines der obigen
Merkmale, müssen Datenschutz, Hilfe, Startseite und Label gemeinsam
aktualisiert werden.

## Mit Vergnügen

Viele Orte stammen aus den Kieztouren von Mit Vergnügen. Die Website nennt das
als Dank mit Link und sagt, dass Flaneur kein Angebot von Mit Vergnügen ist.
Eine Partnerschaft oder Zustimmung wird nicht behauptet.

## Offen

Store-Verkäufer, Store-URL und Veröffentlichungstermin der App stehen aus.
Technische Prüfung ist keine rechtliche Prüfung.
