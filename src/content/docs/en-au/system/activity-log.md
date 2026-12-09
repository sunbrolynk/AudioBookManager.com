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

Finished background tasks (one summary row each), manual changes to clients, indexers, profiles, tags, notifications, root folders and so on, grabs (who started them), conversions, Audible download failures, backups and a start-up step that failed.

Each entry has one category, and the Activity Log filters by them: Authors, Books, Conversions, Downloads, Files, Imports, Series and System.

## Privacy

Entries never contain URLs, hosts, usernames, passwords, keys, tokens or raw error text from a client or service. Objects are named by the name you gave them. Saves of ABM's own settings list which settings changed, not their values. The one exception is the [Audiobookshelf settings ABM keeps](/en-au/settings/audiobookshelf/#settings-abm-keeps-in-audiobookshelf): those entries show each setting's old and new value, which is on or off, or for the metadata order, what was wrong with it and that it went back to the default.

## Quiet by design

:::caution[Coming in a later release]
Entries for finished background tasks are not in a released version yet.
:::

A background task's entry gives its name, whether it finished, failed or was stopped, and what it reported. A run you start is always recorded, and so is any run you stop. A scheduled run is recorded only when:

- it failed, unless it failed the same way as the run before it;
- it finished after the run before it failed;
- it changed something, such as a sync or cleanup that added or removed something, a health check whose problems changed, a new ABM version, or a backup.

A scheduled run that did nothing writes nothing. Cover caching is never recorded, and [Tasks](/en-au/system/tasks/) lists those runs. Audible downloads and conversions write their own entries, so their task adds one only when it failed before it got that far.

## Retention

**Activity Log Retention** in General deletes entries after 90 days by default. 0 keeps them. Log files have their own retention (30 days).

## View Related Logs

:::caution[Coming in a later release]
View Related Logs on Activity Log and Events entries is not in a released version yet.
:::

An entry written by an operation that keeps its own log, such as a background task, has **View Related Logs**. It opens that log in [Log Files](/en-au/system/logs/) at the line where the entry was written. If the operation is still running, the log opens with **Live** on and keeps following it.

Entries from the automatic check of the [Audiobookshelf settings ABM keeps](/en-au/settings/audiobookshelf/#settings-abm-keeps-in-audiobookshelf) open the check's log. Entries from saving those settings or pressing **Enforce now** have no link.

The link is on the entry in the Activity Log, and on each row in Events. On a phone, Events shows it in the sheet a row opens.

An entry has the link only when ABM recorded which log it belongs to. If that log has since been deleted, Log Files says it no longer exists.
