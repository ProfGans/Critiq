# Critiq · Dein Film- und Serientagebuch

[Downloadseite](https://profgans.github.io/Critiq/) · [Windows x64](https://github.com/ProfGans/Critiq/releases/latest/download/Critiq-Windows.zip) · [Android](https://github.com/ProfGans/Critiq/releases/latest/download/Critiq-Android.apk) · [Änderungen](https://github.com/ProfGans/Critiq/releases)

Bewerte Filme, Serien, Staffeln und Folgen. Gestalte dein Profil und verfolge deine Jahresziele.

## Neu in Critiq 4.2.1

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

Von 3.1 aus installierst du die aktuelle Version einmalig über die Downloadlinks. Ab Version 3.4 prüft Critiq beim Start automatisch auf Updates und lädt neue Pakete nach Signaturprüfung herunter. Unter Einstellungen → App-Updates kannst du die Installation bestätigen oder den automatischen Download ausschalten. Windows legt einen neuen Programmordner an. Starte die dort markierte critiq.exe. Android öffnet den Systemdialog zur Installation. Die Datei update.json liest die App selbst.

Vor jedem Update eine Sicherung erstellen. Dieses Repository enthält die Downloadseite und fertige Versionen. Der Quellcode der App bleibt privat.