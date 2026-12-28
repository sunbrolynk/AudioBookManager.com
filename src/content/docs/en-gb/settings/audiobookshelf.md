---
title: Audiobookshelf connection
description: Connect ABM to your Audiobookshelf server.
---

Audiobookshelf (ABS) is the server you listen from. Connect ABM to it under **Settings > Audiobookshelf**, on desktop and on the phone. You give it the server address and an API key made for one ABS user. The [setup wizard](/en-gb/getting-started/first-run-setup/) has an Audiobookshelf step that saves the same connection and can pair your first root folder.

## Connection

Until a connection is saved with **Enable** on, this section notes that saving resets each paired library's metadata order, so Audiobookshelf re-reads every book on its next scan.

- **Enable:** lets ABM use the server. When you save with this on, ABM checks the server first and refuses to save if an error-level check fails. Once the save goes through, ABM sets the [Audiobookshelf settings it relies on](#settings-abm-keeps-in-audiobookshelf). A connection saved with this off is not checked against the server, and its settings are left alone.
- **Server address:** where your ABS server answers, for example `http://192.168.1.20:13378`. When ABS runs on the same machine as ABM, use that machine's LAN address, or the container name or IP when both run in Docker.
- **API key:** an API key from an admin user in ABS.
- **Verify TLS certificate:** on by default. If your server uses a certificate from your own authority, give the path to its CA bundle in **CA bundle path** instead of turning verification off. Leave the path blank to use the system's certificates. While Verify TLS is on, **Save** and **Test** check the path first, even with **Enable** off: a path that isn't the absolute path of a PEM certificate file ABM can read is refused with "The CA bundle must be the absolute path of a PEM certificate file ABM can read."
- **Test:** runs the checks against what is on screen without saving anything. It changes nothing in Audiobookshelf. Its result shows as a pop-up message. When more than one check fails, it is also recorded in the [Notification Center](/en-gb/system/notifications/), with one line for each check that failed. An address or key the server refuses shows its reason beside **Test**.
- **Disconnect:** asks you to confirm, then removes the saved address, the key and every root folder pairing.

## Libraries

The Libraries section pairs each of ABM's root folders with the Audiobookshelf library folder that is the same folder on disk. It appears once a server address and API key are saved. There is one row per root folder, and each has a picker listing the folders of the server's audiobook libraries as library name and folder path, for example `Audiobooks: /audiobooks`. Podcast libraries aren't listed. The paths can differ between the two apps, for example when they run in separate containers, as long as both point at the same folder.

- **Not paired** leaves the root folder unpaired. A root folder doesn't have to be paired.
- A folder already picked for another root folder is listed with that root folder's name and can't be picked. One root folder pairs with one Audiobookshelf folder, and one Audiobookshelf folder with one root folder.
- A folder ABM can't pair, such as one whose path isn't a plain absolute path, is listed as one that can't be paired.
- A saved folder the server no longer lists stays selected and is marked as no longer listed.

Each row shows where its pairing stands:

- **Verified** with how long ago: the pairing was checked when it was saved.
- **Saved, not checked yet:** the root folder had no books to check when it was saved.
- **Checked when you save:** you picked a new folder and haven't saved yet.
- **Removed when you save:** you set the row to **Not paired** and haven't saved yet.

### What Save checks

When you save a new or changed pairing, ABM takes up to three of that root folder's books that have files in ABM, oldest first, and asks Audiobookshelf for each one, by its ASIN and then its title. Every one has to be in the chosen folder at the same path, or the pairing is refused and the reason shows under that root folder's row. This normally takes a second or two. If a book can't be found that way, ABM reads through the library's whole list of items instead. One save gets up to two minutes for its whole check, across every pairing it checks. If that runs out, the save is refused and tells you to save again when Audiobookshelf is not busy, or to pair fewer root folders in one save. If Audiobookshelf sends the same page of its list twice, the save is refused and says so. That usually means something between ABM and Audiobookshelf, such as a caching proxy, is ignoring the page number.

When a book isn't there, the reason names its path and says Audiobookshelf may not have scanned it yet. Scan the library in Audiobookshelf and save again. If it still isn't found, check that the two really are the same folder.

A root folder with no books that have files saves without being checked, and shows **Saved, not checked yet**. Pairings you didn't change aren't checked again, unless you also changed the server address, **Verify TLS certificate** or the CA bundle path. Then every saved pairing is checked again against the new server, whether or not you changed it.

A save is also refused when:

- you add or change a pairing while **Enable** is off. Removing one works either way.
- you change the server address, Verify TLS or the CA bundle while **Enable** is off and root folders are paired. The message tells you to turn Audiobookshelf on to change them, or to remove the pairings first.
- the [recycle bin](/en-gb/settings/media-management/#recycle-bin) is, contains or sits inside the root folder.
- the same root folder or the same Audiobookshelf folder appears in two pairings.
- the server no longer lists the chosen folder.
- the server address, Verify TLS, the CA bundle, the API key or the pairings changed while the save was checking, for example from another browser tab, a **Disconnect** or a root folder being deleted. Reload the page and save again.

A refused save changes nothing: the connection and the pairings stay as they were.

A refused save tells you why. A refusal about the connection is shown with the connection settings: a failed check, an unsafe address, a wrong or missing API key, a key that has to be entered again after the address changed, or a change made elsewhere while the save was checking. A refusal about a pairing is shown with that root folder, or with the Libraries section when it isn't about one root folder. Any other failure shows as a pop-up message.

To check a pairing, ABM sends each sampled book's ASIN and title to your Audiobookshelf server as a search. File paths are never sent. The pairing check changes nothing in Audiobookshelf.

### When there's nothing to pick

- **No root folders yet:** add one on [Media Management](/en-gb/settings/media-management/#root-folders) first.
- **Audiobookshelf turned off:** you can set a row to **Not paired** to remove its pairing. Adding or changing one needs **Enable** turned on.
- **No libraries yet:** add a library in Audiobookshelf, then press **Test**.
- **ABM could not list the libraries:** press **Test** to list them. Saved pairings are kept. This also happens after you change the address, Verify TLS or the CA bundle, and after you type a new API key, until you press **Test** with the new details.

## How ABM reaches ABS

ABM always connects to ABS directly. It never goes through the VPN or proxy you chose on [Network](/en-gb/settings/network/). The address is checked before it is saved, and an unsafe one is refused. So is a host with a character no host name can have, such as `;`, `,` or `=`, with "Hostname is not a valid domain name". Letters, digits, dots, dashes and underscores are fine, so a Docker container name works. An address that points back at the machine ABM runs on, a link-local address and a cloud metadata address are refused, and so is a name that resolves to one. Your own LAN addresses are fine, which is why a same-host ABS needs the host's LAN address or its container name or IP.

## The API key

The key is stored encrypted and is never shown again. Leave it blank when you save or test to keep the saved one. A saved key is only sent to the address it was saved for, so if you change the address, Verify TLS or the CA bundle, enter the key again. If ABM can no longer read the saved key (the encryption key was lost or changed), this page shows the same notice as the other settings pages and asks you to enter it again, even while the connection is turned off.

## What gets checked

**Version.** ABM works with ABS 2.26.0 or newer, the first version with API keys. An older server, back to 2.6.0, works with a legacy user token: it gets a warning, and you can still test and save it. Audiobookshelf 3.0 and newer refuse those tokens. If your saved key is one, **Test**, **Save** and [System > Status](/en-gb/system/status/) say so. Make an API key in Audiobookshelf under **Settings > API Keys**, for an admin user, and save it here. A server that doesn't report a version ABM understands fails with an error.

**The account.** The API key belongs to an ABS user, and ABM checks that user.

- **Error until fixed:** the user must be an admin or root user, and must have the Update permission, access to all libraries, access to all tags and access to explicit content.
- **Warning, still saved:** Upload is off (ABM cannot [own covers](#covers)), or Delete is off ("The Audiobookshelf user's Delete permission is off, so ABM can't remove books from Audiobookshelf until it is turned on."). While it is off, the delete dialog's [Remove from Audiobookshelf](#deleting-books) can't be turned on.

## Settings ABM keeps in Audiobookshelf

ABM writes your books' files, covers and metadata itself, so it needs Audiobookshelf to leave them alone and to notice when they change. When you save with **Enable** on, when you press [**Enforce now**](#enforce-now), every time the automatic health check runs, and at the start of each [link check](#linking-books-to-audiobookshelf-items) that a save didn't start, ABM reads Audiobookshelf's server settings and the settings of every library a root folder is paired with, and sets back any of these that differ:

| Where | Setting | ABM sets it to |
|---|---|---|
| Server | Store metadata with item (`storeMetadataWithItem`) | Off |
| Server | Store covers with item (`storeCoverWithItem`) | Off |
| Server | Find covers when scanning (`scannerFindCovers`) | Off |
| Server | Prefer matched metadata (`scannerPreferMatchedMetadata`) | Off |
| Server | Parse subtitles (`scannerParseSubtitle`) | Off |
| Server | Disable the file watcher (`scannerDisableWatcher`) | Off, so the watcher runs |
| Each paired library | Disable the folder watcher (`disableWatcher`) | Off, so the watcher runs |
| Each paired library | Metadata order (`metadataPrecedence`) | Audiobookshelf's default order |

Settings that already match are left as they are, and so is everything else in Audiobookshelf. This only happens when no check fails with an error. If one does, ABM doesn't touch the settings. An older server that only gets the version warning has its settings held like any other.

Audiobookshelf can accept a change without applying it, so ABM reads every setting back after changing it. A setting that still isn't what ABM set shows as a warning that names it. If Audiobookshelf answers with an error for one library, ABM leaves that library, carries on with the others, and the check names each one that failed. If Audiobookshelf can't be reached, refuses the API key, gives an error for its server settings or stops answering partway through, the run ends there. The check then shows an error, along with any warnings for what ABM had already changed. The next check tries a library it failed on after the others. Each run, whether from a save, **Enforce now** or the automatic check, gets 60 seconds. Once that has passed, ABM stops before the server settings or the next paired library, or partway through one while an answer from Audiobookshelf is still arriving. A request that is still connecting or waiting for its first reply ends on its own timeout instead. What ABM already changed and confirmed is kept and reported, settings it sent but couldn't read back show the **Settings not confirmed** warning, and the check ends with the error "The server did not answer in time". If ABM sent a change but couldn't confirm it, because Audiobookshelf didn't answer the change or the read-back, a warning lists the settings ABM sent, with their old and new values, and the Activity Log gets a warning entry for them, so check those settings in Audiobookshelf.

Every change goes to the [Activity Log](/en-gb/system/activity-log/) with its old and new value. Changes made when you save are logged as information. A change that **Enforce now** or the automatic check has to make means a setting was changed in Audiobookshelf after ABM set it, so it is logged as a warning and also shows as a warning on [System > Status](/en-gb/system/status/), listing what ABM set back. That warning goes away at the next check that finds nothing to change.

**The metadata order.** When ABM puts a library's metadata order back to the default, Audiobookshelf re-reads every book in that library on its next scan. That can take a while on a large library. When the automatic check does it, the warning names the library.

**The file watcher.** If Audiobookshelf's server file watcher was turned off, ABM turns it back on, but Audiobookshelf only picks that up when it restarts. Until then a warning says so and ends with "Restart Audiobookshelf, then press Enforce now." The warning shows even when ABM couldn't confirm the change, since it may have landed. Audiobookshelf gives no sign that it has restarted, so the automatic check keeps showing the warning. Once you restart Audiobookshelf and press [**Enforce now**](#enforce-now), or save this page, the warning clears.

## Linking books to Audiobookshelf items

ABM keeps track of which Audiobookshelf item holds each of its books. The link check reads every item in the paired libraries and links each one to the book in the same folder:

1. An item already linked stays with its book, unless Audiobookshelf marks it missing and another item now sits in that book's folder.
2. Otherwise it links to the book whose folder has the same path inside the paired root folder.
3. An item that replaced one Audiobookshelf no longer lists, in the same folder on disk, links to the book the old item had.

When both the book and the item have an ASIN and they differ, ABM doesn't link them. An ASIN never links anything on its own. After [Take over](#take-over), an item ABM has already sent its details to stays linked when its ASIN is changed in Audiobookshelf, as long as it is still the same folder at the book's path. ABM's ASIN then goes back like the other details.

The link check runs:

- after you save this page, when **Enable** is on and at least one root folder is paired;
- every night at 02:45, in ABM's timezone;
- when ABM starts;
- when an [Audiobookshelf Sync](#telling-audiobookshelf-about-changed-files) gets a new file picked up into an item no book is linked to;
- when you press Run Now on **Audiobookshelf Reconcile** under [System > Tasks](/en-gb/system/tasks/).

It only runs while **Enable** is on and at least one root folder is paired, and only one runs at a time. Pressing Run Now or saving again while one is already waiting doesn't queue a second. A run that a save didn't start first checks the server the way the [health check](#settings-abm-keeps-in-audiobookshelf) does, and stops there if Audiobookshelf doesn't report a version ABM understands or its answers can't be read. An older server that only gets the version warning is still read. Apart from that check, and the [removals still waiting](#deleting-books), which it tries first, the link check only reads from Audiobookshelf. The nightly check and Run Now then also look for [moved books](#moved-books) and, after [Take over](#take-over), [put `metadata.json` files back](#putting-metadatajson-back). Any other check does neither.

After [Take over](#take-over), it also reads the [covers](#covers) of linked items that have changed since it last looked, to check that Audiobookshelf still shows ABM's. It also compares the details Audiobookshelf lists for each linked book with ABM's. When they were changed in Audiobookshelf, or changed in ABM without reaching it, the link check queues an [Audiobookshelf Sync](#telling-audiobookshelf-about-changed-files) that sends ABM's again. Tags, translators and the published date stay as they are in Audiobookshelf, and so do capitals in the names of authors and series.

When a run reads a paired folder to the end, it forgets the items Audiobookshelf no longer lists in that folder. A folder it didn't read in full keeps its links as they were. Unpairing a root folder drops the links for its folder.

One run gets 10 minutes for everything it does: reading every paired library, then the covers, the moved books and the `metadata.json` files. A run can end early, and then **Stopped early** in the Status section says why:

- it ran out of time before it read every paired library;
- Audiobookshelf couldn't be reached, or a library couldn't be read, during the check;
- a library listed entries ABM couldn't use, such as items without an id, folder or path;
- Audiobookshelf didn't report a version ABM understands, or its answers couldn't be read, so the check didn't read it at all;
- the stored API key can't be read, for example after the encryption key changed. Enter the key again and save;
- Audiobookshelf returned the same page of a library twice, which usually means something between ABM and Audiobookshelf, such as a caching proxy, ignores the page number;
- it was stopped from [System > Tasks](/en-gb/system/tasks/) before it had read every paired library. A check stopped later than that shows as stopped there, but its links are complete, so nothing shows here;
- it hit an error in ABM. The task's log has the details.

### Moved books

When a book moved to another folder inside the same root folder and Audiobookshelf still lists it at the old one, for example because Audiobookshelf was off, the nightly check and Run Now queue one of its audio files from the new folder. The next [Audiobookshelf Sync](#telling-audiobookshelf-about-changed-files) sends it. For a folder that was renamed or moved, this keeps the book's progress in Audiobookshelf. It works before [Take over](#take-over) too.

Nothing is queued when the new folder is inside one Audiobookshelf already lists, or while another file of the book is still waiting for Audiobookshelf. Moving the files up out of their folder can still cost the progress. Each move is queued once, and again only if Audiobookshelf then lists the book at another path or changes whether it is missing. The queued file is sent and retried like any other.

### Putting metadata.json back

After [Take over](#take-over), the nightly check and Run Now also look at the `metadata.json` of each linked book that Audiobookshelf lists at its current folder. When it is missing, damaged or different from ABM's details, ABM writes it again and tells Audiobookshelf.

ABM leaves the file alone:

- when it is a link or can't be read;
- when none of the book's audio files are in the folder;
- when the root folder can't be used;
- while the book's files are being put in place or scanned;
- while another file in the folder is still waiting for Audiobookshelf;
- when the check didn't read the paired folder in full, or Audiobookshelf marks the book as missing.

No `metadata.json` is checked unless Store metadata with item is confirmed off, or while the connection's last check shows [**Settings not applied** or **Settings set back**](#enforce-now).

A missing `metadata.json` also waits while Audiobookshelf [still uses an old name](#renamed-authors-and-series) of the book's author or series, or when ABM can't read those names, because Audiobookshelf reads a book again by itself when it gets its first one. A file that is there but damaged or different is still written. If Audiobookshelf answers the names check with something ABM can't use, missing files are written without it.

If Audiobookshelf still lists a book at another folder, ABM leaves its `metadata.json` alone until Audiobookshelf lists the book where it is now. If the book moved into a folder inside its old one, that takes a library scan in Audiobookshelf. When books share a folder, the `metadata.json` there belongs to the one Audiobookshelf lists.

After 10 failed writes in one root folder, the rest of it waits for a later check. A folder ABM can see it can't write to doesn't count toward the 10. After 10 failed reads of author and series names in one check, the missing files not asked about yet wait too, and a second failure in a row ends the check. Files that are only damaged or different are still written among the books it was looking at, and the next check starts after those books. If time runs out, the next check carries on from there, so a big library can take several nights.

The task's log says how many files were put back. The task's result says how many could not be written, and how many were left for later, with a number for each reason:

- the run was stopped or ran out of time;
- Store metadata with item is on or could not be confirmed off;
- the connection changed, or Audiobookshelf stopped answering;
- Audiobookshelf still uses an old author or series name, or those names could not be read;
- the root folder can't be used, or too many others in it could not be written;
- Audiobookshelf's list of the folder was not read in full.

Files ABM leaves alone for any other reason are not in that number.

Files that could not be written, and a check held back because Store metadata with item isn't confirmed off, also show in the [Activity Log](/en-gb/system/activity-log/). A nightly check that only repeats the same problem as the check before it, and changed nothing, adds no new entry.

## Telling Audiobookshelf about changed files

Audiobookshelf's file watcher can miss a file ABM rewrites in place. So when ABM adds, changes or removes a file inside a paired root folder, it tells Audiobookshelf about that file, then reads the book's item back to check that Audiobookshelf picked the change up. A file still not picked up after two checks gets a scan of its library, at most one every 15 minutes per library, and a last check. A `cover.jpg` is sent but not checked, because Audiobookshelf keeps its own copy of the cover. After [Take over](#take-over), ABM [uploads the new cover](#covers) as well.

This runs as **Audiobookshelf Sync** on [System > Tasks](/en-gb/system/tasks/). A run is queued:

- after ABM changes files in a paired root folder;
- when ABM starts;
- every hour, while **Enable** is on and at least one root folder is paired;
- when a file ABM sent is due its next quick send;
- when you save this page;
- when the nightly link check or Run Now finds a [moved book](#moved-books);
- after [Take over](#take-over), and, once you have taken over, after a link check links an item to a different book, or finds details or a [cover](#covers) that are no longer ABM's.

Each of these queues a run only while **Enable** is on and a file is waiting, a book is due its [details](#take-over) or its [cover](#covers), or a library is still owed a scan, and only one runs at a time. There is no Run Now. When ABM changes more than 50,000 files at once, it also asks for a scan of every paired library. While Audiobookshelf refuses one or ABM is [holding it](#renamed-authors-and-series), ABM asks again every hour, only for the libraries that haven't had their scan. Restarting ABM drops a scan that is still waiting.

Every run sets up the next quick send for the soonest file due one, so a file doesn't wait for the hourly run between its first six sends. That send is never sooner than a minute after the run ends. A file on its once-a-day send waits for the hourly run. If Audiobookshelf can't be reached, or the connection is turned off or its API key can't be read, the quick send is dropped and the hourly run picks the files up once Audiobookshelf is back.

A file Audiobookshelf refuses or doesn't pick up is sent again by a later run, once a wait that starts at two minutes and doubles after each send has passed. After six sends it is sent once a day, until Audiobookshelf picks it up. If ABM changes the file again, its count starts over. A file in a root folder that is no longer paired is dropped. A library scan Audiobookshelf refuses doesn't end the run: that library's files wait for the next run. The same goes for a scan that fails with a server error or takes too long, as long as Audiobookshelf still answers another call. If it doesn't, the run ends there. A run in which Audiobookshelf refused a file, a library scan, a book's details or its cover, or a cover couldn't be read, shows as **Failed** on [System > Tasks](/en-gb/system/tasks/), with each refusal listed.

Each file Audiobookshelf hasn't picked up gets a reason in the Audiobookshelf Sync task's log, such as no item for its folder, no entry for the file, an entry whose inode, modified time or size doesn't match the file on disk, an item that isn't the one ABM expected, a file list ABM couldn't read, or Audiobookshelf refusing the send, the library scan or the read-back, with the status or error it answered. Up to the fifth send the reason is logged as info. From the sixth send on, it is a warning, once a day. When a run checked more than one file in a library, Audiobookshelf picked up none of them, and they all failed for the same reason, a further warning says so, with the Audiobookshelf version. That usually means the problem is in Audiobookshelf or in how ABM reaches it, not in the files. See [Logs](/en-gb/system/logs/).

One run gets 10 minutes and sends up to 500 files. Whatever it doesn't reach waits for the next run. When more than 500 files wait, that run starts straight away if Audiobookshelf picked up a file or took a `cover.jpg` in this one. [Held](#renamed-authors-and-series) files don't start one. A run also ends early, leaving the rest waiting, when Audiobookshelf can't be reached, when the connection is changed while it runs, or when you stop it from [System > Tasks](/en-gb/system/tasks/).

One file Audiobookshelf keeps failing on doesn't hold up the others. Of the files that aren't [held](#renamed-authors-and-series), each run sends the ones it has never sent first, then the ones it sent longest ago, so a file that just failed goes last. When Audiobookshelf answers a file with a server error, says it is getting too many requests or takes too long, ABM stops sending, still checks the files Audiobookshelf already took, and leaves the rest for a later run. If Audiobookshelf hadn't taken any file yet, the run ends there. When the [names check](#renamed-authors-and-series) fails that way for some files, only those files are held until the next run and the rest go out. After 10 failed checks in one run, the files not checked yet wait too. When it fails before a library scan, that library's scan waits for the next run and the other libraries' scans still go out. A second failure in a row ends the run. When checking a file fails that way, the other files are still checked, and two failures in a row end the run. Files Audiobookshelf had already picked up stay confirmed, and the next run checks the ones that failed after the others. When there was nothing else to check, ABM asks Audiobookshelf something else, and the run ends there only if that fails too. An item or library the Audiobookshelf user isn't allowed to see keeps only its own files waiting.

While the connection is on, [System > Status](/en-gb/system/status/) shows a warning such as "Audiobookshelf has not picked up 3 files ABM changed. See the Audiobookshelf Sync log for why." It counts every file Audiobookshelf refused or didn't pick up, including one now sent once a day. A file stays counted while ABM sends it again, until Audiobookshelf picks it up or ABM changes that file again. It also counts files held because the [names check](#renamed-authors-and-series) failed, and files waiting for a library scan held for that reason. A file waiting for a scan held because of an old name isn't counted, and neither is one in the warning for files held over a day.

A run started by saving this page always leaves an entry in the [Activity Log](/en-gb/system/activity-log/). Any other run leaves one only when it sent a file for the first time, Audiobookshelf picked a file up, it pushed a book's details, it uploaded a cover, the run failed or you stopped it. A failure that repeats the one before leaves none. The entry counts the files sent, picked up, not picked up and held, and after Take over the books pushed, the books still waiting on a file, the books Audiobookshelf refused, the covers uploaded and the covers that failed. A run that only sends again files Audiobookshelf still hasn't picked up leaves no entry, and the System Status warning covers those files. A run that only holds files or scans leaves none either.

### Renamed authors and series

After you rename an author or series in Audiobookshelf, it can go on using the old name for about half an hour. If it reads one of those books again in that time, version 2.37 and older can stop, and newer versions can leave the book without that author or series.

So ABM checks the names first. While Audiobookshelf still uses an old name, ABM holds the changed files of those books, `cover.jpg` included, and its own scan of that library. Other books' files and other libraries' scans still go out, and so does a [cover upload](#covers) that is already due. ABM checks again every hour and sends what it held once Audiobookshelf uses the new name. There is no time limit.

Holding files or scans doesn't fail a run. Its result says how many, such as "2 files and 1 library scan held until Audiobookshelf reloads its names", and so does the task's log. When the names check failed for them, it says "1 file held because author and series names could not be read". A file already sent that is waiting for a held library scan counts as held too. Files held before they are sent don't count toward the 500 a run can send.

Once a held file has waited over a day since ABM first changed it, or a library scan has been held that long, [System > Status](/en-gb/system/status/) shows a warning such as "Waiting for over a day: 2 files and 1 library scan. Audiobookshelf still uses an old author or series name; restart Audiobookshelf to clear it."

ABM can only hold what it sends itself. The same thing can still happen when a book's folder is renamed, when a book gets its first `cover.jpg` or `metadata.json`, when a new book brings the new name of a renamed series, or when a scan is started or scheduled in Audiobookshelf. If Audiobookshelf answers the names check with something ABM can't use, files and scans go out without the check, and the task's log says so. A book's files also go out without it while ABM hasn't found the book's item in Audiobookshelf yet.

## Take over

Until you take over, ABM tells Audiobookshelf about its files and links books to items, but never sends an item its details or its cover. Take over is the one-time switch that makes ABM's details and covers win.

**Take over** is in the Status section while the connection is on and you haven't taken over yet. It shows how many linked books will take ABM's details and how many covers will be replaced, for example "12 books will take ABM's details, 3 covers will be replaced". A cover counts when Audiobookshelf shows one from outside the book's folder, such as a cover uploaded or matched in Audiobookshelf, or art it pulled from the audio, and ABM has a cover for the book to send in its place. To count them, ABM reads every paired library and compares each linked book with what Audiobookshelf lists for it. Names or genres in a different order don't count as a difference, and neither do capitals in the names of authors and series. If a library can't be read in full, neither the count nor the button is shown. Instead the section says the count could not be loaded because "Audiobookshelf could not be read in full, so the count is not known", with a Retry. The count refreshes when a link check finishes.

Press **Take over** and confirm. ABM's details and covers then replace the ones in Audiobookshelf for every linked book, and from then on ABM's details and covers always win. The row goes away once it is done, a pop-up message gives the result, and the [Activity Log](/en-gb/system/activity-log/) gets an entry saying ABM took over Audiobookshelf. There is no undo.

Take over queues an [Audiobookshelf Sync](#telling-audiobookshelf-about-changed-files) that pushes ABM's details and cover to every linked book, not only the ones counted. These are the details ABM sends:

- title and subtitle;
- authors and narrators;
- series, with each book's number;
- genres;
- published year, publisher and description;
- language and ASIN;
- explicit and abridged, when ABM knows them. When it doesn't, Audiobookshelf keeps its own value.

A detail ABM has no value for is sent empty, so it clears what Audiobookshelf held. Tags, translators and the published date are never sent, so tags you set in Audiobookshelf stay.

After Take over, a book's details are pushed again when Audiobookshelf picks up a new `metadata.json` for it whose details differ from the last push, when a link check links an item to a different book, and when a link check finds that the details in Audiobookshelf are no longer ABM's. A book is skipped while a file in its folder is still waiting for Audiobookshelf to pick it up, and pushed once it has been. Each run pushes up to 500 books. When books are left over, because of that limit or because the run ran out of time, another run is queued straight away if this one pushed a book, uploaded a cover, found a book with no cover or sent a file. Otherwise the hourly run picks them up. A run you stop never queues another. A book Audiobookshelf refuses is logged as a warning in the Audiobookshelf Sync task's log, fails the run, and is pushed again by a later run, after every other book due. No book's details are pushed while Audiobookshelf stores metadata in book folders, because it would overwrite ABM's `metadata.json`. Before pushing, each run reads Audiobookshelf's server settings, and if Store metadata with item isn't confirmed off, or the connection's last check shows [**Settings not applied** or **Settings set back**](#enforce-now), the run pushes nothing, fails with that reason, and the books stay due for a later run.

### Covers

After Take over, ABM uploads each linked book's cover to its Audiobookshelf item: the cover [you chose for it](/en-gb/metadata/cover-lock/), else the image in the book's folder, else the automatic one. An image in the folder that is a symlink is never used. A book with no cover is skipped, and isn't looked at again until ABM writes a `cover.jpg` for it.

A cover is uploaded again:

- when ABM writes a new `cover.jpg` into the book's folder and it differs from the one last uploaded. A cover that hasn't changed isn't sent again, unless the run that would compare them is stopped or runs out of time, when it is uploaded anyway;
- when a [link check](#linking-books-to-audiobookshelf-items) finds that Audiobookshelf shows any other cover, or none, for example after a Match, after you upload one there, after art Audiobookshelf pulled from the audio, or when it picks a cover file from the item's folder. The link check then queues an [Audiobookshelf Sync](#telling-audiobookshelf-about-changed-files) that puts ABM's cover back;
- when a link check links an item to a different book.

To spot another cover, the link check looks at which file Audiobookshelf shows for the item. If the item has changed since its cover last matched, the link check also reads the cover back and compares it with the one ABM uploaded, so an upload under the same file name is noticed too. It does that after linking the books, in what is left of its 10 minutes, and a cover it doesn't reach is read by the next link check. When it can't read one, it shows as **Completed with errors** on [System > Tasks](/en-gb/system/tasks/), and the next link check reads that cover after the others. When Audiobookshelf hands its files to a proxy (`USE_X_ACCEL`) that ABM doesn't go through, covers can't be read back, so one you upload in Audiobookshelf from a `.jpeg` file isn't noticed.

A change to a book's cover that doesn't write a `cover.jpg`, such as a folder that already has its own `cover.*` file, doesn't reach Audiobookshelf. No cover is uploaded while Audiobookshelf stores covers in book folders, because with Store covers with item on, an upload is written into the book's folder and deletes the other `cover.*` files there. That is why ABM [keeps it off](#settings-abm-keeps-in-audiobookshelf). When covers are due, each run reads Audiobookshelf's server settings, and if Store covers with item isn't confirmed off, or the connection's last check shows [**Settings not applied** or **Settings set back**](#enforce-now), the run uploads no cover, fails with that reason, and the books stay due for a later run.

Covers are uploaded in the same run as the details, up to 500 per run. A cover Audiobookshelf refuses, or one ABM can't read, is logged as a warning in the Audiobookshelf Sync task's log and fails the run. Either is tried again by a later run, after every other cover due. If the image in the book's folder can't be read or isn't a usable image, or the folder itself can't be read, ABM doesn't send another cover in its place: the book waits until its cover can be read. When Audiobookshelf answers with a server error or takes too long over a book's details or its cover, the run ends there, and the next one tries that book after the others. Details go before covers, unless the last failure was over a book's details. Then covers go first, so one book that keeps failing holds up neither.

Uploading a cover needs the Audiobookshelf user's Upload permission. While the [account check](#what-gets-checked) shows Upload as off, no cover is uploaded, and the books wait for theirs. If Audiobookshelf refuses an upload because the permission is off, ABM stops uploading covers for that run, fails it, and shows Upload as off, while files and details are still sent. A refusal over the Update permission or access to the book's library stops that run's covers too. Once you turn Upload on in Audiobookshelf, save this page or press [**Enforce now**](#enforce-now), or wait for the health check, and the next run uploads the covers that waited.

## Status

The Status section shows the state of the last check (Not connected, OK, Warning or Error), the server version, the user the key belongs to, when ABM last checked, and the checks themselves. A failed check shows its reason, and the passed ones are counted.

While the connection is turned on, the Status section also shows what the last [link check](#linking-books-to-audiobookshelf-items) found. It refreshes when a link check finishes, including the one a save starts.

- **Last matched:** when the link check last ran.
- **Stopped early:** why the last link check didn't finish. It only shows when it stopped early.
- **Linked books:** how many books are linked to an Audiobookshelf item.
- **To review:** what the last link check left unlinked, or "Nothing to review". Each kind opens into a list of up to 200 entries, with a count of any more that aren't shown.
  - **Books not linked to Audiobookshelf**, each linking to the book, with one of these reasons:
    - "Audiobookshelf has no item in this folder": the last check read the book's folder in full and found no item there.
    - "The Audiobookshelf item in this folder has a different ASIN".
    - "This book's folder path can't be matched in Audiobookshelf (it sits at the root folder itself or has an unusual name)".
    - "Not read by a completed check": no check has read the book's folder in full yet. That happens before the first check, when the last check stopped early, or when the book arrived after it.
  - **Audiobookshelf items ABM does not manage:** items in a paired library with no ABM book in their folder.
  - **Audiobookshelf items inside or above a book's folder:** an item whose folder holds a book's folder or sits inside one, with how many books it overlaps.
  - **Items Audiobookshelf marks as missing**, with their book when they are linked to one, or "Not linked to a book".
  - **Items waiting to be removed from Audiobookshelf:** items of books you deleted with **Remove from Audiobookshelf** on that ABM hasn't removed yet.

[System > Status](/en-gb/system/status/) also has an Audiobookshelf row when a connection is turned on. It is refreshed when you save, when you press **Enforce now**, and by the periodic health check, which runs every 6 hours and also sets back any [settings ABM keeps](#settings-abm-keeps-in-audiobookshelf), so it is not a live probe each time you open the page. A connection that is turned off stays quiet there, even if its saved key cannot be read. With the connection turned on, a saved key that ABM can no longer read shows as an error until you enter it again, and a connection that has not been checked yet shows as a warning.

Once the connection is on and you haven't taken over yet, the Status section also has [**Take over**](#take-over).

### Enforce now

**Enforce now** is in the Status section once a connection is saved with **Enable** on. It checks the server and sets the [settings ABM keeps](#settings-abm-keeps-in-audiobookshelf) back right away, instead of waiting for the automatic check. While it runs, the button reads **Enforcing...**, and **Save** and the page's fields can't be used. When it finishes, the Status section shows the new checks and a pop-up message gives the result. When a check failed, the result is also recorded in the [Notification Center](/en-gb/system/notifications/), with one line for each check that failed. The settings checks are named:

- **Restart needed:** ABM turned the file watcher back on, and Audiobookshelf has to restart. See [the file watcher](#settings-abm-keeps-in-audiobookshelf).
- **Settings not applied:** Audiobookshelf took a change but didn't apply it.
- **Settings set back:** a setting had been changed in Audiobookshelf, and ABM set it back.
- **Settings not confirmed:** ABM sent a change but couldn't read the settings back to confirm it.

## Deleting books

ABM never deletes files through Audiobookshelf. When you [delete a book](/en-gb/using/library/#selection), **Remove from Audiobookshelf** in the delete dialog decides whether its entry there goes too. It starts the same as **Delete Book Folder** and follows it until you change it yourself.

- **Remove from Audiobookshelf on:** once the delete is done, ABM removes the book's item from Audiobookshelf. Every listener's progress and bookmarks for that book are lost. The files stay wherever the delete left them, including the [recycle bin](/en-gb/settings/media-management/#recycle-bin).
- **Off, with Delete Book Folder on:** the files go to the recycle bin, or are deleted for good when recycling is off. ABM [tells Audiobookshelf](#telling-audiobookshelf-about-changed-files) the files are gone, and once the book's folder is gone, Audiobookshelf marks the book missing. It stays in Audiobookshelf, missing, with every listener's progress, until you remove it there.
- **Both off:** ABM forgets the book and leaves its files alone. The book and its listening progress stay in Audiobookshelf as they were.

Whenever a book is removed from Audiobookshelf, by ABM or by you, on its own or with the library's items with issues, Audiobookshelf deletes every listener's progress for it. That happens even when ABM put the files in its recycle bin, so restoring them from the bin doesn't bring the progress back.

A book that isn't linked to an Audiobookshelf item has nothing to remove, and an item Audiobookshelf no longer has counts as removed. When Audiobookshelf refuses one item, ABM moves on to the next. Any other problem, such as Audiobookshelf being unreachable or its user's Delete permission being off, stops ABM there and leaves the rest. The next time, ABM tries the item it stopped at after the others. Either way the books stay deleted in ABM, the delete task records a warning saying what wasn't removed and why, and [System > Status](/en-gb/system/status/) shows a warning until they are removed. Each [link check](#linking-books-to-audiobookshelf-items) tries the waiting removals again before it reads the libraries, and its log says what it removed. The link check only runs while at least one root folder is paired, so until one is, the removals wait.
