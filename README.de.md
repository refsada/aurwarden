# aurwarden

Ein [paru](https://github.com/Morganamilo/paru)-Frontend für Arch Linux, das AUR-Pakete **vor** dem Bauen
von Claude auf Schadcode prüfen lässt. [English version](README.md)

- **AUR-Pakete:** PKGBUILD, `.install`-Skripte, Patches und Hilfsdateien prüfen ein lokaler Mustervergleich
  und Claude. Bei Updates bekommt Claude auch die Änderungen seit deiner letzten Freigabe.
- **chaotic-aur:** Fertige Pakete werden entpackt und geprüft: `.INSTALL`, pacman-Hooks, setuid-Dateien,
  Skripte, Dateiliste und Build-Rezept. Fällt das Ergebnis nicht sauber aus, entscheidest du, ob das Paket
  installiert oder übersprungen wird. Die übrigen Updates laufen weiter.
- **Arch-News:** Vor einem Systemupdate werden neue Meldungen mit deinen installierten Paketen abgeglichen.
  Ist etwas zu tun, bekommst du konkrete Schritte.

aurwarden gehört nicht zu Arch Linux, paru, Chaotic-AUR oder Anthropic.

## Benutzung

```
aurwarden                      vollständiges Systemupdate (-Syu)
aurwarden -S <paket>           wie paru -S, mit Prüfung
aurwarden search <begriff>     AUR durchsuchen, Auswahl geprüft installieren
aurwarden review <paket>       nur prüfen
aurwarden chaotic <paket>      ein chaotic-aur-Paket prüfen
aurwarden chaotic --installed  installierte chaotic-aur-Pakete prüfen
aurwarden news [--all]         Arch-News bewerten
aurwarden forget <paket>       gespeicherte Freigabe löschen
```

Mögliche Ergebnisse sind `SICHER`, `VERDÄCHTIG`, `GEFÄHRLICH` und `NICHT GEPRÜFT`. Bei `SICHER` geht es ohne
Nachfrage weiter, außer der Mustervergleich meldet etwas Schwerwiegendes. Alles andere musst du bestätigen.
Bei `GEFÄHRLICH` musst du den Paketnamen eintippen.

## Voraussetzungen

- paru, git, Python, zenity
- [Claude Code](https://code.claude.com/docs), angemeldet mit deinem eigenen Konto (`claude auth login`).
  Die Prüfungen zählen zum Verbrauch dieses Kontos.
- optional: fzf für `aurwarden search`

Ein langlebiger Token aus `claude setup-token` kann in `~/.config/aurwarden/oauth-token` liegen (`chmod 600`).
Er wird nur an den `claude`-Prozess weitergegeben, nicht an paru oder makepkg.

## Datenschutz

aurwarden schickt an Claude:

- Paketdateien, AUR-Metadaten und Commit-Protokolle der geprüften Pakete
- für die News: Kernel-Version, Namen der Repos und die **vollständige Liste deiner installierten Pakete**

Außerdem werden aur.archlinux.org, archlinux.org, gitlab.com und die chaotic-aur-Spiegel abgefragt.

## Grenzen

- **Eine Prüfung ist keine Garantie.** Claude kann Schadcode übersehen oder sich irren. Sieh dir die Befunde
  selbst an.
- Geprüft werden die Build-Dateien, nicht der heruntergeladene Quellcode des Projekts. Kompilierter Code in
  Binärpaketen lässt sich nicht prüfen.
- Paketdateien sind nicht vertrauenswürdig. Claude läuft ohne Werkzeuge und die Dateien sind als Daten
  markiert. Eine Beeinflussung des Urteils (Prompt-Injection) ist trotzdem nicht ausgeschlossen.
- Pakete aus lokalen Dateien (`-U`) oder lokalen Build-Ordnern (`-B`) sind nicht abgedeckt.
- Updates direkt über pacman, paru oder ein grafisches Programm umgehen aurwarden.
- Wird ein Paket übersprungen, bleiben eventuell auch davon abhängige Pakete zurück. aurwarden listet sie auf.

Umgebungsvariablen und Dateien zeigt `aurwarden --help`.

## Lizenz

[MIT](LICENSE). Große Teile dieses Programms sind mit Claude entstanden.
