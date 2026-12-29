---
title: Notifications
description: The Notification Center in the header and its panel.
---

The Notification Center, the bell in the header, is where ABM tells you what happened and what needs you. Click it to open the notification panel. On a phone it opens as a sheet.

## The bell

- A number on the bell is how many notifications are unread. It shows 99+ past 99. When any unread one is an error, the number turns red.
- A ring around the bell is work in progress. When ABM knows how far along it is, the ring fills to the average of the running items. When it does not, the ring just spins.
- A new notification gives the bell a brief flash in its level colour. With reduced motion turned on in your system, that flash is skipped.
- If the browser loses its live connection to ABM for more than 10 seconds, the bell turns into a crossed-out bell with a dashed ring. It goes back when the connection returns.

The bell's accessible name reads out the same things: the unread count, how many items are running and their percentage, and whether it is offline.

## The panel

Top to bottom:

- **Needs attention** appears only when something is open. These are things that stay until they are resolved, such as a book that failed to download or a new ABM version. Each has one button: **Search again** queues a search for that book, **What's new** opens the Updates page, and **Edit list** opens the edit form of an import list that needs a root folder. Others open the page they are about, or the task for one that can be resumed. Clicking the row itself expands it. The **x** on a row dismisses it.
- **Running** lists work in progress right now: tasks, downloads and conversions, with progress and time left where known. Click a row to go to it.
- **Recent** is the newest notifications first, with a count of how many are unread. Clicking one expands it and marks it read. A row also has buttons to mark it read or unread and to delete it. On a phone, swiping a row to the left deletes it too. Deleting a notification does not ask first.
- **Load older** shows more of the history. When there is nothing older, a note says how many days notifications are kept.

When all three are empty, the panel says you are all caught up.

The footer has **Mark all read** and a link to the [Activity Log](/en-au/system/activity-log/). **Clear all** is in the menu next to the panel title, or a button at the top of the phone sheet. It removes every notification straight away, except the ones that still need attention. Those stay until you resolve or dismiss them.

The Updates page says whether a new version is available or you have the latest one, and says neither when the two versions can't be compared. For what it shows when GitHub can't be reached, see [Updating](/en-au/installation/#updating).

## Notification details

Clicking a notification expands it in place, inside the panel on a desktop and inside the sheet on a phone. Only one is expanded at a time, and clicking it again folds it back. It shows the full title and message, whether it is a success, information, a warning or an error, and when it happened. When there is more behind the message, such as each file or each download client that failed, every line is listed below it. A long list is cut to 50 lines, the last one saying how many more there were.

Its buttons take you further:

- **Open**, or a more specific label, goes to what the notification is about. A task's notification opens that task on [Tasks](/en-au/system/tasks/), expanded and marked, even when it is on another page of the list. A failed import or download opens **Activity > History**, a failed conversion opens **Library > Conversions**, and a failed Audible download opens the [Activity Log](/en-au/system/activity-log/).
- **View Related Logs** opens the log behind the notification on [Log Files](/en-au/system/logs/), when there is one. Tasks and import list syncs have it, and so does a failed import, download, Audible download or conversion, where the log opens with the failing line marked. When removing a root folder left files behind, or a **Rescan** of an import folder left folders out, it opens the list of logs, and the log there names them.
- An item that needs attention also has its button here, such as **Search again**.

Following a link closes the Notification Center.

## Where results show

What you do and wait on answers with a short pop-up message on the page you are on. A test says whether it passed. Saving books, renaming files, making a backup, or adding, saving or deleting an indexer or a download client says what was done, such as "Saved 3 books". Anything refused or failed says so, with the server's reason. Some changes you can see on the page at once, such as saving a profile or removing a blocklist entry, show a message only when they fail. So does starting a search, a scan or an import, because the task reports in the Notification Center when it ends. The Delete Preview check behind a big delete is the exception to that: its dialog shows the result, so only a failed check is recorded. A mistake in a form stays at the field it is about. That covers a missing required field and a value the server refuses when you save a settings page or a first-run setup step. Saving a settings page shows no message when it works. The page's **Save** shows whether there are changes still to save, and reads **No Changes** once they are saved. A Network save that went through but couldn't update the tunnel or the route shows a warning. A failed save that isn't about a field shows as a pop-up message.

When an answer carries more than the message can hold, such as a link, a log file or a list of what failed, it is also recorded in the Notification Center, where you can expand it. When several things went wrong at once, most messages give only a count, or the first one and how many more, such as "(+3 more)", and the Notification Center lists them, one line each. A Test All with failures and a series add where some books failed are both recorded there as well.

The Notification Center is for work that runs in the background: the results of tasks such as searches, imports, conversions and backups, scans, automatic lookups, and notices that ABM lost its live connection or lost contact with a scan or an import. A background task you start reports how it went there when it ends.

A button that starts a background task stays busy until that task ends, not just until the server has accepted it. A bulk action stays busy until every task it started has ended. If ABM loses touch with the server while it waits and cannot check the task three times in a row, the button is freed and a single warning, "Lost track of background tasks", links to [Tasks](/en-au/system/tasks/) so you can see how they ended.

The sign-in and first-run setup pages have no Notification Center, so everything there shows as a pop-up message. And if ABM cannot record a notification at all, even after trying again, it shows the same pop-up message so the result is not lost.

A book, author or series that is saved but whose catalogue fill does not start shows the warning "Catalog fill not started". An add-all where some books fail shows "Some books were not added" and records each book's reason in the Notification Center.

If ABM cannot finish checking your sign-in, the page says why and offers **Retry**, and the login screen shows the same reason.

## Retention

Old notifications are removed by the daily log cleanup, after **30 days** by default. Set it with **Notifications Retention** on the [General settings](/en-au/settings/general/) page, or `inbox_retention_days` in the [API](/en-au/system/api/). 0 keeps them forever. Notifications that still need attention aren't removed until you resolve them. Cleanup runs once a day at the cleanup time (03:00 by default) and does nothing when **Automatic Cleanup** is off. The note at the end of the panel shows the current number of days and is hidden when retention is 0, when **Automatic Cleanup** is off, or while ABM can't read the saved **Automatic Cleanup** or **Notifications Retention** setting.

## How it differs from the Activity Log

Notifications are what you get told, and you can clear them. The [Activity Log](/en-au/system/activity-log/) is the record of what happened, kept for 90 days by default, and clearing the Notification Center does not touch it.
