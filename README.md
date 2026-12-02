# Fotopress

PWA zum Komprimieren und Umwandeln von Fotos (JPEG / WebP / PNG) , Fotos als PDF (einzeln oder zusammengefasst) und zum Komprimieren von PDFs – läuft komplett lokal im Browser, auch offline.

**App:** https://lhrbst.github.io/fotopress/

iPhone: Link in Safari öffnen → Teilen → „Zum Home-Bildschirm“.

## PDF-Komprimierung

Jede Seite wird mit [pdf.js](https://github.com/mozilla/pdf.js) gerendert, als JPEG neu kodiert und mit [pdf-lib](https://github.com/Hopding/pdf-lib) zu einem neuen PDF zusammengesetzt (Stufen: 96 / 130 / 170 dpi). Ideal für Scans und bildlastige PDFs; Text ist danach nicht mehr markierbar. Wird eine Datei dadurch nicht kleiner, bleibt das Original erhalten.

Die Bibliotheken liegen unter `lib/` (pdf.js 6.2.108 Legacy-Build, Apache-2.0; pdf-lib 1.17.1, MIT).
