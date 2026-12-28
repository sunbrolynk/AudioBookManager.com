---
title: Logs
description: Log files, levels, retention and rotation.
---

**System > Log Files** lists ABM's text logs. Open one to read it, download it, delete it, or clear them all. Logs appear as operations run.

![System, Logs: log files grouped by area](../../../../assets/docs/system-logs.jpg)

- Open a log and turn on **Live** to follow it: the view keeps scrolling to the newest line, and scrolling up pauses that and scrolling back to the bottom resumes it. The whole file is shown, or the last 50,000 lines of a longer one.
- Tasks and conversions write their own log. The Tasks page links each one.
- Notifications in the [Notification Center](/en-gb/system/notifications/) that came with a log have **View Related Logs** once you expand them. For a failed import, download, Audible download or conversion, the log opens here scrolled to the failing line and marked.
- [Activity Log and Events](/en-gb/system/activity-log/#view-related-logs) entries that came with a log have **View Related Logs**, which opens the log here at that entry's line.
- **Back** on a log opened from another page, such as through **View Related Logs**, returns to that page. On a log opened from a link in another log, it returns to that log. A log opened from this list, or from a pasted link, goes back to the list.
- An open log stays open, with **Live** still on if it was, when you refresh the page or return to it with your browser's Back button.
- The main log is `app.log`. It rolls at start-up, at least hourly and at 10 MiB. Old files are kept for **Log File Retention** (30 days by default). If ABM can't read your retention settings, the cleanup removes nothing and shows as failed. If the saved settings are damaged, **Settings > General > Logging** shows the defaults instead of your values. Set your own retention there and save, and the next cleanup goes by what you saved.
- A separate security log carries one line per sign-in attempt for fail2ban and similar tools.
- Levels are set under **Settings > General > Logging**.

## Reading a problem

Start from the failed task's **View Related Logs**. It shows the operation from its start line to its end block. Where it names a log it started, or the log that started it, select the path to open that log. The text is redacted of secrets, but check before pasting a log in public.

## Gotchas

- SQL Logging and Debug levels are verbose. Turn them off when done.
- Deleting a log, or clearing them all, asks you to type `delete` to confirm.
- If **Clear All** can't delete a file, it still clears the rest and shows a warning naming that file. When there are several, the [Notification Center](/en-gb/system/notifications/) lists them.
- Deleting a log keeps the **View Related Logs** link on the entries that point to it. Opening one says "This log no longer exists. It may have been deleted or cleaned up."
