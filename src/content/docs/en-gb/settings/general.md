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
| Bind Address | `*` | Address to listen on. Needs a restart |
| Port Number | 5173 | Needs a restart |
| URL Base | empty | A path prefix, for reverse proxy sub-folders such as `/audiobook-manager`. Needs a restart |
| Instance Name | Audiobook Manager | Shown in the tab and used as the syslog app name |
| Application URL | empty | The external address, including `http(s)://`, port and URL base |
| Enable SSL | off | ABM serves HTTPS itself. Takes a certificate path and a key path. Needs a restart |

In Docker the environment variables `PORT` and the compose port mapping are what matter in practice. See [Environment variables](/en-gb/configuration/).

## Logging

| Setting | Default |
|---|---|
| Log Level | Info |
| Console Log Level | Info |
| Log File Retention | 30 days, 0 keeps forever, 365 at most |
| Activity Log Retention | 90 days, 0 keeps forever, 365 at most |
| Book History Retention | 0 (keep), 365 at most |
| Notifications Retention | 30 days, 0 keeps forever, 365 at most. Notifications that still need attention are kept |
| Security Log Retention | 30 days, 7 at least, 365 at most. Never Delete Security Logs keeps them forever |
| Automatic Cleanup | on |
| Cleanup Time | 03:00 |
| SQL Logging | off. Very verbose |
| Parser Log Level, Matcher Log Level | Info. High volume at Debug |

See [Logs](/en-gb/system/logs/) and the [Activity Log](/en-gb/system/activity-log/).

## Backups

| Setting | Default | Effect |
|---|---|---|
| Backup Folder | `/config/backups` | Where backups go. If the saved folder can't be created, such as on an unmounted share, backups go to the default folder and the log says why. A system folder, ABM's data folder or a folder holding it, or a folder that is, holds or sits inside a recycle bin or root folder is refused with the reason |
| Automatic Backups | off | Scheduled backups |
| Schedule Frequency | Daily | Daily, weekly or monthly, with day and time. Or Use Cron Expression. Day of Week is 0 to 6 from Sunday (a cron `0` is Sunday too) and Day of Month is 1 to 28; anything else is refused with HTTP 422. A schedule or cron expression ABM cannot build is refused with HTTP 400 that names the field, and nothing is saved |
| Backup Retention | 28 days | 0 keeps forever |
| Auto-Export on Backup | on | After each manual or scheduled backup, send it to export targets marked Auto |
| Export Targets | none | Remote destinations: SFTP, SCP, FTPS, FTP, S3 or rclone. Saving a new target, or one that now sends backups somewhere else, asks for your current password. Deleting an rclone remote asks you to type `delete` |

If the saved backup settings can't be read, a backup fails with that reason, such as "The saved backup settings can't be read", before it writes anything, and ABM removes no folder until they can be read. See [Gotchas](/en-gb/settings/media-management/#gotchas).

See [Backups](/en-gb/system/backups/).
