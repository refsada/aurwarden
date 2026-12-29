# aurwarden

![aurwarden: Pakete laufen durch ein Prüftor, sichere kommen weiter, ein gefährliches fliegt heraus](assets/banner.png)

Ein [paru](https://github.com/Morganamilo/paru)-Frontend für Arch Linux, das AUR-Pakete **vor** dem Bauen
von Claude auf Schadcode prüfen lässt. [English version](README.md)

- **AUR-Pakete:** PKGBUILD, `.install`-Skripte, Patches und Hilfsdateien prüfen ein lokaler Mustervergleich
  und Claude. Bei Updates bekommt Claude auch die Änderungen seit deiner letzten Freigabe.
- **Arch-News:** Vor einem Systemupdate werden neue Meldungen mit deinen installierten Paketen abgeglichen.
  Ist etwas zu tun, bekommst du konkrete Schritte.

aurwarden gehört nicht zu Arch Linux, paru oder Anthropic.

## Benutzung

```
aurwarden                      vollständiges Systemupdate (-Syu)
aurwarden -S <paket>           wie paru -S, mit Prüfung
aurwarden search <begriff>     AUR durchsuchen, Auswahl geprüft installieren
aurwarden review <paket>       nur prüfen
aurwarden news [--all]         Arch-News bewerten
aurwarden forget <paket>       gespeicherte Freigabe löschen
```

Mögliche Ergebnisse sind `SICHER`, `VERDÄCHTIG`, `GEFÄHRLICH` und `NICHT GEPRÜFT`. Bei `SICHER` geht es ohne
Nachfrage weiter, außer der Mustervergleich meldet etwas Schwerwiegendes. Alles andere musst du bestätigen.
Bei `GEFÄHRLICH` musst du den Paketnamen eintippen.

Lehnst du beim Systemupdate ein Paket ab, wird es übersprungen, ebenso Pakete, die ohne es nicht gebaut werden
können. Der Rest wird aktualisiert. Strg+C bricht alles ab. `aurwarden -S <paket>` bricht ab, wenn ein Paket
abgelehnt wird.

## Voraussetzungen

- paru, git, Python
- [Claude Code](https://code.claude.com/docs), angemeldet mit deinem eigenen Konto (`claude auth login`).
  Die Prüfungen zählen zum Verbrauch dieses Kontos.
- optional: fzf für `aurwarden search`

Ein langlebiger Token aus `claude setup-token` kann in `~/.config/aurwarden/oauth-token` liegen (`chmod 600`).
Er wird nur an den `claude`-Prozess weitergegeben, nicht an paru oder makepkg.

## Datenschutz

aurwarden schickt an Claude:

- Paketdateien, AUR-Metadaten und Commit-Protokolle der geprüften Pakete
- für die News: Kernel-Version, Namen der Repos und die **vollständige Liste deiner installierten Pakete**

Außerdem werden aur.archlinux.org und archlinux.org (News) abgefragt.

## Grenzen

- **Eine Prüfung ist keine Garantie.** Claude kann Schadcode übersehen oder sich irren. Sieh dir die Befunde
  selbst an.
- Geprüft werden die Build-Dateien, nicht der heruntergeladene Quellcode des Projekts.
- Paketdateien sind nicht vertrauenswürdig. Claude läuft ohne Werkzeuge und die Dateien sind als Daten
  markiert. Eine Beeinflussung des Urteils (Prompt-Injection) ist trotzdem nicht ausgeschlossen.
- Pakete aus lokalen Dateien (`-U`) oder lokalen Build-Ordnern (`-B`) sind nicht abgedeckt.
- Updates direkt über pacman, paru oder ein grafisches Programm umgehen aurwarden.
- Fertige Pakete aus Binär-Repos werden nicht geprüft, auch nicht aus Fremd-Repos wie chaotic-aur.
  Die Prüfung für chaotic-aur ist mit 1.6.0 entfallen.

Umgebungsvariablen und Dateien zeigt `aurwarden --help`.

## Lizenz

[MIT](LICENSE). Große Teile dieses Programms sind mit Claude entstanden.
