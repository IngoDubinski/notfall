# Notfall – Web-Prototyp

## Leitlinie
Krisenvorsorge und Erste Hilfe zuerst. Inhalte kurz, knapp, praktisch und möglichst lokal/offline verfügbar. AMOLED-Schwarz als Standard, datensparsam, ohne Werbung und Tracker.

## Offline / Online
- Lokale Inhalte, Checklisten, Notizen und Vorratsdaten bleiben im Browser auf dem Gerät.
- Optionaler Cloud-Abgleich im bestehenden Supabase-Projekt „Routine“: E-Mail-/Passwort-Anmeldung, einmalige Auswahl der Datenrichtung und anschließend automatische Synchronisierung nach Änderungen bzw. bei Wiederverbindung.
- Synchronisiert wird der persönliche App-Datenstand über `public.notfall_sync`; Row Level Security beschränkt Lese- und Schreibzugriff auf den angemeldeten Benutzer.
- Cloud-Synchronisierung ist derzeit ein Web-Prototyp: keine Ende-zu-Ende-Verschlüsselung. Keine besonders sensiblen Daten eintragen, bevor ein geeignetes Verschlüsselungskonzept ergänzt und geprüft wurde.
- Wissensdatenbank erweitert: Erste Hilfe, Vergiftungsverdacht, Schlaganfall, Unterkühlung, Trinkwasser, Hygiene, Heizungsausfall und Informationsversorgung.
- Familien-Notfallplan mit Kontakten, Treffpunkten und Aufgaben.
- Lokaler JSON-Export und -Import für die Datensicherung (unverschlüsselt).
- Vorräte werden chargenweise mit Menge, Einheit, Lagerort und MHD oder Verbrauchsdatum erfasst; optionale Mindestbestände erzeugen eine Einkaufsliste.
- Optionale Browser-Erinnerungen prüfen fällige Daten beim Öffnen der App; zuverlässige Hintergrund-Erinnerungen folgen in der nativen Android-App.
- Online: amtliche Warnübersicht des Bundes (NINA/MoWaS), DWD, Open-Meteo, Hochwasserportal und OpenStreetMap.
- Neue Wissensbibliothek mit Suche und Themenfiltern; Artikel werden mit Quellenlink angezeigt.
- Versorgungssuche: AEDs und ausdrücklich als Trinkwasser gekennzeichnete Stellen über OpenStreetMap/Overpass, zunächst im Umkreis von Dresden oder am freiwillig freigegebenen Gerätestandort.
- Zuletzt geladene Standortdaten werden lokal für eine Offline-Listenansicht gespeichert; Aktualitätsdatum und OSM-Hinweis werden angezeigt. Ein Karteneintrag garantiert keine Zugänglichkeit, Trinkwasserqualität oder Funktionsfähigkeit.
- Kartendarstellung und Kartenkacheln werden nur online geladen und nicht von der App gespeichert.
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
Web-Prototyp v0.7. Lokale Browserdaten und JSON-Backups sind unverschlüsselt. Der Cloud-Abgleich ist optional und nutzt Supabase Auth sowie RLS, bietet aber keine Ende-zu-Ende-Verschlüsselung. Passwort-/Biometrieschutz für lokale Inhalte, verschlüsselte Ablage und zuverlässige native Hintergrund-Benachrichtigungen sind noch nicht umgesetzt. Android-Anbindung ist noch nicht umgesetzt.
