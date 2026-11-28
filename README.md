# iphone

All-in-one-Werkzeug fürs iPhone unter Linux (libimobiledevice): Backup, Fotos, App-Liste aufs NAS, Apps ausmisten.
Ohne Befehl startet ein Menü.

## Installieren

Am einfachsten über [deb-setup](https://github.com/Montyb-bashrc/deb-setup): `sudo bash deb-post.sh iphone`
(unter Fedora: `fedora-post iphone`) – der Teil installiert die Werkzeuge, kopiert `iphone` nach `/usr/local/bin`
und legt die Konfiguration an. Updates holt `debup -a` bzw. `fedup -a` (Repo aktualisieren, neue Fassung installieren).

Von Hand:

```bash
sudo apt install usbmuxd libimobiledevice-utils ideviceinstaller ifuse rsync fzf libimage-exiftool-perl   # Debian
sudo dnf install usbmuxd libimobiledevice-utils ideviceinstaller ifuse rsync fzf perl-Image-ExifTool      # Fedora
sudo install -m 755 iphone /usr/local/bin/iphone
iphone konfig
```

## Befehle

| Befehl | Was er macht |
|---|---|
| `iphone info` | Modell, iOS, Akku, Speicher, Backup verschlüsselt?, UDID |
| `iphone backup` | Komplett-Backup nach `<Ziel>/Backup/<UDID>/` |
| `iphone verschluesseln` | Backup-Verschlüsselung ein/aus (Passwort in Bitwarden ablegen!) |
| `iphone fotos` | nur neue Fotos/Videos nach `<Ziel>/Fotos/<Gerät>/JJJJ/JJJJ-MM/`, sortiert nach Aufnahmedatum |
| `iphone fotos-sortieren` | schon kopierte Fotos nach Aufnahmedatum neu einsortieren (`-n` zeigt nur an) |
| `iphone apps` | Apps auswählen und löschen, mit Schutzliste |
| `iphone apps-liste` | Liste aller Apps nach `<Ziel>/Apps/<Gerät>/` |
| `iphone alles` | Backup + Fotos + App-Liste |
| `iphone ziel` | Speicherort wählen: NAS, lokal (`~/Dokumente/iPhone`, auf der LUKS-Platte) oder beides |
| `iphone konfig` | Konfiguration öffnen |

`-n` / `--dry-run` zeigt bei `apps` und `fotos` nur an, was passieren würde.

## Dateien

- Konfiguration: `~/.config/iphone-tool/config` – dort `NAS_ZIEL` und pro iPhone ein Ordnername (`ORDNER[UDID]="Sascha"`)
- Protokolle: `~/.local/state/iphone-tool/`
