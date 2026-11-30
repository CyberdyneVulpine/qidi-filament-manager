# QIDI Filament Manager

Have you wanted to add more filaments to your touchscreen menu or remove QIDI's default options that are largely identical and clutter the menu? I did, so I made QIDI Filament Manager, a web interface that runs on the printer.

<table>
  <tr>
    <td align="center" width="50%"><img src="touchscreen.jpg" alt="The touchscreen Select Filament menu, with custom materials"></td>
    <td align="center" width="50%"><img src="touchscreen-2.jpg" alt="The touchscreen Select Filament menu"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><em>Touchscreen showing custom options and a cleaned-up menu</em></td>
  </tr>
</table>

# Intro

The touchscreen load menu is QIDI's own list. The screen reads it from `filament-0.4.json` in the touchscreen software on the printer. Fluidd and Moonraker leave that file alone, so a spool you actually own never shows up there, and materials you never use get in the way. This tool edits that list.

QIDI Filament Manager runs on the printer. From another computer on the same network, open `http://<printer-address>:8091/`.

The app looks for the catalog under `/home/qidi` or `/home/mks`, whichever is on the printer, and uses the Python already there.

<img src="screenshot.jpg" alt="Web UI Screenshot">
<p align="center"><em>Web UI Screenshot</em></p>

## Disclaimer

Filament Manager is not endorsed or supported by QIDI. It was built from research into the code on a Plus 5 printer, and it is offered as-is with no warranty. Use it at your own risk.

# Features

- Add, remove, or hide materials from the touchscreen load menu using a web interface.
- Group filaments by type, color, or whatever you like instead of by manufacturer.
- Changes stay staged until Apply. Apply saves a backup, writes the catalog, and restarts Klipper and the touchscreen. It waits while a print is running.
- Protects required filaments that would crash Klipper if removed.
- A filament loaded in a slot has to be changed on the touchscreen before it can be hidden or removed.
- Backups can be downloaded, restored, or deleted in QIDI Filament Manager.
- Uses the same theme and color settings as Fluidd.

Why some filaments are protected, and how Apply, backups, and restarts work, is in [technical-notes.md](technical-notes.md).

# Install

1. Clone the repository, or download the zip from the repository page and unzip it.
2. Run the installer from that folder on a computer that can SSH to the printer.
3. You will need to use SSH credentials. Factory passwords are under [Default Logins](#default-logins).

## Linux

```bash
git clone https://github.com/CyberdyneVulpine/qidi-filament-manager.git
cd qidi-filament-manager
bash install.sh qidi@<printer-ip>
```

## Windows

On Windows 10 or 11, use PowerShell instead:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1 qidi@<printer-ip>
```

That uses the `ssh` and `scp` that come with Windows. If they are missing, turn on OpenSSH Client under Settings > Apps > Optional features. The script copies the files with Unix line endings, then runs `install.sh` on the printer. `-ExecutionPolicy Bypass` applies only to that one run.

Use the account you normally use for SSH. It does not have to be the account that owns the catalog.

## Default Logins

If the password has never been changed, the factory login is:

- Plus 5 and Max 4: user `qidi`, password `qiditech`
- Plus 4 and the 3-series: user `mks`, password `makerbase`

`sudo` asks for that same password. SSH opens a new connection for each step, so the password comes up several times. The script says which step is about to ask. A repeated prompt is the next step. A wrong password is reported as incorrect.

On the printer itself:

```bash
bash install.sh
```

The installer finds the catalog, sees whether `qidi` or `mks` owns it, and copies the app to `/home/<owner>/filament-manager/`. The service runs as that user. Run `install.sh` again to update. A port you already set is kept.

## Port

The service listens on port **8091**. To use another port:

```bash
sudo systemctl edit filament-manager.service
```

```ini
[Service]
Environment=FILAMENT_MANAGER_PORT=8092
```

Then:

```bash
sudo systemctl restart filament-manager.service
```

Open `http://<printer-address>:<port>/`.

# Firmware Updates

In testing, a firmware update did not wipe Filament Manager or the modified filaments list, but that is still possible. A package can replace the catalog or remove the service. If that happens, run `install.sh` again, then restore a backup in Filament Manager. The details are in [technical-notes.md](technical-notes.md).

# Uninstall

## Linux

```bash
bash uninstall.sh qidi@<printer-ip>
```

On the printer itself, `bash uninstall.sh`.

## Windows

```powershell
powershell -ExecutionPolicy Bypass -File uninstall.ps1 qidi@<printer-ip>
```

From another computer the password is asked the same way as install: once to copy the script, again to connect, then once more for `sudo`. Uninstall stops the service and removes it. The app directory and the catalog stay. Delete `/home/<owner>/filament-manager` yourself if you want the files gone.

Logs: `journalctl -u filament-manager.service -e`

# Network & Security

The service listens on every interface and does not ask for a login, same as Fluidd and Moonraker on a stock QIDI. Do not forward this port to the internet.

# License

[MIT](LICENSE). Keep the copyright notice when you reuse or redistribute it.
