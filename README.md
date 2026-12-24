# Rainbow Planets | Downloads

Hier liegen die Installer von **Rainbow Planets** zum Herunterladen.

**Zum Download:** [Neueste Version](https://github.com/emadi-app/rainbow-planets-releases/releases/latest)

Im Browser spielen: https://rainbowplanets.solisaat.de

## Installieren unter Windows

1. Unter [Releases](https://github.com/emadi-app/rainbow-planets-releases/releases/latest) die Datei `…Setup….exe` herunterladen.
2. Doppelklicken und den Schritten folgen.
3. Zeigt Windows „Der Computer wurde durch Windows geschützt“, auf **Weitere Informationen → Trotzdem ausführen** klicken.
   Das erscheint, solange der Installer nicht mit einem Code-Signing-Zertifikat signiert ist.

## Für das Team: neue Version veröffentlichen

Der Quellcode liegt im privaten Repository `emadi-app/rainbow-planets`. Dieses Repository enthält **keinen Code**,
nur die fertigen Installer als Anhänge an GitHub Releases (bis 2 GB pro Datei, zählen nicht gegen Actions-Minuten).

```bash
gh release create v0.1.0 dist/RainbowPlanets-Setup-0.1.0.exe \
  --repo emadi-app/rainbow-planets-releases \
  --title "Rainbow Planets 0.1.0" \
  --notes "Was ist neu …"
```

- Installer nie ins Git committen, nur als Release-Anhang hochladen.
- Optional eine Prüfsumme mitliefern: `sha256sum RainbowPlanets-Setup-0.1.0.exe > SHA256SUMS.txt` und ebenfalls anhängen.
- Keine GitHub Actions in diesem Repository.
