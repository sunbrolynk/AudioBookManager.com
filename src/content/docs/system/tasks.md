---
title: Tasks
description: Background work, schedules and logs.
---

**System > Tasks** lists everything ABM does in the background: library scans, refreshes, imports, searches, downloads, syncs, backups. Each row shows its state (waiting, running, completed, failed, cancelled or stopped), progress and result. Click a finished task, or tap it on a phone, for its details and **View Related Logs**. Clicking a running task opens its live log, and on a phone its sheet has **View live log**. The link shows only for a task that wrote a log. A few quick housekeeping tasks write none, so they have no link. If the log file has since been deleted, opening it says the log no longer exists.

![System, Tasks: scheduled tasks with their interval and last run, and the task queue](../../../assets/docs/system-tasks.jpg)

- A task that completed with entries in its error list shows as **Completed with errors**. Expand it for each skipped item and the reason. A library scan skips a book whose folder is busy with a file transfer or another scan; those count toward books skipped. A library scan is **Failed** when any root folder you asked it to scan couldn't be scanned, or none is set up. A root folder a stop kept it from reaching doesn't count. Each such root is listed once with its reason, after the other roots have been scanned, and the scan sends its failure notification. It is also **Failed** when every book it scanned hit an error. When only some books hit errors, it shows as **Completed with errors** with the books listed.
- An Audible sync where an account fails names that account in its result. If every account fails, the sync is **Failed**.
- An import list sync where some book searches or adds fail shows as **Completed with errors**, with each one listed and counted separately. If every search in the run fails, or every add on one list fails, the sync is **Failed**. A list whose searches all failed is marked unhealthy and backed off, but that alone doesn't fail the sync. A list a stopped sync didn't finish counts as neither synced nor failed, and its health isn't judged. A title with no match, and a book that was added but had a later step fail, are listed as warnings and don't count as failures.
- A task that finished with something skipped lists its warnings under its issues, so you can see what was skipped and why.
- A queued task has **Cancel**, and a running task that can be stopped has **Stop**, on desktop and on a phone. Both ask first. A cancelled task is taken out of the queue and never runs, and its details say "Cancelled before it started." If the task moves on before you answer, such as a queued task starting or a running one ending, the question is withdrawn and nothing is sent. Cancel never stops a task: if a queued task starts running before the cancel reaches it, ABM says it started first, the task keeps running, and its row offers **Stop** instead. The result of a stop or a cancel is recorded in the [Notification Center](/system/notifications/#every-result-goes-here), like every other result.
- Tasks that can be stopped include Library Import scans and imports, library scans, manual imports, bulk edits, book, author and series deletes, recycle bin moves and deletes, backups and their exports, Audible library syncs and bulk adds, metadata refreshes, Discover refreshes, cover caching, organizing books, batch searches, grab retries, delay re-checks, completed download checks, RSS syncs and conversions.
- A stopped task finishes the item it is working on, then starts nothing new: no downloads, searches or grabs, no follow-up tasks, no notifications to your [Connect](/settings/connect/) services and no cleanup passes. What it already did stays done. Until it reaches that point its row reads **Stopping…**. It then says how far it got, such as "Stopped after 3 of 10", and its details list the items done and not done. A task that reached its end before the stop took effect says so. A stop you make records **Task stopped** in the Notification Center with how far the task got. A stop from shutting ABM down records no **Task stopped** entry.
- What that means for some tasks:
  - A stopped Audible bulk add queues no downloads, not even for the books it already added.
  - A stopped Manual Import that moves files leaves a part-imported book's extra files, such as its cover, in the source folder.
  - A stopped RSS sync leaves the indexer it was reading to be read again on the next sync.
  - A stopped author or series refresh adds none of the new books it found, not even for the author or series it was on.
  - A stopped book, author or series delete still removes the authors and series left empty by what it deleted, and touches nothing it never reached.
  - A stopped bulk edit still removes the empty folders left by the books it moved, and leaves the books it never reached alone.
  - A stopped backup keeps the backup it wrote and still removes the backups past their retention. Only the export to remote targets is skipped.
  - A failed download whose replacement search a stopped completed download check skipped is searched on the next check, unless the book has been unmonitored, downloaded or grabbed again since.
- A stopped library scan finishes the book it is on and skips the empty-folder and recycle bin cleanups. Its count is of books: each book is checked once, in one root folder's pass, and the total is the number of books in your library. With two root folders and 100 books, "Stopped after 50 of 100" means it checked half the library, whichever root folders those books are in. Folders Scanned includes the root folder it stopped in when it checked at least one book there.
- A library scan's Books Updated counts each book whose files were added, updated or removed, or whose status changed.
- A stopped Organize finishes the book it is on and leaves the books it had not reached as they were. Its result says "Stopped. Books not reached were left as they were." and counts what it moved and renamed.
- A conversion is stopped at once: stopping its task cancels the job without finishing the book it is converting.
- A running task that can't be stopped once it starts still shows Stop, unavailable, and runs to its end. Pointing at Stop, clicking it or tapping it says "This task can't be stopped partway." and sends nothing. Examples are a single Audible download, a single book search, adding an author or a series, and the short housekeeping tasks.
- The queue filter has **Stopped or cancelled** after **Failed**. It holds the tasks you stopped and the ones you cancelled before they ran. Failed holds only tasks that failed.
- If a stop can't be delivered, the Notification Center says so and the task keeps running. The same goes for a task that had nothing left to stop because it was already finishing on its own. Either way its row still has Stop, and you can stop it again.
- A stop asked for just before ABM restarts still holds: the task ends as stopped and does not run again. It records no **Task stopped** entry.
- Shutting ABM down asks every running task that can be stopped to stop at its next safe point, and waits up to 30 seconds in all. A task that is safe to run again goes back in the queue. Any other is marked failed with "Interrupted by an application restart", shows how far it got and records **Task failed** in the Notification Center.
- A task with a retry coming stays as waiting until retries run out. The attempt number is shown.
- The queue lists every task ABM still keeps, newest first, a page at a time.
- **Clear completed tasks older than 24 hours** tidies the list. Old tasks are also cleaned automatically (30 days by default).
- **Local Storage Backup** is the scheduled backup of [Local Storage](/settings/metadata/#storage-backups), with its log and a Run Now.
- **Audiobookshelf Reconcile** is the nightly [link check](/settings/audiobookshelf/#linking-books-to-audiobookshelf-items) between ABM's books and Audiobookshelf's items, with its log and a Run Now. A running one can be stopped, and the folders it didn't finish keep their links.
- **Audiobookshelf Sync** [tells Audiobookshelf about the files ABM changed](/settings/audiobookshelf/#telling-audiobookshelf-about-changed-files) in a paired root folder and checks that it picked each one up. It runs after ABM changes files, when ABM starts, every hour and when you save the Audiobookshelf settings, each time only while files are waiting. It has no Run Now. A running one can be stopped, and the files it didn't reach wait for the next run.
- Scheduled runs that did nothing appear here but not in the [Activity Log](/system/activity-log/).

## Gotchas

- Changing the recycle bin's folder can queue **Move Recycle Bin** or **Empty Old Recycle Bin**. Only one runs at a time, and a move that fails partway can be run again. See [Recycle Bin](/settings/media-management/#recycle-bin).
- Conversions are a separate queue. See [Conversions](/using/conversions/).
- The download sweeps (pending grab retry and completed download check) queue only while at least one download client is enabled, so the page does not fill with empty runs. With no client enabled, a grab still waiting after 24 hours is marked failed by the daily cleanup at 04:00. That cleanup also removes grabs that went through, failed or were cancelled once they are 7 days old.
- **Delay Re-evaluation** writes its own log only when it finds held releases whose delay has passed, and the log lists what it grabbed or cleared. A check that finds none writes no log, so it has no **View Related Logs**.
