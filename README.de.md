# Leaf it Alone VR

**Beta 0.5.2** · Inoffizielle OpenXR-Mod für Windows x64 · [English](README.md)

[**VR-Mod herunterladen**](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.5.2) · [Spiel auf Steam](https://store.steampowered.com/app/3981100/) · [Installation](#installation) · [Touch-Steuerung](#touch-steuerung)

| Garten | Blütenblätter | Armbrust |
|:---:|:---:|:---:|
| [![Laubbläser im Garten](garden.png)](garden.png) | [![Rotes Blütenblatt über der passenden Schale](petals.png)](petals.png) | [![Zielen auf eine Scheibe im Schloss](crossbow.png)](crossbow.png) |

*Die Aufnahmen zeigen jeweils ein Auge. Zum Vergrößern auf ein Bild klicken.*

## Features

- **Minispiele in 3D.** Vier Minispiele im Schloss wurden eigens für VR angepasst. Mit dem Controller sortierst du Blütenblätter in Schalen, deckst Memory-Karten auf, verschiebst Steine im Schiebepuzzle und setzt das Mosaik zusammen.
- **Armbrust.** Am Schießstand im Schloss zielst du mit der rechten Hand. Wie lange du die Sehne spannst, beeinflusst die Flugbahn des Bolzens.
- **Bewegungssteuerung.** Sammle Laub von Hand oder führe Rechen und Laubbläser mit dem rechten Controller. Dabei kannst du dich frei umsehen.
- **VR-Einstellungen.** Wähle zwischen stufenloser und schrittweiser Drehung, passe Handschuhe und Zeiger an und blende einzelne HUD-Anzeigen ein oder aus.

## Updates

**0.5.2**

- An Pfosten und unter Regalen folgt der Zeiger deiner Hand genauer. Die eigene Spielfigur und unsichtbare Sperrflächen lenken ihn beim Sammeln nicht mehr ab.
- Der Handschuh bleibt am Controller ausgerichtet, wenn der Zeiger einer Kante folgt.

## Installation

Du brauchst die Steam-Version von **Leaf it Alone** (v1.1.12), eine PC-VR-Brille, eine aktive OpenXR-Laufzeit und getrackte Controller. Die Tastenbelegung unten bezieht sich auf Quest Touch.

1. Schließe das Spiel. Klicke in Steam mit der rechten Maustaste auf **Leaf it Alone → Verwalten → Lokale Dateien durchsuchen**.
2. Lade unter [Release → Assets](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.5.2) die Datei **LeafItAloneVR-0.5.2-Windows-x64.zip** herunter. Die automatisch erzeugten *Source code*-Archive von GitHub enthalten die Projektseite und Bilder.
3. Entpacke den Inhalt direkt neben `Leaf it Alone.exe`. Dort liegen danach `winhttp.dll`, `doorstop_config.ini` und der Ordner `LeafVR`. Falls schon ein anderer Loader oder eine gleichnamige Datei vorhanden ist, kläre den Konflikt vor dem Entpacken.
4. Verbinde die Brille mit dem PC, zum Beispiel über Virtual Desktop. Klicke in Steam auf **Spielen**. Du brauchst keine besonderen Startoptionen. Lass das Spielfenster im Vordergrund. Falls sich die Brille erst später verbindet, drücke **F9** für einen neuen Versuch.

## Touch-Steuerung

| Aktion | Bedienung |
|---|---|
| Gehen / Drehen | Linker Stick / rechter Stick |
| Zentrieren | Beide Sticks gleichzeitig drücken |
| Blätter sammeln | Rechts zielen und bei markierten Blättern den rechten Trigger kurz drücken |
| Werkzeug wechseln | Rechter Griff |
| Rechen / Laubbläser | Rechten Trigger halten und Werkzeug bewegen |
| Sack leeren | Auf die Tonne zielen und den rechten Trigger halten, bis der Zähler auf null steht |
| Vollen Sack zubinden | Nach Freischaltung den linken Trigger halten |
| Ducken / Tagebuch | X nach Freischaltung / Y |
| Blütenblätter / Mosaik | Rechten Trigger zum Greifen halten und bei grünem Ring loslassen |
| Memory / Schiebepuzzle | Auf eine Karte oder einen Stein zeigen und den rechten Trigger kurz drücken |
| Spielbrett verlassen | B |
| Armbrust | Rechten Trigger zum Spannen halten und zum Schießen loslassen |
| Pause | Linker Griff |
| Menüs bedienen | Mit dem linken Stick wählen, mit A oder rechtem Trigger bestätigen, mit B zurück |

**Zeiger ausrichten** – Schau auf eine etwa zwei Meter entfernte Stelle und zeige gleichzeitig darauf. Halte nur den rechten Stick eine Sekunde lang gedrückt. F5 setzt die Ausrichtung zurück.

**VR-Einstellungen** – Drücke in der Pause X, um die Einstellungen zu öffnen und zwischen den Reitern zu wechseln. Wähle mit dem linken Stick nach oben oder unten einen Eintrag und ändere ihn mit links oder rechts. Halte Y für die Vorschau. Mit B kommst du zurück. Hier kannst du auch Augenhöhe und Renderauflösung anpassen.

## Aktualisierung, Monitorbetrieb und Deinstallation

Schließe zuerst das Spiel. Behalte `LeafVR/VR-Settings.json` und `LeafVR/LeafVR-aim.txt`, wenn du Einstellungen und Kalibrierung übernehmen möchtest. Nimm vor dem Entpacken der neuen Version nur die Dateien der bisherigen Mod aus dem Spielordner. Lass fremde Dateien unberührt. Falls du noch den Starter von 0.1.x verwendet hast, entferne die alte VR-Startzeile in Steam und behalte deine übrigen Optionen.

Für den Monitorbetrieb setze in `doorstop_config.ini` unter `[General]` den Eintrag auf `enabled = false`. Mit `true` schaltest du VR wieder ein. Zum Entfernen der Mod nimm nur die zugehörigen Dateien `winhttp.dll`, `doorstop_config.ini` und die Mod-Dateien im Ordner `LeafVR` heraus.

## Mitwirkende und Weitergabe

Danke an [King-EJ für das Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) und an Astien für die OpenXR-Brücke. Das Paket enthält UnityDoorstop, die .NET-Laufzeit und WebXR-Handmodelle. Angaben zu den Komponenten, Lizenzen und zum Quellcode des Loaders findest du unter `LeafVR/licenses/NOTICES.txt`. Die Weitergabe ist nur kostenlos, nicht kommerziell und mit allen Lizenzhinweisen erlaubt. Das Spiel ist separat erhältlich.
