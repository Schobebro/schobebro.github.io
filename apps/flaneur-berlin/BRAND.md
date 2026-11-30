# Flaneur: Berlin · Gestaltung und Assets

Stand: 01.12.2026. Eigenständige deutsche Website im Stil der App. Keine externen Schriften, Skripte oder Tracker.

- Eine Akzentfarbe „Sonne“ `#FFE45E`. Sie ist immer Fläche, nie Textfarbe auf hellem Grund. Text auf Sonne ist immer Tinte.
- Tinte `#16150F` für Text, Papier `#FAF8F2` als Hintergrund. Dunkelmodus: Hintergrund `#0E0E0C`, Text `#F2EFE6`; die Sonne bleibt.
- Überschriften in der Systemschrift, Gewicht 900, enge Laufweite. Kleine Rubriken in Monospace, Großbuchstaben, nummeriert („N° 01 — Spaziergänge“). Fließtext in einer Serifenschrift aus dem System.

Das Icon stammt aus dem privaten App-Asset-Katalog (`Cities/berlin/Assets.xcassets/AppIcon.appiconset/icon-1024.png`). Es ist mit `sips -Z 512` auf 512 × 512 Pixel verkleinert und liegt als `site/assets/app-icon.png`. Es dient als Bildmarke, Favicon und Apple-Touch-Icon. Der Asset-Katalog selbst wird nicht übernommen. Es gibt keine App-Screenshots auf der Website.

Die öffentliche Nicht-HTML-Dateiliste in `app.json` enthält genau `styles.css`, `assets/app-icon.png` und `.nojekyll`.
