# Schobebro · App-Websites

Ein gemeinsames Repository für eigenständige App-Websites. Jede App hat ihre eigene Startseite, Gestaltung, Navigation, Hilfe und Rechtstexte unter einem eigenen URL-Pfad. Es gibt keine gemeinsame App-Übersicht. **Dieses Repository enthält ausschließlich Website-Dateien; App-Quellcode bleibt in den jeweiligen privaten Repositories.**

- **Übergabe-Website:** https://schobebro.github.io/uebergabe/
- **Doppelpfad-Website:** https://schobebro.github.io/doppelpfad/
- **Claret-Website:** https://schobebro.github.io/claret/
- **Health-Export-Website:** https://schobebro.github.io/health-export/ (Veröffentlichung vorbereitet)
- **Flaneur-Berlin-Website:** https://schobebro.github.io/flaneur-berlin/ (Veröffentlichung vorbereitet)
- `https://schobebro.github.io/` leitet direkt zu Übergabe weiter.
- Weitere Websites werden unabhängig unter `/app-name/` ergänzt.

## Aufbau

```text
root/index.html            Weiterleitung zu Übergabe, keine gemeinsame Website
apps/
  claret/                  Eigenständige englische Website der Lern-App
  doppelpfad/              Eigenständige Website für das Offline-Rätselspiel
  uebergabe/
    app.json               Name, Beschreibung, URL-Pfad, Status, optional Dateiliste `files`
    config.json            Ausschließlich öffentliche Betreiberangaben
    config.example.json    Vorlage der erforderlichen Angaben
    site/                  HTML, CSS, JS und öffentlich freigegebene Bilder
scripts/
  build.py                 Gemeinsamer Builder, nur Python-Standardbibliothek
  tests/                   Prüfungen der Veröffentlichung und Dateiauswahl
.github/workflows/pages.yml
```

Die Website benötigt keinen Webserver mit eigener Anwendungslogik, kein Framework, keine Node-Abhängigkeiten und keine Zugangsdaten. Der Browser lädt keine externen Schriften oder Analyse-Skripte. Das Hosting selbst unterliegt den [Datenschutzhinweisen von GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Lokal ansehen

Voraussetzung: Python 3.10 oder neuer.

```sh
python3 -m unittest discover -s scripts/tests -v
python3 scripts/build.py
python3 -m http.server 4180 --bind 127.0.0.1 --directory build/site
```

Unter http://127.0.0.1:4180/uebergabe/ und http://127.0.0.1:4180/doppelpfad/ siehst du die eigenständigen App-Websites. Für die ausdrücklich markierte lokale Vorschau:

```sh
python3 scripts/build.py --preview
python3 -m http.server 4181 --bind 127.0.0.1 --directory build/preview
```

Die lokale Vorschau unter http://127.0.0.1:4181/uebergabe/ markiert alle Seiten als Vorschau. Der reguläre Build enthält ebenfalls alle fünf Seiten. Solange die Betreiberangaben noch unvollständig sind, bleiben Kontakt- und Rechtsseiten sichtbar als Entwurf gekennzeichnet und die gesamte App-Website trägt `noindex`. Die lokale Vorschau ist ein separates CI-Prüfartefakt.

## Aktueller Stand: Übergabe

`apps/uebergabe/app.json` steht auf `"status": "published"`. Die vollständige Website mit Start, Support, Datenschutz, Nutzungsbedingungen und Impressum enthält die angegebenen Betreiberanschriften und beide Kontaktadressen. Gemeinsame Verantwortung, Gmail, GitHub Pages, lokale Speicherung und Apple-Systemdienste sind beschrieben. [Grundlage und Betriebshinweise](apps/uebergabe/LEGAL-NOTES.md). Links und Assets bleiben innerhalb von `/uebergabe/`.

Das freigegebene Logo zeigt zwei Menschen bei einer Übergabe, deren Körper ein gemeinsamer U-Bogen verbindet. Die Bildmarke steht neben dem Namen im Kopf aller fünf Seiten und wird für Favicon und Apple-Touch-Icon verwendet. [Herkunft und übernommene Dateien](apps/uebergabe/BRAND.md).

Die öffentlichen Betreiber- und Datenschutzangaben werden in `apps/uebergabe/config.json` gepflegt:

| Feld | Öffentlich angezeigter Inhalt |
| --- | --- |
| `publisherName` | Rechtlich verantwortlicher Anbieter |
| `publisherPostalAddress` | Vollständige öffentliche Anschrift |
| `supportEmail` | Öffentliche Kontakt-E-Mail |
| `secondarySupportEmail` | Optional zweite öffentliche Kontakt-E-Mail |
| `supportMailProvider` | Tatsächlich verwendeter E-Mail-Dienst |
| `supportRetentionPolicy` | Aufbewahrung und Löschung von Support-Anfragen |
| `supportPrivacyDetails` | Anwendbare Rechtsgrundlage, Empfänger und Übermittlungen beim Support |
| `websitePrivacyBasis` | Zweck und anwendbare Rechtsgrundlage der Website-Verarbeitung |
| `applicablePrivacyRightsAndSupervisoryAuthority` | Anwendbare Datenschutzrechte und zuständige Aufsicht |
| `publicLegalDetails` | Weitere erforderliche Register-/Vertretungs-/Steuerangaben, sonst `null` |
| `copyrightHolder` | Optional abweichender Rechteinhaber, sonst Anbietername |
| `lastUpdated` | Datum der aktuellen Texte, `JJJJ-MM-TT` |
| `appStoreURL` | Optional für spätere App-Store-Verlinkung; aktuell kein Download-Button |

**Alle committed Dateien, einschließlich der Konfiguration, sind öffentlich.** Keine Zugangsdaten, Apple-Schlüssel, internen Review-Kontakte, Kundendaten oder privaten App-Sammlungen eintragen.

Erst wenn die Angaben und Texte zu Anbieter, App und Betrieb passen, `status` auf `published` setzen. `python3 scripts/build.py` prüft Vollständigkeit, Platzhalter, öffentliche Adressen, interne Dateien und Anker. HTML-Werte werden sicher escaped. Diese technische Prüfung ersetzt keine Prüfung der tatsächlichen Angaben und anwendbaren rechtlichen Anforderungen.

Die Seiten haben jeweils eigene direkte Adressen:

- Support: https://schobebro.github.io/uebergabe/support.html
- Datenschutz: https://schobebro.github.io/uebergabe/privacy.html
- Nutzungsbedingungen: https://schobebro.github.io/uebergabe/terms.html
- Impressum: https://schobebro.github.io/uebergabe/imprint.html

Solange der Status `draft` ist, zeigen Kontakt- und Rechtsseiten einen Entwurfshinweis. Fehlende E-Mail-Adressen sind keine anklickbaren Kontaktlinks. Die Texte müssen vor der Verwendung im App-Store-Release fertiggestellt werden.

## Aktueller Stand: Doppelpfad

`apps/doppelpfad/app.json` steht auf `"status": "published"`. Die Website
verwendet Doppelpfads Papierfarben, sein App-Icon und eine native Aufnahme aus
Version 1.0.0 (14). Sie enthält eine Produktseite, Spielhilfe mit aufklappbaren
Antworten, Support, Datenschutz, Nutzungsbedingungen und Impressum.

Die öffentlichen Betreiber- und Supportangaben entsprechen dem bestehenden
Company-Setup mit Leo und Felix. Die Datenschutztexte beschreiben Doppelpfads
lokale Spielstände, Wiederherstellungskopien und mögliche Betriebssystem-Sicherungen.
Eine App-Store-Verfügbarkeit oder ein Preis wird noch nicht angekündigt.
`published` bezieht sich auf die Website. Eine spätere App-Store-Verlinkung
wird nach Bestätigung der echten Store-Adresse ergänzt.

- Produkt: https://schobebro.github.io/doppelpfad/
- Support: https://schobebro.github.io/doppelpfad/support.html
- Datenschutz: https://schobebro.github.io/doppelpfad/privacy.html
- Nutzungsbedingungen: https://schobebro.github.io/doppelpfad/terms.html
- Impressum: https://schobebro.github.io/doppelpfad/imprint.html

[Gestaltung und Bildherkunft](apps/doppelpfad/BRAND.md) ·
[Grundlage der öffentlichen Texte](apps/doppelpfad/LEGAL-NOTES.md) ·
[Prüfnachweis](apps/doppelpfad/VERIFICATION.md)

## Aktueller Stand: Claret

`apps/claret/app.json` steht seit dem 26. September 2026 auf `"status": "published"`
(Board-Freigabe über Uwe): keine Entwurfshinweise, Seiten indexierbar. Claret ist eine unabhängige
Lern-App für die Level-2-Weinprüfung; Seitentexte sind Englisch. Die Seiten
entstehen im privaten App-Repository (`marketing/templates/`) und werden mit
`marketing/sync-website` hierher kopiert; Betreiberangaben kommen nur aus
`apps/claret/config.json`. Die öffentlichen Nicht-HTML-Dateien stehen in
`app.json` unter `files`.

- Produkt: https://schobebro.github.io/claret/
- Support: https://schobebro.github.io/claret/support.html
- Datenschutz: https://schobebro.github.io/claret/privacy.html
- Nutzungsbedingungen: https://schobebro.github.io/claret/terms.html
- Impressum: https://schobebro.github.io/claret/imprint.html

[Gestaltung, Bildherkunft und Abgleich](apps/claret/BRAND.md) ·
[Grundlage der öffentlichen Texte](apps/claret/LEGAL-NOTES.md)

## Aktueller Stand: Health Export

Fünf fertige deutsche Informationsseiten unter `/health-export/`;
`status: published` bereitet die Veröffentlichung nach Freigabe vor.
Die App ist noch nicht im App Store verfügbar. Geplant sind 0,99 € einmalig
in Deutschland; es gibt keinen Download-Button oder behaupteten Store-Preis.
Website-/Support-Betreiberangaben entsprechen dem bestehenden öffentlichen
Company-Setup. Verkäuferangaben der späteren App werden separat bestätigt.

Die Datenschutzseite beschreibt lesenden HealthKit-Zugriff, lokale Verarbeitung,
unverschlüsselte Tages-JSON/CSV, gewählte Dateianbieter, Synchronisierung,
Backups und Löschung. Apple-Abstimmung und Store-Voraussetzungen gehören
in die [Betriebsnotizen](apps/health-export/LEGAL-NOTES.md).
[Fertig geprüftes Veröffentlichungspaket und Live-Abnahme](apps/health-export/PUBLISHING.md)
· [Prüfnachweise](apps/health-export/VERIFICATION.md).
Ein Merge dieses Standes nach `main` veröffentlicht über den vorhandenen
Pages-Workflow. Bis zu Freigabe, Deploy und Live-Abnahme sind die Zieladressen
nur vorbereitet; lokale Builds belegen keine Veröffentlichung.

## Aktueller Stand: Flaneur: Berlin

Fünf deutsche Seiten unter `/flaneur-berlin/` für die kostenlose iPhone-App
mit 16 Kiez-Spaziergängen und Audioguide. `status: published` bereitet die
Veröffentlichung vor; erst der Merge nach `main` veröffentlicht. Die App ist
noch nicht im App Store verfügbar; es gibt keinen Download-Button.
Betreiberangaben sind eine Kopie der Health-Export-Konfiguration
(nur Standdatum neu). Die Datenschutzseite entspricht dem Label
„Keine Daten erfasst“: Standort nur auf dem Gerät, Fortschritt lokal,
kein Konto, keine Analyse, kein eigener Server.

- Support: https://schobebro.github.io/flaneur-berlin/support.html
- Datenschutz: https://schobebro.github.io/flaneur-berlin/privacy.html

[Gestaltung und Icon](apps/flaneur-berlin/BRAND.md) ·
[Grundlage der Texte](apps/flaneur-berlin/LEGAL-NOTES.md) ·
[Veröffentlichung und Live-Abnahme](apps/flaneur-berlin/PUBLISHING.md) ·
[Prüfnachweis](apps/flaneur-berlin/VERIFICATION.md)

## Weitere App hinzufügen

1. `apps/uebergabe/` als Ausgangspunkt nach `apps/meine-app/` kopieren.
2. In `app.json` `slug` auf `meine-app` setzen und Name/Beschreibung anpassen. `status` zunächst `draft` lassen. Der Slug muss dem Ordnernamen entsprechen; nur Kleinbuchstaben, Ziffern und Bindestriche sind erlaubt.
3. In `config.json` die öffentlichen Angaben passend zur App ergänzen. Die URLs leitet der Builder automatisch aus dem Slug ab.
4. Alle fünf HTML-Seiten, Bilder, Favicon und Rechtstexte tatsächlich auf die neue App anpassen. Insbesondere sind Angaben zu Datenspeicherung, Berechtigungen und Drittanbietern app-spezifisch.
5. Beide Builds prüfen und die Vorschau auf Desktop und Mobilgerät ansehen. Ohne Angabe gilt die Standardliste `APP_FILES` in `scripts/build.py`; eigene Assets nennt die App in `app.json` als Liste `files` (sichere relative Pfade, keine versteckten, `.json`- oder `.md`-Dateien). Seiten mit `<html lang="en…">` erhalten englische Entwurfs- und Vorschauhinweise und ein englisches Datum.
6. Auf `main` committen: die vollständige eigenständige Website liegt unter `/meine-app/`. Sobald alle Angaben und Texte fertig sind, `status` auf `published` setzen; die Entwurfshinweise entfallen nach erfolgreicher Validierung.

Es werden keine App-Kacheln, gemeinsame Navigation oder Querverlinkungen erzeugt. Alle relativen Links innerhalb einer App funktionieren unter ihrem Unterverzeichnis. Die Root-Weiterleitung bleibt ausdrücklich auf Übergabe gerichtet und ändert sich nicht automatisch, wenn eine weitere App hinzukommt.

## GitHub Pages

Repository: **Schobebro/schobebro.github.io**. In **Settings → Pages** ist **GitHub Actions** die Veröffentlichungsquelle. Die eigenständigen Websites teilen sich ausschließlich das Hosting unter `https://schobebro.github.io/`. `root/index.html` ist lediglich eine Weiterleitung.

Der Workflow **Websites · GitHub Pages**:

- prüft Tests und beide Builds bei jedem Push und Pull Request;
- stellt eine vollständige Vorschau für sieben Tage als Actions-Artefakt bereit;
- veröffentlicht bei Änderungen auf `main` oder manuellem Start auf `main` ausschließlich `build/site`;
- stoppt die Veröffentlichung, wenn eine als `published` markierte App unvollständige Angaben oder kaputte interne Links hat;
- kopiert nur ausdrücklich freigegebene Dateien, keine Konfigurationen, Skripte oder Quell-Dokumentation in den Website-Build;
- verwendet offizielle GitHub-Actions mit festgelegten Commit-SHAs und benötigt keine eigenen Secrets.

Pull Requests veröffentlichen nichts. Der Deploy-Job hat nur die zusätzlichen Rechte `pages: write` und `id-token: write`; der übrige Workflow liest lediglich Repository-Inhalte. Fehlgeschlagene Builds ersetzen die bisher veröffentlichte Website nicht.

[GitHub Pages: Websites für Organisationen](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages) · [Eigene Pages-Workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
