# Leaf it Alone VR

**Beta 0.5.2** · Inoffizielle OpenXR-Mod für Windows x64 · [English](README.md)

[**VR-Mod herunterladen**](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.5.2) · [Spiel auf Steam](https://store.steampowered.com/app/3981100/) · [Installation](#installation) · [Touch-Steuerung](#touch-steuerung)

Schau dich im Garten um, während du den Laubbläser mit der rechten Hand auf einen Haufen richtest. Im Schloss sortierst du Blütenblätter in Schalen, löst Rätsel auf räumlichen Spielbrettern und zielst mit der Armbrust.

| Garten | Blütenblätter | Armbrust |
|:---:|:---:|:---:|
| [![Laubbläser im Garten](garden.png)](garden.png) | [![Rotes Blütenblatt über der passenden Schale](petals.png)](petals.png) | [![Zielen auf eine Scheibe im Schloss](crossbow.png)](crossbow.png) |

*Die Aufnahmen zeigen jeweils ein Auge. Zum Vergrößern auf ein Bild klicken.*

## Installation

Du brauchst die Steam-Version von **Leaf it Alone** (v1.1.12, Build `26893186`), eine PC-VR-Brille, eine aktive OpenXR-Laufzeit und getrackte Controller. Die Tastenbelegung unten bezieht sich auf Quest Touch.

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
| Pause | Linker Griff |
| Menüs bedienen | Mit dem linken Stick wählen, mit A oder rechtem Trigger bestätigen, mit B zurück |

**Zeiger ausrichten** – Schau auf eine etwa zwei Meter entfernte Stelle und zeige gleichzeitig darauf. Halte nur den rechten Stick eine Sekunde lang gedrückt. F5 setzt die Ausrichtung zurück.

**VR-Einstellungen** – Drücke in der Pause X, um die Einstellungen zu öffnen und zwischen den Reitern zu wechseln. Wähle mit dem linken Stick nach oben oder unten einen Eintrag und ändere ihn mit links oder rechts. Halte Y für die Vorschau. Mit B kommst du zurück. Du kannst Drehung, Augenhöhe, Renderauflösung, Handschuhe, Zeiger und einzelne HUD-Anzeigen anpassen.

## Blätter in engen Ecken

[![Blätter neben dem Bücherregal in der Schlossbibliothek](library.png)](library.png)

In 0.5.2 ignoriert der Strahl der freien Hand die unsichtbare Begrenzung der eigenen Spielfigur und Sperrflächen für abprallende Objekte. Ziele nach unten auf die Blätter an der Rückwand und zieh den Punkt zu dir. Der Strahl folgt den Außenkanten von Pfosten und reicht unter Regale, wenn der Weg zum Boden frei ist. Die Kaufhilfe für Rechen und Laubbläser im Schuppen bleibt davon unabhängig.

## Minispiele im Schloss

- **Blütenblätter und Mosaik** – Halte den rechten Trigger, bewege das Blatt zur passenden Schale oder das Teil an seinen Platz und lass los, sobald der Ring grün wird.
- **Memory und Schiebepuzzle** – Drücke den rechten Trigger kurz, um eine Karte aufzudecken oder einen Stein neben der Lücke zu verschieben. Mit B verlässt du das Brett.
- **Armbrust** – Ziele mit dem rechten Controller. Halte den rechten Trigger zum Spannen und lass ihn zum Schießen los. Spannzeit und Schwerkraft beeinflussen die Flugbahn.

## Update, Monitorbetrieb und Deinstallation

Schließe zuerst das Spiel. Behalte `LeafVR/VR-Settings.json` und `LeafVR/LeafVR-aim.txt`, wenn du Einstellungen und Kalibrierung übernehmen möchtest. Nimm vor dem Entpacken der neuen Version nur die Dateien der bisherigen Mod aus dem Spielordner. Lass fremde Dateien unberührt. Falls du noch den Starter von 0.1.x verwendet hast, entferne die alte VR-Startzeile in Steam und behalte deine übrigen Optionen.

Für den Monitorbetrieb setze in `doorstop_config.ini` unter `[General]` den Eintrag auf `enabled = false`. Mit `true` schaltest du VR wieder ein. Zum Entfernen der Mod nimm nur die zugehörigen Dateien `winhttp.dll`, `doorstop_config.ini` und die Mod-Dateien im Ordner `LeafVR` heraus.

## Mitwirkende und Weitergabe

Danke an [King-EJ für das Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) und an Astien für die OpenXR-Brücke. Das Paket enthält UnityDoorstop, die .NET-Laufzeit und WebXR-Handmodelle. Angaben zu den Komponenten, Lizenzen und zum Quellcode des Loaders findest du unter `LeafVR/licenses/NOTICES.txt`. Die Weitergabe ist nur kostenlos, nicht kommerziell und mit allen Lizenzhinweisen erlaubt. Das Spiel ist separat erhältlich.
