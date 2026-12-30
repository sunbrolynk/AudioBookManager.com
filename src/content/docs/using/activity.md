---
title: Activity
description: The queue, history and blocklist.
---

## Queue

What your download clients are working on. Row actions include **Grab now**, **Import Now**, **Manual Import** and **Retry Now**, and **Configure remote path mapping** when a finished download sits in a path ABM cannot see. The row names the folder, also for a download ABM didn't send. Such a download also gets **Import Now** and **Manual Import**, to use once the path is fixed. **Configure remote path mapping** opens the remote path mappings in [Download Clients](/settings/download-clients/#remote-path-mappings). When no saved mapping covers the download's path and ABM can work one out, the mapping form opens filled in with it. When a saved mapping already covers the path, correct that one.

A download you added to the client yourself shows the book ABM would import it into, once ABM has read its files. Until then, or if ABM isn't sure, it shows the title and author from the release name. The Import column says why a download won't import by itself: the book isn't in your library, you already have it, several books fit, a book may fit but something speaks against it (hover over the label or open the download's details to see what), another download goes into the book first, there are no audio files, ABM can't reach the folder, the client doesn't say where the download is or reports a folder that other downloads share, the look-up failed (the log says why) or the download handling settings can't be read, automatic imports are off, the download isn't in the category set for its client, or ABM imported it before and the book has no files now. For the last three, **Import Now** still imports it. It also shows how often an import failed, why, and when ABM tries again. The Added column shows when the client got the download, or when ABM sent it if the client doesn't say.

**Import All** in the toolbar checks every completed download for something to import. With rows selected it is **Import Selected** and checks only those. The result says how many of the selected downloads were not ready, and why a download couldn't be imported, such as a folder ABM can't reach. It also counts the failed downloads ABM couldn't handle or remove. A row's **Import Now** imports just that row, into the book the row shows, or opens the list of books when ABM isn't sure of the book or you already have it. A finished download ABM didn't send, and that isn't in the category set for its client, stays in the Queue until you import it. **Import All** leaves it there, and **Import Selected** takes it. The same goes for a torrent ABM imported before, when you deleted the book or its files since. With a category set, the Queue doesn't list other apps' downloads outside it. See [Download Clients](/settings/download-clients/). With several rows selected, **Import Selected** imports the ones ABM is sure of and names the ones that need a book picked. **Grab Selected** sends every selected release that is delayed or waiting for a retry to the download client now. **Grab now** and **Retry Now** say in a pop-up message whether the release was sent. An import that can't start and a removal that fails show one too, with the server's reason. When several removals fail, the message gives the first and how many more, and the [Notification Center](/system/notifications/) lists each download with its reason. A failed grab names each download client it tried and why it failed. An import you start reports how it went in the [Notification Center](/system/notifications/) when it ends. All the import buttons stay busy until the import you started has finished. In the manual import window, a failed scan, stage or import shows as a pop-up message too. Selected downloads that aren't linked to a download client can't be removed, and when there are several, the Notification Center lists them.

The book on a row can be a guess, when ABM has only the release's name to go by or only part of its title matches. ABM then imports the download by itself only when it can read the length of every file, together they are about as long as a book without files, and either the ASIN is that book's or the title fits together with the author or the series position. Nothing in its names or tags may point to another book, and its tags may not name another narrator. Without the ASIN, it also waits when a name holds a word that doesn't belong to the book, when a name leaves out a number the book needs to be told from others in its series, or when two editions fit equally well. A box set is never imported as one of its books, and a book with no length in your library always waits for you. When two downloads fit the same book, one goes in and the other waits. The download also has to be in the category set for its client, or be one ABM sent. A torrent's id has to prove that, because its name says nothing about who sent it. When it only has a name like a release ABM sent, the row shows that release's book as one it might be for. For a Usenet download, it is enough that ABM grabbed a release with that name for that same book. Otherwise the download stays in the Queue until you pick its book with **Import Now** or **Manual Import**. A Blackhole download whose name is only part of the release's title works the same way.

When the download would replace any of the book's files, **Manual Import** asks whether to keep your copy or replace it, and lists the files that would be replaced. **Replace my copy** imports it even when the quality profile ranks it lower. **Keep my copy** leaves the download in the client and says why. A download that only adds parts the book is missing imports without asking. See [Media Management](/settings/media-management/#importing).

If a download's book isn't in your library, open **Manual Import** on its row and choose **Add this book**. Add New opens with the search filled in. Once you add the book, you return to the download with that book picked, ready to import. ABM doesn't search for a copy, because the download is already there. If ABM imports the download by itself in the meantime, **Manual Import** says so and imports nothing twice.

While a library scan is reading a book, or another task is writing its files, **Manual Import** to that book is refused with HTTP 409 and a message saying why. That includes a second import running at the same time into a book that shares an audio file with the first. Try again once the other work finishes. **Import All** and the automatic import leave that download for the next pass and don't count it as a failure.

Removing a row, from the row, a selection, a phone action sheet or the details view, always asks first. The confirmation can also remove the download from its client, and add the release to the blocklist (only when it is removed from the client). The release goes on the blocklist first, so it stays there even if the removal then fails, such as when the client can't be reached or its saved password can't be read. The error then says that the release is blocklisted. A manual Remove ignores seed goals, and also works on a torrent ABM didn't send. When the removal also deletes the files, you type `delete` to confirm. The default for **Remove from download client** follows **Queue Page Remove Action** in the download client's settings: dismiss from ABM only, remove from the client and keep files, or remove from the client and delete files. See [Download Clients](/settings/download-clients/).

If a book in your library uses the downloaded files right where they are, removing the download with its files asks what to do with them. **Keep the files** removes only the download. **Delete the files too** also deletes the book's audio, and the book becomes wanted again once its files are gone. If the download client takes a while to delete them, the book keeps its file list until the next library scan. A book that was copied or hardlinked into your library keeps its files either way. When you remove several downloads, your answer applies only to the ones a book uses. If ABM can't tell whether a book uses the files, it says so and asks too. That goes for any torrent it can't find on disk, except an unfinished one it sent itself. A finished or failed Usenet download counts as gone only when it is missing from a folder that ABM can read and that holds other things. SABnzbd and NZBGet never delete the files of a download that finished without errors, so ABM doesn't ask what to do with them and they stay on disk. While the saved media management or download handling settings can't be read, ABM deletes no files. If it can't check at all, it removes nothing and tells you.

### When no download client can be reached

When every enabled client for a release can't be connected to, answers with a server error or is paused after failing, the grab waits in the Queue for up to a day. ABM checks about every minute, but asks a client, and the indexer, only once a client's pause is over. These checks use up no attempts. **Retry Now** checks straight away, but doesn't end a pause. A Deluge whose daemon is down waits too.

If any client refuses a new grab, because of its login, its certificate or the release itself, the grab fails at once with the reason. It also fails at once when every client is paused and all of them are paused because of their login, certificate, address, category, saved password or Blackhole folder. If at least one is paused for another reason, the grab waits. A magnet link ABM can't send fails at once either way. Saving a corrected setting ends that client's pause, and so does a successful **Test**.

Before it sends a waiting grab it picked itself, ABM checks the book again. If the book needs no release any more, the grab is cancelled and the Activity Log says why. A release you picked is still sent, and so is any grab you send with **Retry Now**, unless its book was deleted.

When a waiting grab is refused, that uses up one of its 50 attempts. The [Activity Log](/system/activity-log/) reports it once for each reason, and again when ABM gives up.

**Grab now** on a held release works the same way. When no client can be reached, or the indexer can't, the release is no longer held and waits as a grab instead.

### When the indexer doesn't hand over a release

ABM fetches the release's file from the indexer before it asks a download client. When that fails, no client is asked, and the message names the indexer and what it said.

- **The indexer is away or busy.** It doesn't answer, has a server error, or says its request or download limit is reached. The grab waits in the Queue for up to a day and uses up no attempts. ABM also [pauses the indexer](/settings/indexers/#testing-an-indexer) for a while, for searches and RSS too, and tries the grab again after that. **Retry Now**, and **Grab now** on a held release, ask the indexer straight away.
- **There is no usable file.** The release is gone, or its file is [too large](/settings/download-clients/#fields) or can't be read. A new grab fails, and one that was already waiting ends at once.
- **Anything else,** such as a login page, a refused API key, a certificate problem or an indexer that is switched off or removed in Prowlarr. A new grab fails at once. One that was already waiting is tried again, up to 50 times.

When ABM picked the release itself and the grab doesn't wait, it goes on to another one. See [Fetching releases](/settings/indexers/#fetching-releases).

### When a grab is cut off

If ABM stops while it's sending a release to a download client, or before it has saved the grab, it asks that client about it before sending it again. It looks at everything the client holds, in every category, and asks even when the client is disabled. The same goes when the client's answer to a send is lost, because it answers too late, the connection drops, a reverse proxy gives up on it or ABM can't read it. ABM asks that client before it tries the next one, so the book isn't downloaded twice. If the client can't answer, the grab waits in the Queue, and when you started it there, a pop-up message says **Grab sent but not answered yet**. In Interactive Search, the release itself says so. ABM keeps asking for up to a day. The book counts as downloading in that time. A grab waiting for a retry uses up no attempts in that time, and grabbing the same release again is refused.

- **The client has it.** The grab is saved.
- **The client doesn't have it.** Right after a lost answer, ABM tries the next client. With none left, the grab waits [as above](#when-no-download-client-can-be-reached) if the answer was late or a reverse proxy gave up, and fails if the connection dropped, the answer couldn't be read or another client refused it. Later on, or after ABM stopped, a grab still waiting for a retry, or a held release, goes out by itself. Any other is listed in the [Activity Log](/system/activity-log/) as "Grab lost: ...", so grab it again if you still want it. One you cancelled, or one that expired, isn't listed, unless you then tried to grab that release again while the client still couldn't answer. If the client did take a grab you cancelled, ABM still saves it as grabbed.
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

![Activity, History: grabs and imports with the book, author, series and date](../../../assets/docs/activity-history.jpg)

## Blocklist

Releases ABM will not grab again, usually because they failed. **Remove from Blocklist** lets one back in. A download ABM sent that fails in the client is added here even when **Redownload Failed** is off. That setting only decides whether ABM searches for another release. See [Download Clients](/settings/download-clients/#completed-download-handling).

## Not the same as Events

These pages are about downloads and what happened to your books' files. The system-wide record of what happened in ABM is the [Activity Log](/system/activity-log/).
