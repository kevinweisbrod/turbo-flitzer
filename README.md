# Turbo Flitzer

Ein Autorennspiel für Kinder: 56 Strecken in 7 Welten, Boss-Rennen, Tricks in der Luft,
10 Autos und eine Werkstatt zum Umbauen. Keine Werbung, kein Internet nötig.

Die Autos sind kleine 3D-Modelle, die das Spiel selbst zeichnet (Canvas 2D, ohne Bibliothek): lauter
geschlossene Straßenautos mit abgerundeter Karosserie, vom Kleinwagen über Geländewagen, Polizei, Pick-up
und Sportcoupé bis zum Supersportler, dazu Monstertruck und ein Auto aus der Zukunft.
Beim Lenken dreht sich das ganze Auto, die Vorderräder schlagen ein und die Räder rollen.
In der Werkstatt steht das Auto auf einer Drehscheibe und lässt sich mit dem Finger drehen.

Die Strecken sind gut sieben Autobreiten breit und haben nur weite Kurven. Pro Rennen fahren fünf Autos.
Die Streckenart wechselt von Stufe zu Stufe: Weite Kurven, Hügelland, Offene Strecke (ohne Leitplanken),
Looping-Strecke und bei den Boss-Rennen eine große Runde mit allem zusammen.

Zusammenstöße werden mit den echten Maßen und dem Gewicht jedes Autos berechnet, die Autos prallen sichtbar voneinander ab: Wer auffährt, bremst sich
ab und schiebt den Vordermann an, schwere Autos wie der Monstertruck schubsen leichte wie das Kart weiter weg,
und ein Treffer neben der Mitte verdreht das Auto kurz. Dazu gibt es Funken, Kratzen und Blechgeräusche
je nach Wucht. An der Leitplanke prallt das Auto ab und schrammt entlang. Die Gegner halten Abstand und
schneiden niemandem den Weg ab.

## Dateien

| Datei | Zweck |
|---|---|
| `www/index.html` | Das komplette Spiel in einer Datei (HTML, CSS, JavaScript, keine Bibliotheken) |
| `artifact.html` | Dieselbe Spieldatei ohne `<html>`-Gerüst, so wie sie als Claude-Artifact veröffentlicht ist |
| `package.json`, `capacitor.config.json` | Capacitor-Projekt, um daraus eine Android-App zu bauen |
| `ANLEITUNG-APK.md` | Schritt für Schritt zur APK für das Handy |

## Ausprobieren

`www/index.html` im Browser öffnen. Am Handy: Finger halten = Gas, nach links und rechts ziehen = lenken. Am PC: Pfeiltasten links/rechts zum Lenken,
Pfeil hoch (halten) für Gas, Leertaste für Turbo bzw. Trick in der Luft, Shift für den Schutzschild, P für Pause.
Wer schon beim Countdown Gas hält, bekommt beim „LOS!“ einen Raketenstart.

## Ton

Der Motorsound wird im Spiel erzeugt (Web Audio, ohne Tondateien): Zündimpulse laufen mit der Drehzahl
durch Auspuff-Resonanzen, jedes Auto hat seine eigene Motorart (Vierzylinder, Kart, Boxer, V8, V10, Elektro).
Das Auto schaltet durch sechs Gänge, mit Fehlzündungen beim Schalten und Gaswegnehmen. Dazu kommen
Fahrtwind, Reifenquietschen, Turbopfeifen und eine flotte Musik je Welt. Ton und Musik lassen sich im Menü
getrennt ausschalten, die Musik auch im Pausemenü.

## Als App bauen

Siehe [ANLEITUNG-APK.md](ANLEITUNG-APK.md).

## Spielstand

Münzen, Medaillen und die Garage werden im Browser bzw. in der App (localStorage) gespeichert.
