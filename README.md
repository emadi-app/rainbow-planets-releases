# Rainbow Planets | Downloads

Hier liegen die Installer von **Rainbow Planets** zum Herunterladen.

**Zum Download:** [Neueste Version](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets-Setup.exe) (0.9.13)

**Für Android:** [Rainbow-Planets.apk](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets.apk) (1.0.0)

Im Browser spielen: https://rainbowplanets.solisaat.de

## Installieren unter Windows

1. Die Datei [Rainbow-Planets-Setup.exe](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets-Setup.exe) herunterladen.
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

- Die neue `Rainbow-Planets-Setup.exe` ersetzt die alte unter demselben Namen, der Download-Link bleibt damit gleich.
- `Rainbow-Planets.apk` ebenso, nur nötig, wenn sich die App selbst ändert (`android/README.md` im Spiel-Repository).
- Prüfsumme erneuern: `sha256sum Rainbow-Planets-Setup.exe Rainbow-Planets.apk > SHA256SUMS.txt`, dazu die Versionsnummer oben anpassen.
- Keine GitHub Actions in diesem Repository.
