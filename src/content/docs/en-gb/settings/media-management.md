---
title: Media Management
description: Languages and stores, root folders, importing, extra files, recycling, scans, upgrades and permissions.
---

**Settings > Media Management** controls where books live and how files move in. Settings marked advanced appear with **Show Advanced**.

![Settings, Media Management: importing options](../../../../assets/docs/settings-media.jpg)

## Languages and Regions

**Home** shows the home language and Audible store: English and the United States store. Books in the home language are always shown, and every search covers the home store.

**Also Show These Languages** lists the languages of every Audible store, then any other language your author, series and Discover catalogues hold. A language you add is shown and added like the home language. **Also Search These Audible Stores** lists the other Audible stores. Each store you add is searched beside the home store everywhere you search for or match a book: [Add New](/en-gb/using/add-new/#languages-and-stores) for books, authors and series, and [Library Import](/en-gb/library-import/#how-a-match-is-accepted)'s scan, match search and other editions. Both are empty by default, so only the home store is searched.

The languages decide what the discovery pages show:

- Add New's search results, an author's catalogue, a series' catalogue and Discover leave out books in other languages, and say how many with **Show N books in other languages**. That shows them until you press **Hide books in other languages**.
- The [Calendar](/en-gb/using/calendar/#coming-soon-and-recent) leaves them out, with no control to show them.
- Adding an author or series, **Add missing books** and [Monitor New Books](/en-gb/using/series-tracking/#monitor-new-books) skip them, and the task result says how many were skipped. A series page's **Add Remaining** adds only the books shown by default.
- An author's or series' totals, its status and whether it's complete count only the books in a shown language, the books with no language listed and the books in your library. That covers the Series and Authors lists and the counts for each series on an author page. Showing the books in other languages on a page doesn't change them.

A book with no language listed is always shown, and so is a language that starts with a shown one, so `English (US)` counts as English. Nothing in your library is ever hidden, whatever its language. A lookup by ASIN on Add New always shows the book. A [Discover](/en-gb/using/discover/) custom filter on Language shows every language, so the filter decides.

The languages and stores save with the page's **Save** button. If they can't be saved, the rest of the page still saves and the error says so.

## Root Folders

A root folder is a directory ABM manages books in. Add one with **Add Root Folder**, which opens a folder browser with a typeable path. A path you type or paste is used when you press Enter, click away from the box or press **Select Folder**. If the browser's **Create new folder** fails, the message names the cause: a folder ABM's user can't write to (it names both the folder and the user), a full disk, a read-only filesystem, or a parent folder that no longer exists. It also refuses to make a folder directly in `/` or inside a system folder, including through a link that points there, and says which folder. ABM can also list unmapped folders under a root and import them. A root's free space and hardlink support are checked when it is added. Removing a root with books in it asks what to do: **Remove from ABM only** (the default) forgets the books under it and leaves the files, and **Delete the books and their files** deletes each book ABM has recorded under the root the way deleting that book does, through the recycle bin when it is on, and removes the author and series folders that leaves empty. The root folder itself, and anything in it that doesn't belong to a book, stays on disk. **Delete everything in this folder** does the same for the books, then deletes every other file in the folder too, through the recycle bin when it is on, and removes the folders that leaves empty. The root folder itself stays, and a link inside it is removed without following it. It's refused when the root folder is a link, sits in a system folder, or is or holds another root folder, the recycle bin, a backup folder or ABM's own data. It's also refused with "the backup folders could not be read" while ABM can't read its saved backup settings (see [Gotchas](/en-gb/settings/media-management/#gotchas)). If any book's files can't all be deleted, or a book's folder is left on disk, nothing else in the folder is deleted, and the message says so. Both delete choices are refused for a root folder that isn't there, such as an unmounted share, and while the recycle bin is on but its folder doesn't exist, can't be written to or doesn't answer (see [Gotchas](/en-gb/settings/media-management/#gotchas)). If some files or book folders can't be deleted, the root is still removed and a warning says how many files in how many books, how many book folders, and how many other items in the folder, stayed on disk. The log names each one, and the warning is also recorded in the [Notification Center](/en-gb/system/notifications/), where **View Related Logs** opens [Log Files](/en-gb/system/logs/). A root with books in it makes you type `delete` to confirm, and **Delete everything in this folder** always does. A root with no books in it offers **Remove from ABM only**, which touches nothing on disk, and **Delete everything in this folder**. Removing a root also deletes any auto-tag rule condition that named it. A rule left with no conditions is deleted too, and a warning names it. It also removes the root's [Audiobookshelf pairing](/en-gb/settings/audiobookshelf/#libraries). A root folder an import list adds books to can't be removed, whichever choice you pick: ABM refuses and names the lists, such as "Used by Import Lists: My Wishlist, ABT List". Move those lists to another root folder first.

Adding a root folder that is, contains or sits inside the [recycle bin](#recycle-bin) is refused with HTTP 400, naming the bin. Adding one that is, or leads into, a system folder (`/bin`, `/boot`, `/lib`, `/sbin`, `/proc`, `/usr/bin` or anything inside them) is refused with HTTP 400 in the arr apps' words, judged both as typed and where its links lead. Root folders can't be nested. Adding one that sits inside another root, or that contains one, is refused with HTTP 400 naming the other root. If you already have a nested pair, System > Status warns and names both paths. A book counts under, and is removed with, the most specific root that holds it, so removing the outer root leaves the inner root's books alone, and both delete choices are refused while another root lies inside the one you're removing.

A root folder can be a link to your library somewhere else. Every disk scan checks where a root really leads, and a root that is, or now leads into, a system folder (`/bin`, `/boot`, `/lib`, `/sbin`, `/proc`, `/usr/bin` or anything inside them) is not scanned: the scan names the path the way the arr apps do, such as "Path '/boot/books' is child of system folder /boot", and your other roots still scan. A book whose folder or root leads into one is skipped the same way, and a refresh of it leaves its files untouched. Point the root, or the link, back at your library folder.

During a library scan, a book refresh, a Library Import or a conversion restore, a root folder that is missing, can't be read or doesn't answer is treated as unavailable: ABM doesn't create it, change the files or file records of its books, or mark them missing. A refresh still updates a book's metadata. A slow network share gets up to 2 minutes to wake for a scan, a refresh task or an import. Refreshing one book from its page, and a restore, wait 10 seconds, so try again once the share is awake. The reason is given with the root's path: it "does not exist", it "cannot be read" (usually folder permissions, such as the PUID and PGID a Docker container runs as), it "is not answering", or it leads into a system folder. A scan reports it as "Library root <reason>: <path>", and an import fails the books going into it with "Root folder <reason>: <path>".

A book's root is worked out from where its folder is: ABM finds the root folder that contains the book's path (the most specific one wins). There is no root setting on a book, and changing a book's path changes its root with it. Completed downloads, Manual Import, Library Import and the Import Workbench each file a book into that book's own root. The Audible library mirror places each new book by its series' root folder, else its author's, else the default, as in [Where new books go](#where-new-books-go), and queues nothing while any root it would use is low on space.

The default root folder is the fallback for new books that nothing more specific places. See [Where new books go](#where-new-books-go).

### Where new books go

A new book with no root folder picked for it goes to the first of these that applies. That covers a book added with **Automatic (author / series root)**, which is where the Add Book dialog and adding from the Audible Library page start, a book Monitor New Books finds for an author or series, and a book from a Library Import whose root folder is left on **Automatic**:

1. the series' root folder, if the series has one;
2. otherwise the author's root folder, if the author has one;
3. otherwise the default root folder.

An author gets a root when you add it. The Add New dialog asks, unless you have only one root folder, in which case the author takes that one. A series starts as **Inherit from author**, which means it has no root of its own, and you can pick one to override the author. Change either later in the [edit dialog](/en-gb/using/library/#the-edit-dialog). That only decides where books added from now on go. It never moves a book you already have. An author with no root folder yet, such as one first added along with a book, takes the root folder that book lands in.

Removing a root folder clears it from every author and series that used it, so they fall through to the next step.

Manual Import checks free space on each book's own root folder. When a batch goes to more than one root, each root's share is checked against that root, and the message names the root that is short.

## Folders (advanced)

| Setting | Default | Effect |
|---|---|---|
| Create Empty Book Folders | off | Creates missing book folders on add, on root folder change and during a disk scan. Ignored while **Delete empty folders** is on, so a folder is not made only to be removed. |
| Delete empty folders | off | During a disk scan, goes through the book folders ABM has recorded. A book's folder with no files left is removed, with the author and series folders that leaves empty, up to but never including the root folder. A book's folder that still has files only loses its empty subfolders. A folder no book records, such as an empty mount point, is left alone unless **Delete every empty folder in the root folder** is on. A book's folder that holds another book's folder, a root folder, the recycle bin, a backup folder or ABM's own data is always left alone. It never follows a link out of the root. An Organize move also removes the folders it leaves empty the same way. |
| Delete every empty folder in the root folder | off | Shown while **Delete empty folders** is on. During a disk scan, also removes empty folders no book uses, anywhere in the root folder. The root folder itself, hidden folders and folders a system or NAS makes (such as `@eaDir` or `lost+found`) and everything in them, and a folder that is or holds another root folder, the recycle bin, a backup folder or ABM's own data are left alone. It never follows a link. |

## Importing

| Setting | Default | Effect |
|---|---|---|
| Skip Free Space Check | off | For when ABM cannot detect free space on a root |
| Minimum Free Space | 100 (MB) | An import that would leave less than this is refused |
| Use Hardlinks instead of Copy | on | For completed downloads: hardlink instead of copy, so seeding does not double the space. Needs the same volume. |
| Library Import | Copy | The default for [Library Import](/en-gb/library-import/): copy, hardlink or move. It only preselects the choice; the Add to Library dialog still greys Hardlink out when a root the import lands in can't use it. |
| Import Extra Files | on | Whether non-audio files come along at all. Applies to Library Import, Manual Import and completed downloads |
| Extra File Extensions (advanced) | empty | More file types to bring along, kept under their own names, for example `srt, lrc`. With or without the dot, separated by commas or spaces. Blocked types, such as executables and partial downloads, can't be saved. Disabled while **Import Extra Files** is off |
| Preferred Cover (advanced) | Matched | Matched edition's cover, or the folder's best image, when both exist |

**Import Extra Files** brings a book's other files along with its audio. Five options pick which kinds come along, and a file matching **Extra File Extensions** comes along even when its kind is off:

| Option | Default | Covers |
|---|---|---|
| Cover art | on | Cover plus back-cover and booklet scans |
| Book info files | on | metadata.json, .opf, desc.txt, reader.txt. A release .nfo stays behind unless you choose it |
| PDFs & companion docs | off | PDFs shipped with a book |
| Chapters, transcripts & playlists | on | .cue, chapter lists, subtitles, lyrics, playlists. File names inside them are rewritten to the renamed audio. |
| Audible originals & ebooks | off | .aax/.aaxc, vouchers, epub and similar |

Partial downloads and executables are never imported. ABM's own `metadata.json` is always handled by ABM.

An import never replaces a file that isn't the book's own. When something already sits at the name a completed download, Manual Import or Library Import would give a file, and it isn't one of that book's files, it is left alone and the import reports the file it skipped. A broken link at that name counts too. An upgrade or a re-download still replaces the book's own copy. Parts added to a book are numbered after the parts it already has. An Audible download that would land on such a file fails and says why, and it keeps the book's own copy until the new file is in place.

A book holds one copy of its audio. When a completed download, an Audible download, Manual Import or Library Import brings files to a book that already has some, ABM decides whether they are another copy of the book or parts it is missing. Runtimes decide first: files that make up the book's length together with the ones it has are its missing parts, and files that run as long as the book or its copy are another copy. Part numbers decide only what the runtimes leave open. When neither can tell, both sets of files are kept. Another copy, such as a different format or the same book split differently, replaces the one the book has. A part sent again replaces only that part and keeps its name, and added parts are numbered after the parts the book already has.

A replace is all or nothing. The old files are set aside until the new copy is in place and recorded, then go to the recycle bin, or are deleted for good when the recycle bin is off. Other files named after a replaced file, such as `Part 01.nfo` or `Part 01.mp3.srt`, go with it, unless they are also named after audio that stays. The new copy's own files, the book's `metadata.json` and its covers stay. An import that can't land every file of the new copy, or fails before it is recorded, takes the new files back off and puts the old copy back as it was. Manual Import and Library Import report that as "Kept the current copy". If the recycle bin is on but can't be used, the import stops before placing anything, so the old copy is never left beside the new one.

A completed download, or an Audible download where you didn't choose to replace your copy, replaces the copy you have only when it ranks higher on the book's quality profile, the book is below its cutoff and the profile allows upgrades, as in Sonarr and Radarr. A copy at the same quality, a lower one, or any copy while upgrades are off or once the book has reached its cutoff is turned away as not an upgrade. It places nothing, and an indexer download is left in the client. Library Import replaces with the files you pick. A Manual Import or an Audible download where you chose to replace your copy always replaces it, and one where you chose to keep your copy never does. History, the activity log and notifications show a replace as an upgrade only when a completed download replaces the whole copy with one that ranks higher. Any other replace shows as an import.

Before a Manual Import, the conflict check shows which names are already taken in the book's folder: the book's own files there are replaced, and anything else is skipped. It also lists which of the book's files the import replaces, says whether they go to the recycle bin or are deleted, and warns when the book's current files already run its full length, so the new ones would be added as more parts after them. When the files would replace any of the book's files, Manual Import asks before it imports, whether you start it from Library, Wanted, the dashboard, a book's page or a download in the queue. The question, "You already have this book", lists the files that would be replaced. **Replace my copy** replaces them, even when the book's quality profile ranks the new files lower. **Keep my copy** replaces nothing. From Library, Wanted, the dashboard or a book's page it imports only the files that add parts the book is missing, leaves the rest where they are, and the task says how many it left out. From the queue it imports nothing, leaves the download in the client and says why. **Cancel** closes the question and imports nothing. When one import would replace files of several books, it asks once for all of them and lists each book with its files. Files that only add parts the book is missing import without asking. In the Manual Import window opened from Library, Wanted or the dashboard, once you start the import, a File Exists warning marks each file that would replace one of the book's.

A Manual Import where every file was refused or failed ends as failed and lists each file with its reason. Adding files to a book already in the library fails when none of them could be added, and the book is left as it was.

A Manual Import stopped from [Tasks](/en-gb/system/tasks/) brings no extra files along. Set to **Move Files**, it leaves a part-imported book's cover and other extra files in the source folder.

The Hardlink choice for **Library Import** is not the same as **Use Hardlinks instead of Copy**. That one is for downloads. The Library Import default is only what the Add to Library dialog preselects.

## File Management

| Setting | Default | Effect |
|---|---|---|
| Unmonitor Deleted Books | off | A book deleted from disk is unmonitored |
| Change File Date | None | Changes file dates on import and rescan |
| Enable Recycle Bin | on | Deleted book files, the files an import or download replaces, and the originals a conversion replaces move to one bin instead of being deleted. Off means they are deleted for good |
| Recycle Bin | empty | Where the bin is. Empty uses `/config/recycle`, with a `media` folder for deleted book files and a `conversions` folder for replaced conversion originals |
| Recycle Bin Cleanup | 7 (days) | How long items stay, for both folders. 0 disables automatic cleanup |
| Library Scan Interval | 24 (hours) | Hours between automatic scans. Choices are Disabled, every hour, 6, 12 or 24 hours, or weekly |
| Watch for Changes | on | Scan when files are added, removed or changed. A root folder the system can't watch, such as one past the inotify watch limit, is logged and skipped instead of stopping startup |
| Cover Cache Workers | 4 | How many covers are downloaded at once when caching artwork, from 1 to 16 |

A scan or refresh treats file extensions in any case (`Chapter 1.MP3`) and files at any depth (`Disc 1/`, `Disc 2/`) as the book's audio. A book whose folder is an author folder is the exception: a rescan takes only its loose files, never the audio of the books in the folders beneath it. A book's files are left alone when they can't be read, or when the tracked ones still exist somewhere other than the folder searched: ABM's records of them don't change, a single-book refresh says why, such as "Some files could not be read; files left untouched.", and a library scan counts the book as skipped. A scan also skips a book whose folder is busy with a file transfer or another scan, with the reason "its folder is busy with a file transfer or another scan". That is routine, especially for a Watch for Changes scan during an import, and the next scan picks the book up.

A scan decides the same way whether untracked files beside a book's tracked ones are parts it is missing, which it tracks, or another copy, which it never tracks. Another copy of the book's tracked files, or an extra file beside files that already run the book's full length, stays on disk untracked and the log warns about it, so you can sort it out with Manual Import. A folder with nothing tracked yet that holds the book twice tracks only the better copy. A scan never deletes a book's files. It only removes empty folders, and only while **Delete empty folders** is on.

A book, author or series refresh, and the book refresh endpoint, also leave a book's files alone while they are being imported or scanned. The book is reported as skipped with "A file transfer or scan is in progress; files left untouched." A book's refresh still gets its metadata first and says whether it was updated. The book refresh endpoint answers `success=false` with that message, and its `metadata_updated` field says whether the metadata was updated, with `metadata_error` saying why it wasn't. When the book has no root folder or the naming format can't build its folder, the endpoint answers 400, and the reason ends with "Its metadata was updated." when it was, or "Metadata not updated:" and why when it wasn't. In author and series results it counts as a skipped book with error type `import_pending`, not as updated. A scan also leaves a book alone while an import is bringing its files in, and counts it as skipped. Library Import, Audible downloads and Manual Import wait up to 10 minutes for a scan already reading the book, and a Manual Import fails only the files of a book the scan holds longer. An import into a book that already has files also holds those files, so it never moves them while another task is deleting, renaming or tagging them. Those imports wait up to 10 minutes for that task as well. When a Manual Import's wait runs out, it fails with "Another task kept writing the files of a book in this import, so nothing was imported. Try again once it finishes." A finished download never waits, including one you import with **Manual Import** from an Activity row: see [Activity](/en-gb/using/activity/). Audible downloads land in the library under a temporary name, so a scan never sees a half-copied file.

## Recycle Bin

There is one recycle bin, set here. Inside it, `media/` holds deleted book files and `conversions/` holds the originals a conversion replaced when **Delete Original** is on. The one setting and the one retention above cover both. The Conversions page has no bin settings of its own, and the bin is never emptied by size, only by age.

Keep the bin outside every root folder. A bin that is a root folder, sits inside one, or contains one is refused, and so is a folder in a system folder (`/bin`, `/boot`, `/lib`, `/sbin`, `/proc`, `/usr/bin` or anything inside them) or one that is, or holds, ABM's own data: its config folder, which holds the key file, and the database's folder. The refusal shows under the folder field, with the server's reason, when you pick a folder, or when you press Enter or leave the field after typing one. System > Status still warns about a bin that already sits inside a root. Old files are only cleared from the bin after checking it again: a bin that now leads into a system folder or ABM's own data, through a link for example, is left alone.

Purge, expiry and restore of conversion originals act only on files inside the `conversions` folder. If that folder links to another ordinary folder, ABM follows the link. If it leads into a system or app data folder, nothing is removed or restored, and **Recycle Bin Cleanup** says why. A restore is also refused when the original folder now leads into a system folder, or its root is missing, can't be read or doesn't answer. A conversion original left in an earlier bin folder can still be restored or purged from its own `conversion_<job>` folder, as long as that is still a real folder and not a link, and the earlier bin doesn't lead into a system or app data folder.

Picking a new folder, in the folder browser or by typing a path, asks right away what to do with what is in the old bin: **Move them to the new folder**, **Leave them where they are** (they stop being cleaned up automatically), or **Delete them**, which makes you type `delete` to confirm. Move and delete also refuse a new folder nested inside the current bin. Nothing moves on disk until you press Save. If you save while you're still typing the path, ABM checks the folder first. A new folder asks its question before anything is saved, and your answer finishes the save. Cancel saves nothing. A folder that can't be used stays in the field with the reason under it, and everything else is saved. While **Show Advanced** is off the field is hidden, so the reason shows as a pop-up message instead. A move and a delete then run as the tasks **Move Recycle Bin** and **Empty Old Recycle Bin** on System > Tasks. A move switches the bin only once the old one is empty, so one that fails partway keeps the old bin and can be run again. Only one of them runs at a time. If either task cannot be queued, the change is refused with "Could not queue the recycle bin task.". If an old bin holds a root folder, its files can only be left in place.

## Quality Upgrades

| Setting | Default | Effect |
|---|---|---|
| Automatic Upgrade Search | on | Periodically searches for better releases of downloaded books still below their cutoff. Only a release better than what the book has is grabbed. A delayed release is checked again when its wait ends. |
| Upgrade Search Interval | 24 (hours) | How often it runs |

## Permissions (advanced)

| Setting | Default | Effect |
|---|---|---|
| Set Permissions | off | Run chmod on import and rename |
| chmod Folder | 755 | Octal mode for folders and files, without execute bits for files |
| chown Group | empty | Group name or gid. Use a gid on remote file systems |

## Gotchas

- If the recycle bin is enabled but its folder doesn't exist, can't be written to or doesn't answer within a few seconds, deleting books, authors, series or a root folder with their files is refused with HTTP 400 and the reason before anything changes, instead of deleting permanently. Nothing is removed from ABM. The delete's task checks the bin again when it runs and deletes nothing if the bin can't take the files by then. A bin folder you set is never created by a delete when it is missing, since it may be a share that isn't mounted. The default bin is created when a delete needs it.
- If a scan or another write is using a book's files when you delete the book with its files, the book is kept and nothing changes. A delete from the library, of one book or several, and an author or series delete list that book as an error and delete the rest. `DELETE /api/books/{book_id}` answers HTTP 409 "The book's files are busy (a scan or another write is in progress). Try again shortly." A root folder delete counts it as a book that could not be removed and deletes nothing else in the folder. An import list cleanup keeps it until the next sync.
- If you delete a book with its files and ABM can't read the book's folder or a folder inside it, or can't get into a folder above it, the book is kept and nothing changes. `DELETE /api/books/{book_id}` answers HTTP 400 naming the folder it couldn't read and the user ABM runs as, such as "Folder '/audiobooks/Author/Book' is not readable by user 'abc', so nothing was deleted". A delete of one book or several from the library lists that book as an error and deletes the rest. A root folder delete counts it as a book that could not be removed and deletes nothing else in the folder. An import list cleanup keeps it until the next sync.
- If ABM can't read its saved backup settings, it removes no folder, since it can't tell which one holds your backups. A delete, move or cleanup that would remove a folder is refused with "the backup folders could not be read" or leaves the folder where it is. Deleting a book still deletes the book's own files, and Manual Import refuses each file with the same reason. The log says why. A backup fails the same way before it writes anything; see [Backups](/en-gb/settings/general/#backups).
- Hardlinks only work inside one filesystem. Files that cannot be linked are copied, never moved, and counted in the import result.

## File names

Rename Files, Organize, Library Import, Manual Import, Audible downloads and Merge Parts all name a book's audio files from the Standard Book format in [Book Naming](#book-naming), so they agree. The other conversions name theirs after the original (see [Where the new files go](/en-gb/using/conversions/#where-the-new-files-go)). With the default format a file is named `Title - (Part 01) - (2020) - (MP3).mp3`. A one-file book has no part. A multi-file book gets `Part 01`, `Part 02` and so on in listening order, padded to at least the width of the file count, and the extension is lowercase. A rename where files trade names, or shift by one, goes through without losing any. A book whose file names don't match the format, or that has an upper-case extension, shows as needing a rename the next time Rename runs.

Names are cut to fit the 255-byte filename limit. Only the book title and subtitle are shortened, never the part number, the extension or anything else the format adds, and folder names, split chapter files and sidecars named after the audio get the same treatment, so a folder keeps its ` [ASIN]` tag.

## Book Naming

Book Naming sets how ABM names files and folders, and it is saved with the page's one Save along with the rest of Media Management. It has Rename Books, Replace Illegal Characters, Colon Replacement (with a custom option), and formats for Standard Book, Author Folder, Series Folder, Standalone Folder and Book Folder. Each format shows a live example, and a token list shows every token you can use. The Author tokens use the book's first author. A book with no author but a translator uses its first translator instead, and a book with neither uses Unknown.

A format can't type any of `\ / : * ? " < > |` outside its tokens, because Windows and SMB shares refuse them in a file name. `{Book Title}: {part:00}` is one example. Saving such a format is refused with a message naming the format. Characters that come from a book's own metadata are handled by Replace Illegal Characters and Colon Replacement instead. The Standard Book format stays on the page and is checked on every save even with Rename Books off, because Audible downloads, the extra parts of a book and files whose own names would clash still take their names from it, so it can't be left empty.

Library, Series and Authors also have an **Organize** action on the selected books, and so does a book's own page. It opens a preview of every change first, and nothing moves until you confirm it. Organize then moves and renames: it moves each book's folder to where the naming settings put it and renames its files. It runs as a task you can follow and stop from [Tasks](/en-gb/system/tasks/), and after a restart it resumes where it left off. A stopped Organize finishes the book it is on and leaves the books it had not reached as they were. Only one Organize runs at a time. There is no undo, so check the preview. Bulk rename stays on Library, Series and Authors as **Rename Files**.

If an Organize is interrupted, the next run resumes where it stopped. A book the interrupted run had already moved or renamed on disk is found at its new location and its records are updated, so nothing is moved twice. The preview shows such a book as already moved or already renamed, and the result counts it as reconciled. A book is only reconciled when ABM can prove the folder is that book's: its files must match what ABM has recorded and no other book may claim the folder. Otherwise the book is skipped, with the reason. A book whose pending renames swap two files of the same size, or of an unrecorded size, is skipped too, because the files could not be told apart if a run stopped halfway. There is still no undo.

A file or folder is skipped when something else already has its new name, and a broken symlink at that name counts as something. A rename that only changes letter case, such as `book.mp3` to `Book.mp3`, goes through on a drive that ignores case, like an SMB share or a Windows or macOS folder, because the only thing there is the book's own file or folder. The same goes for moving a book's folder from its edit dialog.

The preview lists only the books that would change. Tick **Show all selected books** to see the rest too. It loads in pages, so use **Load more** to keep going through a big selection. The preview's title counts how many books will change and how many will be skipped.

On a book's page, a book whose folder isn't where the naming settings would put it says so, shows the folder it would go to, and has an Organize button.

When a book's new folder would sit inside the folder it is in now, Organize makes the subfolder there and moves only that book's own files into it: its audio, plus the cover, chapter and other sidecar files ABM keeps for it. Anything else in the folder stays where it was. The preview says "Moves into a subfolder" and lists what stays, and the result dialog lists the files left where they were. If a move fails partway, the files already moved are put back. Moving a book's folder from its edit dialog into a subfolder of itself works the same way. Neither nests a book into a folder that already holds audio that isn't the book's, loose or in a folder beneath it. Organize skips such a book and the edit dialog refuses the move, each saying why. The same goes for moving a book's folder out to a new place when that folder is a link, leads into a system folder, or is, or holds, a root folder, the recycle bin, a backup folder or ABM's own data.

Library Import follows the same naming settings, including when it adds a book that already sits in a root folder or moves files into a book you already have. With Rename Books off, each file keeps the name it came with. A file whose name would clash with another file in the batch, or with one already in the book's folder (case ignored), takes the name from the format instead, and the import notes which files it did that for. With Rename Books on, files that would get the same name are numbered by position, so Manual Import never skips one.

A Standard Book format that would still give two files in one folder the same name, case ignored, is refused before any file is copied, moved or renamed. `{Original Filename}` with `CD1/01.mp3` and `CD2/01.mp3` is one example. The import fails with a message naming the file, Rename Files refuses the book, and Organize skips it and says why. An Audible download has no original file name, so `{Original Filename}` names it after the book's title.

When Organize renames a book's audio in a folder it shares with other books, the sidecars named after that audio follow it. A file that belongs to another book in the folder stays as it is, including one named after that book's audio. A sidecar whose new name is already taken stays where it is, and so does any sidecar that would have taken its old name. Each one is listed in the Organize result in the [Notification Center](/en-gb/system/notifications/).

If a run stopped partway through renaming sidecars, the next Organize gives back any sidecar it left under a temporary name and finishes the rename. One that is empty, or whose name has been taken since, stays under the temporary name. When the run resumes renames that chained names between a book's files, a sidecar only follows if ABM can tell which file it belongs to. Otherwise it stays where it is. Each sidecar left that way is named, with the reason, in the [Notification Center](/en-gb/system/notifications/), where the run shows as a warning, "Organize finished with problems". When the stopped run had already finished renaming files that traded names with each other, their sidecars stay as they are.

The default layout is `Author/Series/Vol 01 - 2004 - Title [ASIN]/Title - (2004) - (MP3).mp3`. A standalone book has no series folder or volume: `Author/2004 - Title [ASIN]/Title - (2004) - (MP3).mp3`. A series book with no position also starts with the year. A year that isn't known is left out, never written as `(Unknown)`.

If you know Sonarr: this is Sonarr's Media Management, naming formats included.
