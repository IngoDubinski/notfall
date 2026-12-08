# Notfall – Web-Prototyp

## Leitlinie
Krisenvorsorge und Erste Hilfe zuerst. Inhalte kurz, knapp, praktisch und möglichst lokal/offline verfügbar. AMOLED-Schwarz als Standard, datensparsam, ohne Werbung und Tracker.

## Offline / Online
- Lokale Inhalte, Checklisten, Notizen und Vorratsdaten bleiben im Browser auf dem Gerät.
- MHD-Prüfung derzeit beim Öffnen der App; echte Android-Push-Erinnerungen folgen in der nativen App.
- Online: amtliche Warnübersicht des Bundes (NINA/MoWaS), DWD, Open-Meteo, Hochwasserportal und OpenStreetMap.
- Kartenkacheln werden nicht dauerhaft gespeichert. Die Karte wird nur online aufgerufen.
- Open Food Facts / Barcode-Produktdaten sind nicht Bestandteil des Projekts.

## Quellen & Sicherheit
- BBK: https://www.bbk.bund.de/
- Warnmeldungen: https://warnung.bund.de/
- DRK Erste Hilfe: https://www.drk.de/hilfe-in-deutschland/erste-hilfe/
- Warnmeldungen sind dynamisch. Die App ersetzt nicht NINA, Cell Broadcast, Behördenanweisungen oder den Notruf.
- Medizinische Inhalte müssen vor einem produktiven Einsatz fachlich geprüft werden.

## GitHub Pages
Settings → Pages → Deploy from a branch → main / (root) → Save.

## Entwicklungsstand
Web-Prototyp v0.2. Keine echten personenbezogenen Daten eingeben: localStorage ist unverschlüsselt. Passwort/Biometrie, verschlüsselte Ablage, Supabase-Backup und native Push-Benachrichtigungen sind noch nicht umgesetzt.
