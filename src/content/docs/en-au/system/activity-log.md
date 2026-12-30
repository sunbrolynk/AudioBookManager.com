---
title: Activity Log and Events
description: The record of what happened, and how it differs from Logs.
---

ABM keeps three kinds of record.

![System, Activity Log: imports and metadata refreshes with their source](../../../../assets/docs/system-activity-log.jpg)

![System, Events: the same activity as a compact table](../../../../assets/docs/system-events.jpg)

| Where | What it is |
|---|---|
| **System > Events** and **System > Activity Log** | The activity log: a database list of things that happened. Events is the severity-filtered view. Activity Log (titled Activity History) filters by category and searches the message, and shows before and after state |
| **System > Log Files** | Text log files with the full detail. See [Logs](/en-au/system/logs/) |
| **Activity > History** | Grabs, imports, failures, and deleted, renamed or moved books. See [Activity](/en-au/using/activity/) |

## What gets recorded

Finished background tasks (one summary row each), manual changes to clients, indexers, profiles, tags, notifications, root folders, import lists and so on, indexers from Prowlarr skipped because you have your own, grabs (who started them) and grabs that failed, at the indexer or on the download clients, conversions, Audible download failures, backups, a start-up step that failed, and files a book delete left on disk.

Each entry has one category, and the Activity Log filters by them: Authors, Books, Conversions, Downloads, Files, Imports, Series and System.

## Privacy

Entries never contain URLs, hosts, usernames, passwords, keys, tokens or raw error text from a client or service. Objects are named by the name you gave them. Saves of ABM's own settings list which settings changed, not their values. There are two exceptions. The first is the [Audiobookshelf settings ABM keeps](/en-au/settings/audiobookshelf/#settings-abm-keeps-in-audiobookshelf): those entries show each setting's old and new value, which is on or off, or for the metadata order, what was wrong with it and that it went back to the default. The second is a delete that [left files on disk](#files-a-delete-left-on-disk): those entries give full folder and file paths and why each stayed, which can include the user ABM runs as. Read them before you share them.

## Quiet by design

A background task's entry names the task and says how it ended:

- finished, with counts of what it did, such as "Recycle Cleanup finished: 12 files removed, 340 megabytes freed." A count of zero is left out;
- finished with errors, such as "Library Import finished with errors: 3 imported, 1 failed. Open the log for details.";
- failed: "Library Scan failed. Open the log for details.";
- stopped: "Library Scan stopped."

"Open the log for details." is added only when the run kept a log. An entry never quotes a task's error. What went wrong is in the run's log, which **View Related Logs** opens.

A run you start is always recorded, and so is any run you stop. A scheduled run is recorded only when:

- it failed, unless it failed the same way as the run before it;
- it finished after the run before it failed;
- it finished with errors, unless they were the same errors as the run before it;
- it changed something, such as a sync or cleanup that added or removed something, a health check whose problems changed, a new ABM version, or a backup.

A scheduled run that did nothing writes nothing. Cover caching is never recorded, and [Tasks](/en-au/system/tasks/) lists those runs. Audible downloads, conversions, catalog population and Organize Books write their own entries, so their task adds one only when it failed before writing its own. When an interrupted Organize Books, backup or export resumes, its task adds a **task resumed** entry as well.

A conversion job writes its own entry when it fails, when it is cancelled or restarted, and when it is paused, held or resumed. A failed conversion's entry names the operation and the book. A conversion whose steps after the import failed names those steps, such as Auto-tagging, without the reason. One that couldn't remove every original it was set to delete says so, one whose merged file isn't as long as its original files together says that, and that they were kept when **Delete Original** was on, and a book **Auto-Reformat on Import** couldn't convert gets an entry with the reason. Other failure entries work the same way: a failed grab, Audible download, series or author catalog, or start-up step says what failed, and the reason is in [Log Files](/en-au/system/logs/).

## Files a delete left on disk

When you delete a book with its files and some of them can't be deleted or moved to the recycle bin, or its root folder is offline (missing, not answering, there but not listable, or empty like an unmounted share while the book still has files there), the book is still deleted and an error entry in the Files category says what stayed. Its source is user when you deleted the book, and system when an import list cleanup did. It names the book, its folder and each file left on disk with the reason, up to 5 and then how many more. When the root folder is offline it names the folder and why instead, since ABM can't see the files in it. When every file went but the folder stayed, because something else in it couldn't be deleted or the folder itself couldn't be removed, the entry says the folder was left on disk and why. That covers deleting books from the library, deleting a series or author with their books, deleting a root folder with its books' files, and an import list cleanup set to **Remove Audiobook and Delete Files**. Unlike the other failure entries, this one quotes the reason, because once the book is gone nothing else in ABM points at those files.

If ABM can't get into the book's folder, or a folder above it, nothing is deleted and the book is kept. See [Gotchas](/en-au/settings/media-management/#gotchas).

## Retention

**Activity Log Retention** in General deletes entries after 90 days by default. 0 keeps them. Log files have their own retention (30 days).

## View Related Logs

An entry written by an operation that keeps its own log, such as a background task, has **View Related Logs**. It opens that log in [Log Files](/en-au/system/logs/) at the line where the entry was written, or for a failed task, at the log's last warning or error. A task cut off by a restart links its log too. If the operation is still running, the log opens with **Live** on and keeps following it.

Entries from the automatic check of the [Audiobookshelf settings ABM keeps](/en-au/settings/audiobookshelf/#settings-abm-keeps-in-audiobookshelf) open the check's log. Entries from saving those settings or pressing **Enforce now** have no link.

In the Activity Log, open an entry's **Details** to find the link. In Events it is on each row, and on a phone in the sheet a row opens.

An entry has the link only when ABM recorded which log it belongs to. If that log has since been deleted, Log Files says it no longer exists.
