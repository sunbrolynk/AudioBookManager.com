---
title: Backups
description: Back up, export and restore ABM.
---

**System > Backups** creates and restores backups. **Backup Now** makes one. Schedules, retention and export targets are under [General](/en-ca/settings/general/).

![System, Backups: the list of backups with their size and date](../../../../assets/docs/system-backups.jpg)

## What is in a backup

An encrypted archive with a consistent copy of the database (`database.db`), the settings (`settings.json`) and a manifest. Also include `/config` in your own backups for the covers and the app secret file.

The Audiobookshelf API key is part of the backup, stored encrypted. It won't decrypt under a different `APP_SECRET`, so enter it again if you restore with another one.

## Restoring

Pick one from the list, or upload a backup file (up to 500 MiB). A copy of the live database is saved first. Restoring cannot be undone. Deleting a backup asks you to type `delete` to confirm.

If a delete is refused, the confirm stays open, the backup stays in the list, and the failure is recorded in the [Notification Center](/en-ca/system/notifications/) with the server's reason. Over the API a delete answers 404 for a backup that isn't there, 403 for a path outside the backup folder and 500 if the file can't be removed. A backup that fails to create answers 500.

A restore asks for your current password, since it replaces the whole database. Only encrypted `.backup` files restore. Unencrypted backups from versions before 0.14 are no longer accepted, so make a new backup from a current install. The whole backup is checked before anything is replaced, and one that can't be restored without sending ABM back to first-run setup is refused untouched.

Only one restore runs at a time. A second one, from another tab or a double press of Enter, is refused with "A restore is already running." (HTTP 409).

By default a restore does not bring back your **network and proxy settings** (the connection on [Network](/en-ca/settings/network/)) or **security settings** (authentication mode, credentials, trusted networks), so an old backup can't swap out your connection or turn security off. Your current ones are kept and the result says so. The page has no switch for this. Only an API call to `restore-upload` with `restore_security_settings=true` brings them back, so an uploaded archive can never switch sign-in off just by being restored.

Restoring the security settings (through the API) signs out every session, so you sign in again. Open pages lose their live connection when that happens, and a tab you left open needs a reload. A restore that fails part way also closes open connections, since it may already have swapped the database.

Restoring a backup by name answers 404 if the file is not in the list. A backup that is refused or cannot be decrypted answers 400 with the reason, and the refusal is recorded in the [Activity Log](/en-ca/system/activity-log/).

A backup made on an older version is upgraded to the current schema as part of the restore, before it replaces the live database, so no restart is needed. A backup from a newer version, or a file that isn't an ABM database, is refused with a 400 and the live database is left untouched.

After a restore, the restored schedules for the ABM backup and the Local Storage backup take effect right away, with no restart.

A backup is refused, with nothing changed, if it holds unexpected entries, is not a valid SQLite database, or is a legacy backup from before the SQLite move.

## Local Storage backups

The library kept by [Local Storage](/en-ca/metadata/control/#local-storage) has its own backups, made and restored under [Storage Backups](/en-ca/settings/metadata/#storage-backups). They do not appear in this list. Deleting an export target under [General](/en-ca/settings/general/) also removes it from the Local Storage backup's chosen targets. An ABM backup carries the Local Storage switch and its backup schedule, not the stored lookups.

## Export targets

SFTP, SCP, FTPS, FTP, S3 or an rclone remote. A target marked **Auto** receives each backup, manual or scheduled, as long as **Auto-Export on Backup** is on under [General](/en-ca/settings/general/). A manual **Backup Now** queues the export as a task, and the button stays busy until the export has finished. One export from the list runs at a time, and the **Export** controls of the backups it covers stay busy until it ends. The result is recorded in the [Notification Center](/en-ca/system/notifications/), and a backup that is created but not exported records the warning "Backup not exported" there. If an export fails, the error names the target and the reason (could not connect, permission denied for a named folder, a folder that couldn't be created, a server that wouldn't accept the backup in a named folder, path not found, out of space, or a pointer to the log), never a bare "all exports failed". Over the API an export answers 400 when export settings or targets are missing, 404 for a backup or target that doesn't exist, and 502 when the transfer fails, with the per-target results still in the response body. Rclone remote names may use letters, digits, `_`, `.` and `-`. The name stays as you type it and is checked against that rule as you go, with Connect disabled until it passes.

SFTP, SCP, FTPS and FTP exports upload under a temporary name (the backup name plus `.part`) and take the real name only once the upload finishes, replacing a backup with the same name, so an interrupted upload never leaves a cut-off backup. A failed upload removes the temporary file, unless the old backup was already removed, in which case the finished `.part` file is kept as the copy on the server.

Each export and each **Test connection** (the check mark on a saved target) writes its own log file, which the result links to, even when it fails. See [Logs](/en-ca/system/logs/).

### SFTP and SCP host keys

ABM trusts the server's host key the first time it connects, saves it on the target, and shows its fingerprint as **Host Key** in the target's dialog. Compare it with `ssh-keygen -lf` on the server. Later connections must offer the same key. If it differs, ABM refuses before sending the password, says which fingerprints it saw, and writes the refusal to the security log. If the change is expected, open the target, press **Forget host key**, confirm and save. The next connection trusts whatever the server presents. Changing the host, port or type of a target also drops the saved key.

## Gotchas

- A retention prune that can't remove one old backup carries on with the rest.
- The Docker image and your compose file are not in the backup. Keep the compose file.
- Keep the app key backed up alongside your backups: your `APP_SECRET`, or the `/config/app_secret` file if you didn't set one. Without it, stored credentials, including export target passwords and S3 secret keys, cannot be decrypted after a restore on another host, and Test and Export ask you to re-enter them.
