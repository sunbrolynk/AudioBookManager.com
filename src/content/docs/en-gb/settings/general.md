---
title: General
description: Host, security, logging and backups.
---

**Settings > General** has sections for Host, Security, Logging and Backups. Security has [its own page](/en-gb/settings/security/). The proxy lives on [Network](/en-gb/settings/network/).

![Settings, General: host, port and security](../../../../assets/docs/settings-general.jpg)

## Host

:::caution[Not recommended]
I don't recommend putting ABM on the internet, the same advice the Servarr apps give. Reach it from outside through a VPN such as WireGuard or Tailscale. If you proxy it anyway, the guide is here: [Reverse proxy](/en-gb/guides/reverse-proxy/).
:::

| Setting | Default | Effect |
|---|---|---|
| Bind Address | `0.0.0.0` | Address to listen on. `*` and `0.0.0.0` both mean every interface. Needs a restart |
| Port Number | 5173 | Needs a restart |
| URL Base | empty | A path prefix, for reverse proxy sub-folders such as `/audiobook-manager`. Letters, digits and `. _ ~ / -` only. ABM still answers at the root too. Needs a restart |
| Instance Name | Audiobook Manager | Fills `{instance_name}` in notifications and is the name Prowlarr sees. Needs a restart |
| Application URL | empty | The external address, including `http(s)://`, port and URL base. Fills `{app_url}` in notifications. Needs a restart |
| Enable SSL | off | ABM also serves HTTPS itself, on the SSL Port, and keeps serving plain HTTP on the Port Number. Takes a certificate path and a key path. If the certificate won't load or the SSL Port can't be opened, ABM logs an error and serves HTTP only. Needs a restart |
| SSL Port | 3715 | The HTTPS port, shown when SSL is on. Must differ from the Port Number. Needs a restart |

In Docker, publish the Port Number in your compose file, and the SSL Port too when SSL is on. See [Environment variables](/en-gb/configuration/).

## Logging

| Setting | Default |
|---|---|
| Log Level | Info |
| Console Log Level | Info. What the console, or `docker logs`, shows |
| Log File Retention | 30 days, 0 keeps forever, 365 at most |
| Activity Log Retention | 90 days, 0 keeps forever, 365 at most |
| Book History Retention | 0 (keep), 365 at most |
| Notifications Retention | 30 days, 0 keeps forever, 365 at most. Notifications that still need attention are kept |
| Security Log Retention | 30 days, 7 at least, 365 at most. Never Delete Security Logs keeps them forever |
| Automatic Cleanup | on |
| Cleanup Time | 03:00 |
| SQL Logging | off. Very verbose. Writes each database query to `app.log`, and to the console at Info or Debug, without the values in it |
| Parser Log Level, Matcher Log Level | Info. High volume at Debug |

If the saved logging settings can't be read, this section says so and shows the defaults. Old logs and history aren't removed until you save. Set what you want, how long each is kept included, and save. You can save the defaults as they are too. If you've only changed another section, the first save covers just that one, so save again for the logging settings.

The same notice appears when only one retention value can't be read. That field shows its default, and the other retention values shown are your own. The cleanup keeps everything of that kind until you save, cleans the rest, and its result names the value to set again. Check that field first, because saving stores the number shown.

If the saved **Automatic Cleanup** setting can't be read, cleanup stays off and this section says so. The setting shows as off, so turn it back on if you want it, and save. If the saved cleanup time can't be read, this section says so too, and cleanup runs at the time shown until you save.

See [Logs](/en-gb/system/logs/) and the [Activity Log](/en-gb/system/activity-log/).

## Backups

| Setting | Default | Effect |
|---|---|---|
| Backup Folder | `/config/backups` | Where backups go. If the saved folder can't be created, such as on an unmounted share, backups go to the default folder and the log says why. A system folder, ABM's data or program folder, or a folder holding one, a folder that is, holds or sits inside a recycle bin or root folder, or one that is, or sits inside, a Blackhole client's folder is refused with the reason. The Local Storage backup folder is checked too when it follows this one, and so is the default folder when you clear the field. The folder already in use isn't checked again when you save other backup settings |
| Automatic Backups | off | Scheduled backups |
| Schedule Frequency | Daily | Daily, weekly or monthly, with day and time. Or Use Cron Expression. Day of Week is 0 to 6 from Sunday (a cron `0` is Sunday too) and Day of Month is 1 to 28; anything else is refused with HTTP 422. A schedule or cron expression ABM cannot build is refused with HTTP 400 that names the field, and nothing is saved |
| Backup Retention | 28 days | 0 keeps forever |
| Auto-Export on Backup | on | After each manual or scheduled backup, send it to export targets marked Auto |
| Export Targets | none | Remote destinations: SFTP, SCP, FTPS, FTP, S3 or rclone. Saving a new target, or one that now sends backups somewhere else, asks for your current password. Deleting an rclone remote asks you to type `delete` |

If the saved backup settings can't be read, this section says so and shows the defaults. Until you save new ones, no ABM backup is made: each one fails with that reason, such as "The saved backup settings can't be read", before it writes anything. ABM removes no folder in that time either. See [Gotchas](/en-gb/settings/media-management/#gotchas).

To repair them, set what you want, the backup folder included, add your export targets again with their passwords, and save. That replaces everything saved before, export targets and their stored passwords and keys included. You can save the defaults as they are too. If you've only changed another section, the first save covers just that one, so save again for the backup settings. If you picked targets for your Local Storage backups, those picks are cleared and their export turns off. Pick the targets again and turn **Auto-Export on Backup** back on under [Storage Backups](/en-gb/settings/metadata/#storage-backups).

If the Local Storage backup settings can't be updated during a save here, your backup settings are still saved. A warning says that the Local Storage ones couldn't be updated, so they may still name deleted export targets.

If only the saved **Backup Retention** can't be read, or is below 0, backups are still made but no old backup is removed. A scheduled backup's result says so, and **Backup Now** on [System > Backups](/en-gb/system/backups/) shows a warning. This section says so and shows 28 days. Set it before you save anything else here, because saving stores the number shown.

If only some of the saved export targets are damaged, backups are still made and the other targets still get them. Any export meant for all your **Auto** targets shows as failed for the damaged ones. Set the damaged targets up again here and save, and if you had picked one for your Local Storage backups, pick it again there. A target whose saved type or port can't be used fails on its own, and the error asks you to set it again. ABM may ask for that target's password again too.

If **Auto-Export on Backup**, or a target's **Auto** mark or on/off setting, can't be read, it counts as off for automatic exports, and the backup's result says so. This page shows it as off, without a notice, so turn it back on before you save. A certificate check that can't be read stays on.

Connecting or deleting a cloud storage account can work while ABM can't update its rclone config file, such as when the disk is full. The message then says what was done and that the file is behind. ABM removes the outdated file and writes a new one the next time it uses rclone. If it can't remove it either, the file still holds what was saved before, a deleted account's access included, until ABM next uses rclone or starts and can update it. You don't have to connect or delete the account again.

If the saved cloud storage accounts can't be read, **Connected Accounts** shows an error with the reason. A backup sent to one fails for that target only. Connecting an account then starts a new list with only that one, so connect the others again.

See [Backups](/en-gb/system/backups/).
