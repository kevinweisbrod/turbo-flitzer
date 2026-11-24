# Turbo Flitzer als Android-App (APK)

Das Spiel ist eine einzige Datei: `www/index.html`. Es braucht kein Internet,
keine Werbung und keine Konten. Spielstand, Münzen und Garage bleiben auf dem
Handy gespeichert.

## Schnell ausprobieren (ohne APK)

`www/index.html` auf das Handy kopieren und im Browser öffnen, oder die Datei
auf einen beliebigen Webspace legen und im Chrome-Menü „Zum Startbildschirm
hinzufügen“ wählen.

## Echte APK bauen (Windows)

Einmalig installieren:

1. **Node.js** (LTS, ab Version 20): https://nodejs.org
2. **Android Studio**: https://developer.android.com/studio
   Beim ersten Start den Assistenten durchlaufen lassen (lädt das Android-SDK).

Dann in diesem Ordner eine PowerShell öffnen:

```powershell
npm install
npx cap add android
npx cap sync android
npx cap open android
```

In Android Studio:

1. Warten, bis unten „Gradle sync“ fertig ist.
2. Menü **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
3. Unten rechts erscheint „APK(s) generated“ → **locate** klicken.
   Die Datei heißt `app-debug.apk`.

## Auf das Handy bringen

1. APK per USB-Kabel, Google Drive oder Mail aufs Handy kopieren.
2. Antippen. Android fragt einmalig, ob Installationen aus dieser Quelle
   erlaubt sind → erlauben.
3. Fertig: „Turbo Flitzer“ erscheint bei den Apps.

## Nur Hochformat (empfohlen)

Nach `npx cap add android` die Datei
`android/app/src/main/AndroidManifest.xml` öffnen und beim `<activity …>`
dieses Attribut ergänzen:

```xml
android:screenOrientation="portrait"
```

Danach erneut `npx cap sync android` und die APK neu bauen.

## Spiel ändern

Nach jeder Änderung an `www/index.html`:

```powershell
npx cap sync android
```

und in Android Studio erneut **Build APK(s)**.

## Hinweise

* Die Schriftarten kommen von Google Fonts. Ohne Internet nimmt das Spiel
  automatisch eine Ersatzschrift; alles bleibt spielbar.
* Für den Google Play Store bräuchte man eine signierte „Release“-Version und
  ein Entwicklerkonto. Für das eigene Handy reicht die Debug-APK.
