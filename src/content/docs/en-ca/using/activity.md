---
title: Activity
description: The queue, history and blocklist.
---

## Queue

What your download clients are working on. Row actions include **Grab now**, **Import Now**, **Manual Import** and **Retry Now**, and **Configure remote path mapping** when a finished download sits in a path ABM cannot see. Such a download also gets **Import Now** and **Manual Import**, to use once the path is fixed. **Configure remote path mapping** opens the remote path mappings in [Download Clients](/en-ca/settings/download-clients/#remote-path-mappings). When no saved mapping covers the download's path and ABM can work one out, the mapping form opens filled in with it. When a saved mapping already covers the path, correct that one.

**Check for Imports** in the toolbar checks every completed download for something to import, or only the selected rows when some are selected. The result says how many of the selected downloads were not ready. A row's **Import Now** imports just that row. Import, retry, grab and remove results are recorded in the [Notification Center](/en-ca/system/notifications/), a failure with the server's reason. A failed grab lists each download client it tried and why it failed. All the import buttons stay busy until the import you started has finished. In the manual import window, a failed scan, stage or import is recorded there too.

If ABM stops while it's sending a release to a download client, or before it has saved the grab, it asks the client whether it has the release before sending it again. While the client can't be reached, ABM waits for up to 24 hours, and grabbing the same release again is refused in the meantime. If the client doesn't have it, a grab that was already waiting for a retry is sent. Any other grab is listed as cut off in the [Activity Log](/en-ca/system/activity-log/), so grab it again yourself. When nobody can say whether it arrived, the release is saved as grabbed, with a note to check the client. That's the case for Blackhole, for a client that hasn't answered in 24 hours or has been deleted, and for a torrent ABM can't identify in the client.

When the download would replace any of the book's files, **Manual Import** asks whether to keep your copy or replace it, and lists the files that would be replaced. **Replace my copy** imports it even when the quality profile ranks it lower. **Keep my copy** leaves the download in the client and says why. A download that only adds parts the book is missing imports without asking. See [Media Management](/en-ca/settings/media-management/#importing).

While a library scan is reading a book, or another task is writing its files, **Manual Import** to that book is refused with HTTP 409 and a message saying why. That includes a second import running at the same time into a book that shares an audio file with the first. Try again once the other work finishes. **Check for Imports** and the automatic import leave that download for the next pass and don't count it as a failure.

Removing a row, from the row, a selection, a phone action sheet or the details view, always asks first. The confirmation can also remove the download from its client, and add the release to the blocklist (only when it is removed from the client). The release goes on the blocklist first, so it stays there even if the client then can't be reached or refuses the removal. A manual Remove ignores seed goals. When the removal also deletes the files, you type `delete` to confirm. The default for **Remove from download client** follows **Queue Page Remove Action** in the download client's settings: dismiss from ABM only, remove from the client and keep files, or remove from the client and delete files. See [Download Clients](/en-ca/settings/download-clients/).

## History

Grabs, imports, failures, upgrades, deletes, renames and Organize moves. A failed grab says which clients were tried. A download that fails in the client gets its own row with the client's reason.

The filter has All, Grabbed, Imported, Failed, Deleted, Renamed, Organized and Ignored. Imported includes upgrades and files added to a book. Failed includes an import refused because the folder belongs to another book, and a step after adding or importing a book that failed, such as writing a sidecar.

![Activity, History: grabs and imports with the book, author, series and date](../../../../assets/docs/activity-history.jpg)

## Blocklist

Releases ABM will not grab again, usually because they failed. **Remove from Blocklist** lets one back in. **Redownload Failed** in download handling adds a failed release here and searches again.

## Not the same as Events

These pages are about downloads and what happened to your books' files. The system-wide record of what happened in ABM is the [Activity Log](/en-ca/system/activity-log/).
