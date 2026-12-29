# Leaf it Alone VR

**Beta 0.6.0** · Inoffizielle OpenXR-Mod für Windows x64 · [English](README.md)

[**VR-Mod herunterladen**](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.6.0) · [Spiel auf Steam](https://store.steampowered.com/app/3981100/) · [Installation](#installation) · [Touch-Steuerung](#touch-steuerung)

| Garten | Blütenblätter | Armbrust |
|:---:|:---:|:---:|
| [![Laubbläser im Garten](garden.png)](garden.png) | [![Rotes Blütenblatt über der passenden Schale](petals.png)](petals.png) | [![Zielen auf eine Scheibe im Schloss](crossbow.png)](crossbow.png) |

*Die Aufnahmen zeigen jeweils ein Auge. Zum Vergrößern auf ein Bild klicken.*

## Features

- **Minispiele in 3D.** Blütensortieren, Memory, Schiebepuzzle und Mosaik sind eigens für VR angepasst.
- **Bewegliche Hände.** Beide Handschuhe folgen den Controllern, die Finger reagieren auf Trigger und Griff. Die Werkzeughand lässt sich ausblenden.
- **Freier Blick.** Führe Rechen, Laubbläser und Armbrust mit rechts, während du dich umsiehst.
- **Zielhilfe.** Farbige Markierungen helfen beim Sammeln. Im Schuppen lassen sich Werkzeuge zum Kauf leichter anvisieren.
- **VR-Menü.** Passe Bewegung, Handhaltung, Zeiger und einzelne HUD-Anzeigen im Spiel an.
- **Traktorsteuerung.** Lenke mit dem linken Stick und nutze die Griffe zum Gasgeben, Bremsen und Rückwärtsfahren.

## Updates

- **0.6.0** – In Sakura dreht sich die Sicht mit dem Traktor. Du kannst dich dabei frei umsehen, im Sitz pausieren und per Taste absteigen.
- **0.5.2** – Präziseres Sammeln an Kanten und unter Regalen. Der Handschuh bleibt am Controller ausgerichtet.
- **0.5.1** – Eine Ursache für Bildsprünge bei Kopfbewegungen im Menü und im Spiel behoben.
- **0.4.0–0.5.0** – Vier Minispiele auf 3D umgestellt und die Armbrust samt Zielpunkt in VR sichtbar gemacht.
- **0.3.x** – VR-Menü mit Vorschau, HUD-Schalter und Hinweise zum Leeren und Zubinden ergänzt. Werkzeuggriffe und Augenhöhe nach dem Ducken korrigiert.
- **0.2.x** – Direkten Steam-Start, neue Handschuhe mit Fingeranimationen und die Zielhilfe im Schuppen eingeführt.
- **0.1.x** – Start mit Stereo-VR, Kopftracking und Touch-Steuerung. In 0.1.1 kamen die linke und rechte Hand sowie ein kalibrierbarer Zielstrahl dazu.

## Installation

Du brauchst die Steam-Version von **Leaf it Alone** (v1.1.12), eine PC-VR-Brille, eine aktive OpenXR-Laufzeit und getrackte Controller. Die Tastenbelegung unten bezieht sich auf Quest Touch.

1. Schließe das Spiel. Klicke in Steam mit der rechten Maustaste auf **Leaf it Alone → Verwalten → Lokale Dateien durchsuchen**.
2. Lade unter [Release → Assets](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.6.0) die Datei **LeafItAloneVR-0.6.0-Windows-x64.zip** herunter. Die automatisch erzeugten *Source code*-Archive von GitHub enthalten die Projektseite und Bilder.
3. Entpacke den Inhalt direkt neben `Leaf it Alone.exe`. Dort liegen danach `winhttp.dll`, `doorstop_config.ini` und der Ordner `LeafVR`. Falls schon ein anderer Loader oder eine gleichnamige Datei vorhanden ist, kläre den Konflikt vor dem Entpacken.
4. Verbinde die Brille mit dem PC, zum Beispiel über Virtual Desktop. Klicke in Steam auf **Spielen**. Du brauchst keine besonderen Startoptionen. Lass das Spielfenster im Vordergrund. Falls sich die Brille erst später verbindet, drücke **F9** für einen neuen Versuch.

## Touch-Steuerung

| Aktion | Bedienung |
|---|---|
| Gehen / Drehen | Linker Stick / rechter Stick |
| Zentrieren | Beide Sticks gleichzeitig drücken |
| Blätter sammeln | Rechts zielen und bei markierten Blättern den rechten Trigger kurz drücken |
| Werkzeug im Schuppen ansehen | Bei goldenem Ring den rechten Trigger kurz drücken. Mit B zurück |
| Werkzeug wechseln | Rechter Griff |
| Rechen / Laubbläser | Rechten Trigger halten und Werkzeug bewegen |
| Sack leeren | Auf die Tonne zielen und den rechten Trigger halten, bis der Zähler auf null steht |
| Vollen Sack zubinden | Nach Freischaltung den linken Trigger halten |
| Ducken / Tagebuch | X nach Freischaltung / Y |
| Blütenblätter / Mosaik | Rechten Trigger zum Greifen halten und bei grünem Ring loslassen |
| Memory / Schiebepuzzle | Auf eine Karte oder einen Stein zeigen und den rechten Trigger kurz drücken |
| Spielbrett verlassen | B |
| Armbrust | Rechten Trigger zum Spannen halten und zum Schießen loslassen |
| Zu Fuß pausieren | Linker Griff |
| Traktor lenken | Linken Stick nach links oder rechts bewegen |
| Gas geben / bremsen | Rechter Griff / linker Griff. Zum Rückwärtsfahren den linken Griff halten |
| Auf dem Traktor pausieren / absteigen | A / B |
| Menüs bedienen | Mit dem linken Stick wählen, mit A oder rechtem Trigger bestätigen, mit B zurück |

**Zeiger ausrichten** – Schau auf eine etwa zwei Meter entfernte Stelle und zeige gleichzeitig darauf. Halte nur den rechten Stick eine Sekunde lang gedrückt. F5 setzt die Ausrichtung zurück.

**VR-Einstellungen** – Drücke in der Pause X, um die Einstellungen zu öffnen und zwischen den Reitern zu wechseln. Wähle mit dem linken Stick nach oben oder unten einen Eintrag und ändere ihn mit links oder rechts. Halte Y für die Vorschau. Mit B kommst du zurück. Hier kannst du auch Augenhöhe und Renderauflösung anpassen.

## Aktualisierung, Monitorbetrieb und Deinstallation

Schließe zuerst das Spiel. Behalte `LeafVR/VR-Settings.json` und `LeafVR/LeafVR-aim.txt`, wenn du Einstellungen und Kalibrierung übernehmen möchtest. Nimm vor dem Entpacken der neuen Version nur die Dateien der bisherigen Mod aus dem Spielordner. Lass fremde Dateien unberührt. Falls du noch den Starter von 0.1.x verwendet hast, entferne die alte VR-Startzeile in Steam und behalte deine übrigen Optionen.

Für den Monitorbetrieb setze in `doorstop_config.ini` unter `[General]` den Eintrag auf `enabled = false`. Mit `true` schaltest du VR wieder ein. Zum Entfernen der Mod nimm nur die zugehörigen Dateien `winhttp.dll`, `doorstop_config.ini` und die Mod-Dateien im Ordner `LeafVR` heraus.

## Mitwirkende und Weitergabe

Danke an [King-EJ für das Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) und an Astien für die OpenXR-Brücke. Das Paket enthält UnityDoorstop, die .NET-Laufzeit und WebXR-Handmodelle. Angaben zu den Komponenten, Lizenzen und zum Quellcode des Loaders findest du unter `LeafVR/licenses/NOTICES.txt`. Die Weitergabe ist nur kostenlos, nicht kommerziell und mit allen Lizenzhinweisen erlaubt. Das Spiel ist separat erhältlich.
