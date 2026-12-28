# Rainbow Planets | Downloads

Hier liegen die Installer von **Rainbow Planets** zum Herunterladen.

**Zum Download:** [Rainbow-Planets-Setup-0.49.1.exe](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets-Setup-0.49.1.exe) (Spiel 0.49.1, Programm 0.9.25)

**Für Android:** [Rainbow-Planets.apk](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets.apk) (1.0.0)

Im Browser spielen: https://rainbowplanets.solisaat.de

## Installieren unter Windows

1. Die Datei oben unter „Zum Download“ herunterladen.
2. Doppelklicken und den Schritten folgen.
3. Zeigt Windows „Der Computer wurde durch Windows geschützt“, auf **Weitere Informationen → Trotzdem ausführen** klicken.
   Das erscheint, solange der Installer nicht mit einem Code-Signing-Zertifikat signiert ist.

## Installieren unter Android (ab Version 8)

1. Die Datei [Rainbow-Planets.apk](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets.apk) auf dem Handy oder Tablet herunterladen und öffnen.
2. Fragt Android danach, dem Browser erlauben, unbekannte Apps zu installieren.
3. Neue Spielversionen holt sich die App danach selbst.

## Für das Team: neue Version veröffentlichen

Der Quellcode liegt im privaten Repository `emadi-app/rainbow-planets`. Dieses Repository enthält **keinen Code**,
nur den fertigen Installer.

- `node desktop/veroeffentlichen.mjs <dieser Ordner>` im Spiel-Repository legt das Setup ab: mit der Version im Namen und als `Rainbow-Planets-Setup.exe`, damit alte Links gültig bleiben. Es schreibt auch `setup.json` für die Downloadseite, die Prüfsummen und die Zeile „Zum Download“.
- `Rainbow-Planets.apk` ebenso, nur nötig, wenn sich die App selbst ändert (`android/README.md` im Spiel-Repository).
- Keine GitHub Actions in diesem Repository.
