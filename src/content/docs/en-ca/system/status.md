---
title: Status
description: Health checks and a look at what ABM is doing.
---

**System > Status** runs health checks and lists anything wrong: failing download clients and indexers, root folder problems and an unreachable Libex. It also shows whether ABM could read its database, and whether the database connections are near their limit. When nothing is wrong it says "All systems healthy".

![System, Status on a phone: health checks, disk space, database and version](../../../../assets/docs/phone-system-status.jpg)

Health checks also run every 6 hours in the background. Connect can notify on **On Health Issue** and **On Health Restored**. See [Connect](/en-ca/settings/connect/).

A health check area, such as Libex, the root folders or Audiobookshelf, is announced once when it first has a problem, and again when it recovers. A problem that is still there at the next check is not announced again.

A root folder that doesn't answer within 10 seconds shows as "Unresponsive: <path>" instead of hanging the page, and nested root folders are named. A recycle bin that is a root folder, sits inside one or contains one is named too, with the root. See [Recycle Bin](/en-ca/settings/media-management/#recycle-bin). When ABM can't read its [Media Management settings](/en-ca/settings/media-management/#gotchas), **Root Folders** shows an error saying that files aren't deleted, moved or imported until you save those settings again. A **Reverse Proxy** warning appears when ABM suspects a proxy that sends no forwarding headers. See [Security](/en-ca/settings/security/#reverse-proxies). **More Info** at the bottom links the home page, the Discord, the source and the metadata site.

If you know Sonarr: it is the same idea as System > Status plus Health on one page.

## Gotchas

- A disabled download client is not treated as unhealthy.
- A download client is also listed when it has a finished download in a folder ABM can't reach. The message names the folder, and it goes away once ABM can reach it. See [Downloads finish but never import](/en-ca/troubleshooting/#downloads-finish-but-never-import).
- After an indexer or download client fails, ABM leaves it alone for a while. When that wait ends, its status can be unknown, because nothing has reached it since. ABM still uses it, and the next search, RSS sync or download check shows how it does. To find out sooner, run **Test All** on its settings page.
- An Audible account that needs to sign in again appears here as well as on the Audible settings page.
- An enabled import list that adds books automatically but points at a folder that isn't one of your root folders appears here as an error. See [Import Lists](/en-ca/settings/import-lists/#gotchas).
- When the Audiobookshelf connection is turned on, a check that finds an Audiobookshelf setting changed behind ABM's back sets it back and shows a warning listing what changed. If that included turning Audiobookshelf's file watcher back on, a second warning says "Restart Audiobookshelf, then press Enforce now." It stays until you press **Enforce now** or save the Audiobookshelf settings. If ABM sent a change it couldn't confirm, a warning lists the settings ABM sent. See [Settings ABM keeps in Audiobookshelf](/en-ca/settings/audiobookshelf/#settings-abm-keeps-in-audiobookshelf).
- While the Audiobookshelf connection is turned on, a warning such as "Audiobookshelf has not picked up 3 files ABM changed. See the Audiobookshelf Sync log for why." counts the files Audiobookshelf refused or didn't pick up after ABM told it about them, including any now sent once a day. It also counts files ABM is holding because it couldn't read their author and series names. The Audiobookshelf Sync task's log gives the reason for each. A file stops counting once Audiobookshelf picks it up or ABM changes that file again. See [Telling Audiobookshelf about changed files](/en-ca/settings/audiobookshelf/#telling-audiobookshelf-about-changed-files).
- While the Audiobookshelf connection is turned on, a warning that starts "Waiting for over a day" counts the files and library scans ABM is holding because Audiobookshelf still uses an old author or series name. Restart Audiobookshelf to clear it. The files it counts aren't in the "has not picked up" count, and neither are files waiting for a library scan held for the same reason. See [Renamed authors and series](/en-ca/settings/audiobookshelf/#renamed-authors-and-series).
- While the Audiobookshelf connection is turned on, a warning such as "Audiobookshelf still lists 2 books deleted in ABM. ABM removes them at its next Audiobookshelf check; see the Audiobookshelf Reconcile log for why." counts the books deleted with **Remove from Audiobookshelf** on that ABM hasn't removed from Audiobookshelf yet. See [Deleting books](/en-ca/settings/audiobookshelf/#deleting-books).
