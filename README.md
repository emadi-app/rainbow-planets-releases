# Rainbow Planets | Downloads

Hier liegen die fertigen Programme von **Rainbow Planets**, einem gemütlichen 3D-Gartenspiel, für Windows und Android.

**Zum Download:** [Rainbow-Planets-Setup-0.49.1.exe](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets-Setup-0.49.1.exe) (Spiel 0.49.1, Programm 0.9.25)

**Für Android:** [Rainbow-Planets.apk](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets.apk) (1.0.0)

Im Browser spielen, ohne Installation: https://rainbowplanets.solisaat.de

Im Browser läuft oft schon eine neuere Version, als im Dateinamen steht. Das macht nichts: Beide Programme holen sich neue Spielversionen nach der Installation selbst.

## Installieren unter Windows

1. Die Datei oben unter „Zum Download“ herunterladen.
2. Doppelklicken und den Schritten folgen.
3. Zeigt Windows „Der Computer wurde durch Windows geschützt“, auf **Weitere Informationen → Trotzdem ausführen** klicken.
   Das erscheint, solange der Installer nicht mit einem Code-Signing-Zertifikat signiert ist.

Ein neues Setup wird einfach über das alte installiert, der Garten bleibt.

## Installieren unter Android (ab Version 8)

1. Die Datei [Rainbow-Planets.apk](https://github.com/emadi-app/rainbow-planets-releases/raw/HEAD/Rainbow-Planets.apk) auf dem Handy oder Tablet herunterladen und öffnen.
2. Fragt Android danach, dem Browser erlauben, unbekannte Apps zu installieren.

## Was hier liegt

| Datei | Wofür |
| --- | --- |
| `Rainbow-Planets-Setup-<Version>.exe` | Windows-Setup mit der Spielversion im Namen. Das vorige bleibt noch eine Runde liegen |
| `Rainbow-Planets-Setup.exe` | Dasselbe wie das neueste Setup, unter festem Namen, damit alte Links gültig bleiben |
| `Rainbow-Planets.apk` | Android-App |
| `setup.json` | Sagt der Downloadseite, welches Setup das neueste ist |
| `SHA256SUMS.txt` | Prüfsummen aller Dateien |

Download prüfen: unter Windows in der PowerShell `Get-FileHash <Datei>`, sonst `sha256sum <Datei>`, und mit `SHA256SUMS.txt` vergleichen.

## Für das Team: neue Version veröffentlichen

Der Quellcode liegt im privaten Repository `emadi-app/rainbow-planets`. Dieses Repository enthält **keinen Code**,
nur die fertigen Programme.

- **`main` ist der einzige dauerhafte Branch, und was dort liegt, ist sofort herunterladbar.** Es gibt keine GitHub Actions und keinen Deploy. Neues kommt über einen Pull Request nach `main`.
- **Wann nötig:** nur, wenn sich das Windows-Programm oder die Android-App selbst ändert. Neue Spielversionen gehen über die Website.
- **Reihenfolge:** erst die Website, dann das Setup.
- **Windows:** `node desktop/veroeffentlichen.mjs <dieser Ordner>` im Spiel-Repository legt das Setup unter beiden Namen ab und schreibt `setup.json`, die Prüfsummen und die Zeile „Zum Download“ oben. Diese Zeile deshalb nicht umformulieren.
- **Android:** `Rainbow-Planets.apk` ersetzen (`android/README.md` im Spiel-Repository) und `SHA256SUMS.txt` nachführen.
- **Größe:** GitHub nimmt höchstens 100 MiB je Datei.
