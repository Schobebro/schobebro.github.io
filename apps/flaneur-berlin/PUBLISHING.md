# Flaneur: Berlin · Veröffentlichung

Stand: 01.12.2026. Branch `flaneur-berlin-website`, Pull Request gegen `main`.
Der PR veröffentlicht nichts. Ein Merge nach `main` veröffentlicht über den
vorhandenen Pages-Workflow die fünf Seiten unter `/flaneur-berlin/`.

## Adressen für App Store Connect

Nach Merge und erfolgreichem Deploy:

- Datenschutzrichtlinie: https://schobebro.github.io/flaneur-berlin/privacy.html
- Support: https://schobebro.github.io/flaneur-berlin/support.html
- Marketing (optional): https://schobebro.github.io/flaneur-berlin/

Weitere Seiten:

- https://schobebro.github.io/flaneur-berlin/terms.html
- https://schobebro.github.io/flaneur-berlin/imprint.html

## Live-Abnahme nach Merge

Den Deploy-Lauf auf `main` bis zu erfolgreichem `Publish GitHub Pages`
verfolgen. Dann alle fünf Adressen abrufen:

```sh
for page in "" support.html privacy.html terms.html imprint.html; do
  curl --fail --show-error --silent -o /dev/null -w "%{http_code} $page\n" \
    "https://schobebro.github.io/flaneur-berlin/$page"
done
```

Alle fünf müssen HTTP 200 mit Flaneur-Inhalt liefern, ohne Entwurfshinweis
und ohne `noindex`. Erst danach die Adressen in App Store Connect eintragen.
Nach Erscheinen der App `appStoreURL` in `config.json` setzen und den Hinweis
„Noch nicht im App Store verfügbar“ auf Start- und Nutzungsseite ersetzen.
