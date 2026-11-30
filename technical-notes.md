# Technical Notes

## Catalog

On current Plus 5, Max 4, and other printers that use this touchscreen client, `qidiclient` opens:

```text
/home/qidi/QIDI_Client/resource/filament_config/filament-0.4.json
```

Older images use `/home/mks` with the same path under that home. The app uses whichever of those files it finds. If neither exists, the page says this printer's touchscreen does not use that catalog.

Python 3.9's standard library is enough. Nothing is installed with pip.

## Required Filaments

`QIDI PLA Basic` (`QFA00`) and `QIDI PLA Rapido` (`QFA02`) are marked Required.

Klipper's filament code uses `QFA00` as its default, and `LOAD_FILAMENT_CONTROL` looks it up alongside the slot's id on every load. Without `QFA00`, loading any material shuts Klipper down, even after a full reboot. `QFA02` is what that code's legacy RFID table gives for `1`, the value box slots hold until a material is chosen.

The page will not remove, hide, or re-id either one. Apply and Restore refuse a catalog that lacks them.

[touchscreen-klipper-materials.md](https://github.com/CaelanBorowiec/Qidi-Print-Configs/blob/main/docs/touchscreen-klipper-materials/touchscreen-klipper-materials.md) has the Klipper side of this.

## Slots in Use

A row that a slot is using, according to `filament_slotN` in `printer_data/config/saved_variables.cfg`, is marked In use. It cannot be hidden, removed, or given a different id, and a backup without its id cannot be restored. Loading a slot whose id is missing from the catalog shuts Klipper down.

Apply is still allowed when Klipper is already shut down, which is how you recover from that crash. The last row in the catalog cannot be removed.

## Apply, Restart, and Reboot

Adds, edits, removals, hides, unhides, and restores stay staged. The catalog file is unchanged until Apply Changes.

Apply saves one backup, writes the staged catalog, sends `FIRMWARE_RESTART` through Moonraker on `127.0.0.1:7125`, waits for Klipper to report `ready`, then restarts `qidi-client.service`. It takes about 20 seconds. Klipper keeps its own copy of the catalog and reads it only when it starts. Selecting a material that copy does not have shuts Klipper down.

Moonraker's `/printer/firmware_restart` takes the request without a login on the local network. Before restarting Klipper, Apply checks that the touchscreen sudoers rule is in place, so it does not leave Klipper restarted with the screen still on the old list.

The arrow on Apply Changes opens two more actions. Restart touchscreen runs `systemctl restart qidi-client.service` only. It is refused while Klipper has an older catalog, and is still useful for clearing a stuck popup. Reboot printer runs `systemctl reboot`. The page says the printer is rebooting, then the reboot runs about two seconds later. This is a Linux reboot. Apply is what catalog edits need.

All three actions wait while Moonraker reports a print as running or paused, and the page shows a single "printer is busy" message. `print_stats.state` must be `standby`, `complete`, `cancelled`, or `error`.

Restarting the screen and rebooting need root. When `qidi-client.service` is installed, `install.sh` allows this one command for the app user:

```text
/bin/systemctl restart qidi-client.service
```

It also allows `/bin/systemctl reboot`, even when `qidi-client.service` is missing. If the touchscreen unit is not on the printer, the app still runs and Restart touchscreen stays off. A printer that already has the app needs `install.sh` again before Reboot printer is permitted.

The page shows a banner when the catalog has changed since Klipper or the touchscreen last read it. Klipper counts as up to date after its service starts, or after an Apply from this page in the current boot. A `FIRMWARE_RESTART` sent from somewhere else is not seen, so the banner can stay up until the next Apply.

## Backups

Back up now saves a copy without editing. One copy sits beside the catalog. The other goes in that user's `printer_data/config`, which Fluidd can already show. The page lists each backup once, with where its copies are, and can download, restore, or delete it. Delete removes both copies.

The installer saves one backup the first time it runs, marked Install on the page. That one cannot be deleted from the page. Re-running the installer makes a new one only if both of its copies are gone.

## Hidden Rows and Custom IDs

Hide parks a material in `filament-manager/state/hidden.json` and takes it out of the load menu. Unhide puts that same entry back. Show hidden lists the parked ones. Deleting a hidden material does not change the load menu by itself.

The first time the app reads the catalog, it records the filament ids already in the file under `filament-manager/state/` on that printer. Ids that show up later are marked Custom. That record stays on the printer.

## Adding a Row

You set a single-word vendor, the material, and the stored type. The load menu shows the vendor and material as two parts. After you select the row, the filament line is both together. The id is optional: leave it blank, or use Generate, and the page takes the copied material's id and counts up its number to the next unused one (`QFA01` becomes `QFA02`). Nozzle and chamber are optional.

## Firmware Updates

In testing, a firmware update did not wipe Filament Manager or the modified filaments list, but that is still possible. A package can replace `QIDI_Client` and can remove a unit under `/etc`. This app lives outside `QIDI_Client`. If an update removes the service, run `install.sh` again.

The catalog file itself is inside `QIDI_Client`, so an update can replace `filament-0.4.json`. Backups in `printer_data/config` are outside that tree. Restore one in Filament Manager, then Apply Changes.
