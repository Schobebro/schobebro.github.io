# Flaneur: Berlin · Prüfnachweis

Stand: 01.12.2026. Geändert: `apps/flaneur-berlin/**` und `README.md`.

## Tests

Befehl: `python3 -m unittest discover -s scripts/tests -v`

```text
Ran 17 tests in 0.303s

OK
```

## Builds

Befehle: `python3 scripts/build.py` und `python3 scripts/build.py --preview`. Beide Exit-Code 0.

```text
Website gebaut: …/build/site
Vorschau gebaut: …/build/preview
```

## Paketprüfung

Per Python-Standardbibliothek geprüft, beide Builds:

- Genau 8 Dateien unter `/flaneur-berlin/`: `index.html`, `support.html`, `privacy.html`, `terms.html`, `imprint.html`, `styles.css`, `assets/app-icon.png`, `.nojekyll`.
- Alle fünf Seiten: `lang="de"`, genau ein H1, keine unaufgelösten Platzhalter, kein `<script>`, keine externen Schriften.
- Regulärer Build: kein `noindex`, kein Entwurfshinweis, kein „Noch offen“; alle fünf Seiten in `sitemap.xml`. Vorschau-Build: alle Seiten `noindex`.
- `validate_config` akzeptiert die Konfiguration (Build mit `status: published` erfolgreich). `config.json` weicht von `apps/health-export/config.json` nur in `lastUpdated` ab.
- Externe Links per `curl` mit HTTP 200 geprüft: Mit Vergnügen, Apple Karten & Datenschutz (de), App Store & Datenschutz (de), App-Analyse & Datenschutz (de). Übrige externe Links sind identisch zu Health Export.
- `git diff --check` ohne Ausgabe.

## Produktabgleich

Datenschutz- und Hilfetexte stichprobenartig mit dem App-Quellcode abgeglichen: `NSLocationWhenInUseUsageDescription`, `UIBackgroundModes` (location, audio), lokale Mitteilung nur bei inaktiver App, `UserDefaults` für Fortschritt und Einstellung, „Fortschritt zurücksetzen“, „Route“ öffnet Apple Karten im Fußgängermodus. Keine Netzwerk- oder Analyse-SDKs gesucht oder behauptet über die Produktbeschreibung hinaus.

## Browser

Lokaler HTTP-Server auf `127.0.0.1`, danach beendet. Startseite im Dunkelmodus (Desktop) und Start-, Datenschutz- und Hilfeseite im Hellmodus bei 375 × 812 CSS-Pixeln sichtbar kontrolliert: `innerWidth = scrollWidth = 375`, keine horizontalen Überläufe. Browser-Emulation, keine Abnahme auf einem echten iPhone.

## Kontraste

Tinte auf Papier 17,22:1 · Nebentext hell 6,81:1 · Tinte auf Sonne 14,38:1 · Text dunkel 16,81:1 · Nebentext dunkel 8,00:1 · Fokus (Sonne) auf Dunkel 15,19:1. Sonne wird nie als Textfarbe auf hellem Grund verwendet.

## Grenzen

Keine Live-Abnahme (erst nach Merge und Deploy, siehe [PUBLISHING.md](PUBLISHING.md)). Keine rechtliche Prüfung, keine Apple-Freigabe, keine VoiceOver-Prüfung.
