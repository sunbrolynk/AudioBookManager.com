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
| **Activity > History** | Download history only. See [Activity](/en-au/using/activity/) |

## What gets recorded

Finished background tasks (one summary row each), manual changes to clients, indexers, profiles, tags, notifications, root folders, import lists and so on, grabs (who started them), conversions, Audible download failures, backups and a start-up step that failed.

Each entry has one category, and the Activity Log filters by them: Authors, Books, Conversions, Downloads, Files, Imports, Series and System.

## Privacy

Entries never contain URLs, hosts, usernames, passwords, keys, tokens or raw error text from a client or service. Objects are named by the name you gave them. Saves of ABM's own settings list which settings changed, not their values. The one exception is the [Audiobookshelf settings ABM keeps](/en-au/settings/audiobookshelf/#settings-abm-keeps-in-audiobookshelf): those entries show each setting's old and new value, which is on or off, or for the metadata order, what was wrong with it and that it went back to the default.

## Quiet by design

A scheduled run that was idle writes nothing. A repeat of the same failure writes nothing, but a recovery does. A manual run is always recorded.

## Retention

**Activity Log Retention** in General deletes entries after 90 days by default. 0 keeps them. Log files have their own retention (30 days).

## View Related Logs

:::caution[Coming in a later release]
View Related Logs on Activity Log and Events entries is not in a released version yet.
:::

An entry written by an operation that keeps its own log, such as a background task, has **View Related Logs**. It opens that log in [Log Files](/en-au/system/logs/) at the line where the entry was written. If the operation is still running, the log opens with **Live** on and keeps following it.

In the Activity Log, open an entry's **Details** to find the link. In Events it is on each row, and on a phone in the sheet a row opens.

An entry has the link only when ABM recorded which log it belongs to. If that log has since been deleted, Log Files says it no longer exists.
