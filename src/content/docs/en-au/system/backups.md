---
title: Backups
description: Back up, export and restore ABM.
---

**System > Backups** creates and restores backups. **Backup Now** makes one. Schedules, retention and export targets are under [General](/en-au/settings/general/).

![System, Backups: the list of backups with their size and date](../../../../assets/docs/system-backups.jpg)

## What is in a backup

An encrypted archive with a consistent copy of the database (`database.db`), the settings (`settings.json`) and a manifest. Also include `/config` in your own backups for the covers and the app secret file.

The Audiobookshelf API key is part of the backup, stored encrypted. It won't decrypt under a different `APP_SECRET`, so enter it again if you restore with another one.

## Your password

A backup holds your settings and stored keys, so downloading, exporting and restoring one ask for your current password. If no password is set, none is needed, so leave the field blank. A wrong or missing password is refused with HTTP 403. A wrong one counts as a failed sign-in in the security log, and a missing one does not. See [Security](/en-au/settings/security/#password-confirmation).

**Download** on several selected backups asks once, then saves the files one after another.

Over the API, a backup downloads with `POST /api/settings/general/backup/download/{filename}` and exports with `POST /api/settings/general/backup/export/{filename}`, each with `current_password` in the JSON body. Queueing an export with `POST /api/tasks` takes `current_password` at the top level, beside `payload`, so it is never stored with the task.

## Restoring

Pick one from the list, or upload a backup file (up to 500 MiB). Just before the swap, ABM saves a snapshot of the live database beside it, with any changes not yet written into the database file. A restore that is refused before the swap leaves no copy behind. Restoring cannot be undone. Deleting a backup asks you to type `delete` to confirm.

If a delete is refused, the confirm stays open, the backup stays in the list, and a pop-up message gives the server's reason. When you delete several and some are refused, the rest are still deleted and the confirm keeps only the refused ones. If more than one was refused, the [Notification Center](/en-au/system/notifications/) lists each with its reason. Over the API a delete answers 404 for a backup that isn't there, 403 for a path outside the backup folder and 500 if the file can't be removed. A backup that fails to create answers 500.

A restore asks for your current password, since it replaces the whole database. Only encrypted `.backup` files restore. The whole backup is checked before anything is replaced, and one that can't be restored without sending ABM back to first-run setup is refused untouched.

Only one restore runs at a time. A second one, from another tab or a double press of Enter, is refused with "A restore is already running." (HTTP 409).

By default a restore does not bring back your **network and proxy settings** (the connection on [Network](/en-au/settings/network/)) or **security settings** (authentication mode, credentials, trusted networks), so an old backup can't swap out your connection or turn security off. Your current ones are kept and the result says so. If your WireGuard tunnel can't be kept with that backup, the outbound connection is set to none and the result tells you to choose one again. The page has no switch for this. Only an API call to `restore-upload` with `restore_security_settings=true` brings them back, so an uploaded archive can never switch sign-in off just by being restored.

Restoring the security settings (through the API) signs out every session, so you sign in again. Open pages lose their live connection when that happens, and a tab you left open needs a reload. A restore that fails part way also closes open connections, since it may already have swapped the database.

<<<<<<< HEAD
Restoring a backup by name answers 404 if the file is not in the list. A backup that is refused or cannot be decrypted answers 400 with the reason, as does a restore with nothing to restore, and the refusal is recorded in the [Activity Log](/en-au/system/activity-log/).
=======
Restoring a backup by name answers 404 if the file is not in the list. A backup that is refused or cannot be decrypted answers 400 with the reason, and the refusal is recorded in the [Activity Log](/en-au/system/activity-log/). A backup that holds neither the database nor any settings ABM can restore is refused too, with "Nothing was restored: the backup has no database or settings." An API call that turns off both `restore_database` and `restore_settings` answers "Nothing was restored: neither the database nor the settings were chosen." When the database isn't restored and the only settings in the backup are the security and network ones, which stay out unless you ask for them, the answer is "Nothing was restored: the backup's only settings are the security and outbound connection ones, which were not chosen."
>>>>>>> origin/main

A backup made on an older version is upgraded to the current schema as part of the restore, before it replaces the live database, so no restart is needed. A backup from a newer version, or a file that isn't an ABM database, is refused with a 400 and the live database is left untouched. A backup whose contents ABM doesn't recognise is refused with a reason that says it may have been made by a newer version of ABM.

Work that was unfinished when the backup was made is not carried over. Waiting and running tasks, conversions, waiting grabs and delayed releases are ended, so an old backup doesn't start them again. The books behind those grabs and releases stay wanted. A conversion someone had paused stays paused, unless its finished parts are gone. The ended tasks show as cancelled in [Tasks](/en-au/system/tasks/), with the reason.

After a restore, the restored schedules for the ABM backup and the Local Storage backup take effect right away, with no restart.

Books, series and authors you add after a restore get higher numbers than any used before it, so the number in a page's address can jump by 100,000 or more. That way, a delete still queued from before the restore, or a page you left open, can't act on something you add afterwards.

A backup is refused, with nothing changed, if it holds unexpected entries, is not a valid SQLite database, or is a legacy backup from before the SQLite move.

## Local Storage backups

The library kept by [Local Storage](/en-au/metadata/control/#local-storage) has its own backups, made and restored under [Storage Backups](/en-au/settings/metadata/#storage-backups). They do not appear in this list. Deleting an export target under [General](/en-au/settings/general/) also removes it from the Local Storage backup's chosen targets. An ABM backup carries the Local Storage switch and its backup schedule, not the stored lookups.

## Export targets

SFTP, SCP, FTPS, FTP, S3 or an rclone remote. Saving a new target, one that now sends backups somewhere else (its type, host, port, TLS check, user name, path, S3 endpoint, bucket, region or access key, or its rclone remote or path), or one whose saved host key you forget, asks for your current password. Changing only a target's name, password, **Auto** mark or on/off, or the backup schedule, doesn't. A target marked **Auto** receives each backup, manual or scheduled, as long as **Auto-Export on Backup** is on under [General](/en-au/settings/general/). A manual **Backup Now** queues the export as a task, and the button stays busy until the export has finished. One export from the list runs at a time, and the **Export** controls of the backups it covers stay busy until it ends. The result is recorded in the [Notification Center](/en-au/system/notifications/), and a backup that is created but not exported shows the warning "Backup not exported". If it goes to some targets but a damaged one gets nothing, the warning is "Backup not exported to every target". When the backup is fine but the saved **Backup Retention** can't be read, it is "Old backups not removed". If an export fails, the error names the target and the reason (could not connect, permission denied for a named folder, a folder that couldn't be created, a server that wouldn't accept the backup in a named folder, path not found, out of space, or a pointer to the log), never a bare "all exports failed". Over the API an export answers 400 when export settings or targets are missing, 404 for a backup or target that doesn't exist, and 502 when the transfer fails, with the per-target results still in the response body. An export without a `target_id` goes to every **Auto** target. If it may have missed a damaged one, the results hold an extra failed one named "Export targets". It answers 502 only when no target got the backup. Rclone remote names may use letters, digits, `_`, `.` and `-`. The name stays as you type it and is checked against that rule as you go, with Connect disabled until it passes.

<<<<<<< HEAD
SFTP, SCP, FTPS and FTP exports upload under a temporary name (the backup name, eight random characters and `.part`) and take the real name only once the upload finishes, replacing a backup with the same name, so an interrupted upload never leaves a cut-off backup. If ABM itself is cut off during an upload, the `.part` file can stay on the target until that backup has been sent there again in full. A failed upload removes the temporary file, unless the old backup was already removed, in which case the finished `.part` file is kept as the copy on the server.
=======
SFTP, SCP, FTPS and FTP exports upload under a temporary name (the backup name plus `.part`) and take the real name only once the upload finishes, replacing a backup with the same name, so an interrupted upload never leaves a cut-off backup. For FTPS, ABM checks the server's certificate unless you turned that off for the target. A failed upload removes the temporary file, unless the old backup was already removed, in which case the finished `.part` file is kept as the copy on the server.
>>>>>>> origin/main

Each export and each **Test connection** (the check mark on a saved target) writes its own log file, even when it fails. An export's notification links to its log, and a test's log is under [Log Files](/en-au/system/logs/).

### SFTP and SCP host keys

ABM trusts the server's host key the first time it connects, saves it on the target, and shows its fingerprint as **Host Key** in the target's dialog. Compare it with `ssh-keygen -lf` on the server. Later connections must offer the same key. If it differs, ABM refuses before sending the password, says which fingerprints it saw, and writes the refusal to the security log. If the change is expected, open the target, press **Forget host key**, confirm and save with your current password. The next connection trusts whatever the server presents. Changing the host, port or type of a target also drops the saved key.

## Gotchas

- A backup joins the list only once it is whole. If one is cut off, its temporary folder in the backup folder is removed the next time ABM starts or makes a backup.
- A retention prune that can't remove one old backup carries on with the rest.
- A backup whose saved settings can't be read fails before it writes anything, and the error names the reason, such as "The saved backup settings can't be read". To repair them, see [General](/en-au/settings/general/#backups), or [Storage Backups](/en-au/settings/metadata/#storage-backups) for the Local Storage ones.
- If a saved export target is damaged, the backup is still made and the other targets still get it. A scheduled backup then shows as failed, with the export as the reason. Set the target up again under [General](/en-au/settings/general/#backups).
- If the saved choice of targets for Local Storage backups can't be read, a backup goes only to the picked targets ABM can still read, and it shows as failed. Pick them again under [Storage Backups](/en-au/settings/metadata/#storage-backups).
- The Docker image and your compose file are not in the backup. Keep the compose file.
- Keep the app key backed up alongside your backups: your `APP_SECRET`, or the `/config/app_secret` file if you didn't set one. Without it, stored credentials, including export target passwords and S3 secret keys, cannot be decrypted after a restore on another host, and Test and Export ask you to re-enter them.
