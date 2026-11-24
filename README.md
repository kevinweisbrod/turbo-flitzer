# Turbo Flitzer

Ein Autorennspiel für Kinder: 56 Strecken in 7 Welten, Boss-Rennen, Tricks in der Luft,
10 Autos und eine Werkstatt zum Umbauen. Keine Werbung, kein Internet nötig.

Die Autos sind kleine 3D-Modelle, die das Spiel selbst zeichnet (Canvas 2D, ohne Bibliothek).
Beim Lenken dreht sich das ganze Auto, die Vorderräder schlagen ein und die Räder rollen.
In der Werkstatt steht das Auto auf einer Drehscheibe und lässt sich mit dem Finger drehen.

Die Strecken sind breit und haben nur weite Kurven. Pro Rennen fahren fünf Autos. Die Streckenart wechselt
von Stufe zu Stufe: Weite Kurven, Hügelland, Offene Strecke (ohne Leitplanken), Looping-Strecke
und bei den Boss-Rennen eine große Runde mit allem zusammen.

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

## Als App bauen

Siehe [ANLEITUNG-APK.md](ANLEITUNG-APK.md).

## Spielstand

Münzen, Medaillen und die Garage werden im Browser bzw. in der App (localStorage) gespeichert.
