# Notfall – Web-Prototyp

## Leitlinie
Krisenvorsorge und Erste Hilfe zuerst. Inhalte kurz, knapp, praktisch und möglichst lokal/offline verfügbar. AMOLED-Schwarz als Standard, datensparsam, ohne Werbung und Tracker.

## Offline / Online
- Lokale Inhalte, Checklisten, Notizen und Vorratsdaten bleiben im Browser auf dem Gerät.
- Wissensdatenbank erweitert: Erste Hilfe, Vergiftungsverdacht, Schlaganfall, Unterkühlung, Trinkwasser, Hygiene, Heizungsausfall und Informationsversorgung.
- Familien-Notfallplan mit Kontakten, Treffpunkten und Aufgaben.
- Lokaler JSON-Export und -Import für die Datensicherung (unverschlüsselt).
- Vorräte werden chargenweise mit Menge, Einheit, Lagerort und MHD oder Verbrauchsdatum erfasst; optionale Mindestbestände erzeugen eine Einkaufsliste.
- Optionale Browser-Erinnerungen prüfen fällige Daten beim Öffnen der App; zuverlässige Hintergrund-Erinnerungen folgen in der nativen Android-App.
- Online: amtliche Warnübersicht des Bundes (NINA/MoWaS), DWD, Open-Meteo, Hochwasserportal und OpenStreetMap.
- Kartenkacheln werden nicht dauerhaft gespeichert. Die Karte wird nur online aufgerufen.
- Open Food Facts / Barcode-Produktdaten sind nicht Bestandteil des Projekts.

## Quellen & Sicherheit
- BBK: https://www.bbk.bund.de/
- Warnmeldungen: https://warnung.bund.de/
- DRK Erste Hilfe: https://www.drk.de/hilfe-in-deutschland/erste-hilfe/
- Warnmeldungen sind dynamisch. Die App ersetzt nicht NINA, Cell Broadcast, Behördenanweisungen oder den Notruf.
- Medizinische Inhalte müssen vor einem produktiven Einsatz fachlich geprüft werden.
- Bei Trinkwasser gelten behördliche Anweisungen; Abkochen entfernt keine chemischen Verunreinigungen.

## GitHub Pages
Settings → Pages → Deploy from a branch → main / (root) → Save.

## Entwicklungsstand
Web-Prototyp v0.5. Keine echten personenbezogenen Daten eingeben: localStorage ist unverschlüsselt. Passwort/Biometrie, verschlüsselte Ablage, Supabase-Backup und zuverlässige native Hintergrund-Benachrichtigungen sind noch nicht umgesetzt.
