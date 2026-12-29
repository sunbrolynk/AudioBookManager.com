---
title: Activity
description: The queue, history and blocklist.
---

## Queue

What your download clients are working on. Row actions include **Grab now**, **Import Now**, **Manual Import** and **Retry Now**, and **Configure remote path mapping** when a finished download sits in a path ABM cannot see. Such a download also gets **Import Now** and **Manual Import**, to use once the path is fixed. **Configure remote path mapping** opens the remote path mappings in [Download Clients](/en-au/settings/download-clients/#remote-path-mappings). When no saved mapping covers the download's path and ABM can work one out, the mapping form opens filled in with it. When a saved mapping already covers the path, correct that one.

**Check for Imports** in the toolbar checks every completed download for something to import, or only the selected rows when some are selected. The result says how many of the selected downloads were not ready. A row's **Import Now** imports just that row, into the book the row shows. **Grab now** and **Retry Now** say in a pop-up message whether the release was sent. An import that can't start and a removal that fails show one too, with the server's reason. When several removals fail, the message gives the first and how many more, and the [Notification Center](/en-au/system/notifications/) lists each download with its reason. A failed grab names each download client it tried and why it failed. An import you start reports how it went in the [Notification Center](/en-au/system/notifications/) when it ends. All the import buttons stay busy until the import you started has finished. In the manual import window, a failed scan, stage or import shows as a pop-up message too. Selected downloads that aren't linked to a download client can't be removed, and when there are several, the Notification Center lists them.

The book on a row can be a guess, when only part of the release's title matches. ABM then imports the download by itself only when its ASIN, or its title, author and length together, clearly match a book without files. Otherwise the download stays in the Queue until you import it. Check the book before you use **Import Now**, or pick the right one with **Manual Import**. A Blackhole download whose name is only part of the release's title works the same way.

When the download would replace any of the book's files, **Manual Import** asks whether to keep your copy or replace it, and lists the files that would be replaced. **Replace my copy** imports it even when the quality profile ranks it lower. **Keep my copy** leaves the download in the client and says why. A download that only adds parts the book is missing imports without asking. See [Media Management](/en-au/settings/media-management/#importing).

While a library scan is reading a book, or another task is writing its files, **Manual Import** to that book is refused with HTTP 409 and a message saying why. That includes a second import running at the same time into a book that shares an audio file with the first. Try again once the other work finishes. **Check for Imports** and the automatic import leave that download for the next pass and don't count it as a failure.

Removing a row, from the row, a selection, a phone action sheet or the details view, always asks first. The confirmation can also remove the download from its client, and add the release to the blocklist (only when it is removed from the client). The release goes on the blocklist first, so it stays there even if the removal then fails, such as when the client can't be reached or its saved password can't be read. The error then says that the release is blocklisted. A manual Remove ignores seed goals. When the removal also deletes the files, you type `delete` to confirm. The default for **Remove from download client** follows **Queue Page Remove Action** in the download client's settings: dismiss from ABM only, remove from the client and keep files, or remove from the client and delete files. See [Download Clients](/en-au/settings/download-clients/).

### When no download client can be reached

When every enabled client for a release can't be connected to, answers with a server error or is paused after failing, the grab waits in the Queue for up to a day. ABM checks about every minute, but asks a client, and the indexer, only once a client's pause is over. These checks use up no attempts. **Retry Now** checks straight away, but doesn't end a pause. A Deluge whose daemon is down waits too.

If any client refuses a new grab, because of its login, its certificate or the release itself, the grab fails at once with the reason. It also fails at once when every client is paused and all of them are paused because of their login, certificate, address, category, saved password or Blackhole folder. If at least one is paused for another reason, the grab waits. A magnet link ABM can't send fails at once either way. Saving a corrected setting ends that client's pause, and so does a successful **Test**.

Before it sends a waiting grab it picked itself, ABM checks the book again. If the book needs no release any more, the grab is cancelled and the Activity Log says why. A release you picked is still sent, and so is any grab you send with **Retry Now**, unless its book was deleted.

When a waiting grab is refused, that uses up one of its 50 attempts. The [Activity Log](/en-au/system/activity-log/) reports it once for each reason, and again when ABM gives up.

**Grab now** on a held release works the same way. When no client can be reached, or the indexer can't, the release is no longer held and waits as a grab instead.

### When the indexer doesn't hand over a release

ABM fetches the release's file from the indexer before it asks a download client. When that fails, no client is asked, and the message names the indexer and what it said.

- **The indexer is away or busy.** It doesn't answer, has a server error, or says its request or download limit is reached. The grab waits in the Queue for up to a day and uses up no attempts. ABM also [pauses the indexer](/en-au/settings/indexers/#testing-an-indexer) for a while, for searches and RSS too, and tries the grab again after that. **Retry Now**, and **Grab now** on a held release, ask the indexer straight away.
- **There is no usable file.** The release is gone, or its file is [too large](/en-au/settings/download-clients/#fields) or can't be read. A new grab fails, and one that was already waiting ends at once.
- **Anything else,** such as a login page, a refused API key, a certificate problem or an indexer that is switched off or removed in Prowlarr. A new grab fails at once. One that was already waiting is tried again, up to 50 times.

When ABM picked the release itself and the grab doesn't wait, it goes on to another one. See [Fetching releases](/en-au/settings/indexers/#fetching-releases).

### When a grab is cut off

If ABM stops while it's sending a release to a download client, or before it has saved the grab, it asks that client about it before sending it again. It looks at everything the client holds, in every category, and asks even when the client is disabled. The same goes when the client's answer to a send is lost, because it answers too late, the connection drops, a reverse proxy gives up on it or ABM can't read it. ABM asks that client before it tries the next one, so the book isn't downloaded twice. If the client can't answer, the grab waits in the Queue, and when you started it there, a pop-up message says **Grab sent but not answered yet**. ABM keeps asking for up to a day. The book counts as downloading in that time. A grab waiting for a retry uses up no attempts in that time, and grabbing the same release again is refused.

- **The client has it.** The grab is saved.
- **The client doesn't have it.** Right after a lost answer, ABM tries the next client. With none left, the grab waits [as above](#when-no-download-client-can-be-reached) if the answer was late or a reverse proxy gave up, and fails if the connection dropped, the answer couldn't be read or another client refused it. Later on, or after ABM stopped, a grab still waiting for a retry, or a held release, goes out by itself. Any other is listed in the [Activity Log](/en-au/system/activity-log/) as "Grab lost: ...", so grab it again if you still want it. One you cancelled, or one that expired, isn't listed, unless you then tried to grab that release again while the client still couldn't answer. If the client did take a grab you cancelled, ABM still saves it as grabbed.
- **ABM can't tell.** The release is saved as grabbed, and its Activity Log and History entries say to check the client. Interactive Search and the Queue say so too when you grab or retry it there. The book counts as downloading for a day after the release was sent, so automatic searches, RSS sync and delayed grabs leave it alone. After that it's searched again, but ABM doesn't pick that same release by itself; grab it yourself to send it again. If your own grab fails, ABM still doesn't pick that release by itself. Any other releases held for the book stay in the Queue for that day too. After it, ABM can grab one of them if you still want the book.

ABM can't tell when:

- the client is a Blackhole folder;
- the client has been deleted, renamed or moved to another address, or hasn't answered for a day;
- it's a torrent ABM sent without knowing its hash;
- SABnzbd or NZBGet may already have dropped it from its history;
- SABnzbd or NZBGet only has a download with a similar name, one that finished in the day before ABM sent the release, or one that could be from an earlier grab of it.

## History

Grabs, imports, failures, upgrades, deletes, renames and Organize moves. A failed grab says which clients were tried, or what the indexer said when it didn't hand over the release. A download ABM sent that fails in the client gets its own row with the client's reason.

The filter has All, Grabbed, Imported, Failed, Deleted, Renamed, Organized and Ignored. Imported includes upgrades and files added to a book. Failed includes an import refused because the folder belongs to another book, and a step after adding or importing a book that failed, such as writing a sidecar.

![Activity, History: grabs and imports with the book, author, series and date](../../../../assets/docs/activity-history.jpg)

## Blocklist

Releases ABM will not grab again, usually because they failed. **Remove from Blocklist** lets one back in. A download ABM sent that fails in the client is added here even when **Redownload Failed** is off. That setting only decides whether ABM searches for another release. See [Download Clients](/en-au/settings/download-clients/#completed-download-handling).

## Not the same as Events

These pages are about downloads and what happened to your books' files. The system-wide record of what happened in ABM is the [Activity Log](/en-au/system/activity-log/).
