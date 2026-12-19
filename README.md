# Stimmungs-Tagebuch

Tägliches Stimmungs- und Zyklustagebuch als installierbare Web-App (PWA).
Erfasst Zyklustag bzw. Pillentag, Schlaf, Medikamenteneinnahme (Tabletten × mg), Stimmung und optional Körperzeichen.

## Datenschutz
- Alle Einträge bleiben im Browser des Geräts (localStorage). Es gibt keinen Server, keine Konten, kein Tracking.
- Schriften und Icons liegen im Projekt selbst, es werden keine externen Dienste geladen.
- Daten verlassen das Gerät nur, wenn die Nutzerin die Zusammenfassung oder die Sicherung selbst kopiert.

## Aufbau
| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | Name, Farben und Icons für «Zum Home-Bildschirm» |
| `sw.js` | Offline-Unterstützung |
| `_headers` | Sicherheits-Header für Cloudflare Pages |
| `icons/`, `fonts/` | App-Icons und Schriften |

## Veröffentlichung
Cloudflare Pages ist mit diesem Repository verbunden. Jeder Push auf `main` wird automatisch veröffentlicht.
Build-Befehl: keiner. Ausgabeverzeichnis: `/`.

**Bei jeder Änderung** in `sw.js` die Nummer in `CACHE` erhöhen (z.B. `stimmung-v2`), damit installierte Apps die neue Version laden.

## Lokal testen
```
npx serve .
```
