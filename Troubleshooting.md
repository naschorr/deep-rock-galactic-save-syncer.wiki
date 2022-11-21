# Troubleshooting

## Missing Save File
Seeing the `Missing Save File` error in DRGSS? Use these steps to fix it.

### Missing Steam Save File
1. Make sure DRG is installed through Steam
2. Open up DRG and skip through the tutorial
3. Once you've loaded in to the space rig, close out of DRG
4. Open up DRGSS (or restart it if it's already open)
5. Sync your saves!
6. If you're still seeing this error:
    - Fully [exit out of Steam](https://raw.githubusercontent.com/naschorr/deep-rock-galactic-save-syncer/main/resources/images/exit_steam_guide.png)
        > This will force Steam to complete any waiting Steam Sync operations, and for fresh DRG installs it will force the library metadata to save. DRGSS needs the save file to be in place (so it knows what to name files that are being synced), and the library to update (so it can find the DRG save file directory)
    - Reopen Steam
    - Restart DRGSS

### Missing Xbox Save File
1. Make sure DRG is installed through Xbox
2. Open up DRG and skip through the tutorial
3. Once you've loaded in to the space rig, close out of DRG
4. Open up DRGSS (or restart it if it's already open)
5. Sync your saves!

## Restoring DRGSS Backups
DRGSS makes a backup before _every_ sync operation, and only cleans up that backup the next time your saves are synced (thus creating a new backup in the process). Thus, something goes horribly wrong, you can always manually retrieve your backup and restore it.

1. With the DRGSS app open, click on the <img src="https://raw.githubusercontent.com/naschorr/deep-rock-galactic-save-syncer/main/resources/icons_high_contrast/arrow_icon.png" width="24" /> button that corresponds to the file you want to restore.
2. A file explorer window will open, with the save file itself shown. Notice that there's the save file itself (its name is shown next to the button you just clicked), and the backup save file (it has the same name as the save file, but with `.backup` appended to it).
    > For example: If your Steam save file is called `39556378995428464_Player.sav`, then the backup would be `39556378995428464_Player.sav.backup`.
3. In the file explorer, delete the save file.
4. In the file explorer, rename the backup save file to remove the `.backup` suffix.
    > For example: If your Steam backup save file is called `39556378995428464_Player.sav.backup`, then rename it to be `39556378995428464_Player.sav`.
5. If DRGSS is still open, hit the `Refresh Save Files` button

## Using DRG's Save File Manager
DRG's actually got a pretty robust save file manager built into the game! From the escape menu, navigate to `Options`, then `Save Menu`.

### Restoring save files
Hit the `Restore Save` button near the top of the screen to see a list of all available save files (local and remote!). Find the one you want to restore and click on it. Confirm that you want to restore that save by hitting the `Yes` button at the confirmation interface that pops up.

## Logs
The logs are available at: `%localappdata%\Programs\deep-rock-galactic-save-syncer\resources\bin\logs`. The most recent log file will be `drgss.log`, but others will be of the pattern: `drgss.<date>.<index>.log` where `<date>` is the day DRGSS was ran, and `<index>` is just a counter (starting at 0) to separate individual log files. For example, `drgss.20221120.1.log` would be the second log file on November 20th, 2022.

If you're having issues with DRGSS, please provide a log file alongside the issue if possible.