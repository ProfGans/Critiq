# Critiq · Dein Film- und Serientagebuch

[Downloadseite](https://profgans.github.io/Critiq/) · [Windows x64](https://github.com/ProfGans/Critiq/releases/latest/download/Critiq-Windows.zip) · [Android](https://github.com/ProfGans/Critiq/releases/latest/download/Critiq-Android.apk) · [Änderungen](https://github.com/ProfGans/Critiq/releases)

Bewerte Filme, Serien, Staffeln und Folgen. Gestalte dein Profil und verfolge deine Jahresziele.

## Neu in Critiq 4.3.0

- Unter „Entdecken“ lädt Critiq beim Scrollen automatisch weitere Filme und Serien. „Zum Filmmix“ führt zu Filmen aus unterschiedlichen Jahrzehnten.
- Das mobile Menü zeigt nach dem Scrollen und erneuten Öffnen wieder alle Ordner.
- Ab dieser Version startest du künftige Updates direkt im Update-Hinweis.

## Critiq 4.2.1

Neue Bewertungen verwenden wieder allgemeine Kategorien für Filme, Serien oder Spiele. Das Genre ändert die Gewichtung nicht mehr. Gespeicherte Bewertungen bleiben erhalten. Eigene Vorlagen für Filme und Serien kannst du weiterhin manuell auswählen.

## Critiq 4.2.0

- Durchsuche die Besetzung nach Namen und Rollen. In der Filmografie zeigt „Auftritte nach Folge“, in welchen Folgen eine Person bei TMDB gelistet ist.
- Vergleiche Filme und Serien getrennt. Für den Seriendurchschnitt zählt jede Serie einmal.
- Verfolge Spin-offs und Prequels in verknüpften Filmreihen. Vergleiche unter „Statistiken → Filmreihen“ Fortschritt, persönliche Noten und Wiedergabezeit.

![Critiq mit Beispieldaten](profil.png)

Unter Windows die ZIP vollständig entpacken und critiq.exe öffnen. Unter Android die APK installieren. Für die Suche einen eigenen [TMDB-Lesezugriffstoken](https://www.themoviedb.org/settings/api) in den Einstellungen speichern.

## Konto und Synchronisierung

Ohne Anmeldung bleibt die Bibliothek lokal. Unter „Mein Profil“ im Hauptprofil kannst du ein Konto erstellen. Bestätige deine E-Mail und melde dich auf beiden Geräten mit demselben Konto an. Critiq synchronisiert deine Sammlung dann über Supabase. Beim Abmelden bleibt die lokale Kopie erhalten.

## Updates

Ab 3.4 prüft Critiq beim Start auf Updates und lädt signierte Pakete automatisch, wenn du diese Funktion aktiviert hast. Von 4.2.1 aus wählst du unter „Einstellungen → App-Updates“ die Installation. Schließe unter Windows die alte Version und starte die markierte critiq.exe. Passe deine alte Verknüpfung bei Bedarf an. Ab 4.3.0 startet Windows die neue Version mit „Aktualisieren & neu starten“. Android verlangt eine Systembestätigung. Bei älteren Versionen ohne Updater nutze die Downloadlinks. Die Datei update.json liest die App selbst.

Vor jedem Update eine Sicherung erstellen. Dieses Repository enthält die Downloadseite und fertige Versionen. Der Quellcode der App bleibt privat.