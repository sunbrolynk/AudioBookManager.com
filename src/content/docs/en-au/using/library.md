---
title: Library
description: Books, authors and series, and how ABM tracks their status.
---

The **Library** menu has three lists: **Books**, **Series** and **Authors**. **Add New** and **Library Import** put things in them. **Audible Library** and **Conversions** are covered on their own pages.

![The Books page in poster view: cover art with a Downloaded or Wanted bar, rating, author and monitored state](../../../../assets/docs/library-posters.jpg)

![The Books page in overview view: each book with its cover, series, narrator and description](../../../../assets/docs/library-overview.jpg)

![The Books page in table view: sortable columns for status, author, series, year, quality and size](../../../../assets/docs/library-table.jpg)

![The Books page in poster view with the light theme](../../../../assets/docs/library-light.jpg)

## Books

Each book is an overview row, a poster or a table line (the view switch is in the toolbar). A book has a status:

![A book's page: cover, rating, runtime, authors, narrators, series, synopsis and its files](../../../../assets/docs/book.jpg)

A book that has translators also shows them in a card after the narrators, on desktop and phone.

The Synopsis keeps the formatting of the book's description: paragraphs, line breaks, bold, italics, underline, strikethrough and lists. When there is no formatted copy, the plain description shows instead. Books and series already in ABM pick up the formatting on their next refresh, including a book's **Refresh & Scan**.

![The Files and Other files sections of a book's page, with codec, bitrate, size and format](../../../../assets/docs/book-files.jpg)

![A book's Libex chapters beside its embedded ones, each marked Matches, Differs, Missing or Extra](../../../../assets/docs/book-chapters.jpg)

- **Wanted**: monitored, no files yet. ABM searches for it.
- **Downloaded**: files are on disk.
- **Missing Files**: the book was downloaded, but its files are no longer where ABM expects them.
- **Unmonitored**: ABM leaves it alone.

A book with files counts as Downloaded, whatever status ABM recorded before. The status filter on the book list goes by the same rule.

The Books filter offers All, Downloaded, Monitored Only, Unmonitored, Missing, Missing Files, Wanted, Upgradable and Multiple Files, on desktop and phone. **Multiple Files** shows the books split across more than one audio file. For any other count, use **Files** in a custom filter (see below).

Open a book for its detail page: files, metadata, history, the quality ABM measured, whether it is explicit or abridged when the metadata source says so, and actions such as Refresh & Scan and the edit dialog (see below). See [Sidecar files](/en-au/using/sidecars/).

The arrows beside a book's title open the book before or after it, wrapping round at the ends. Opened from a series page, they go through that series' books in series order. Opened from an author page, they go through that author's books as the page lists them: series by series, then the books outside a series. Opened from anywhere else, such as **Books**, search, the Calendar, Wanted or a link, they follow the **Books** list's current sort and filters, and a book the filters hide steps through that sort without them. The → and ← keys do the same while nothing on the page has focus and no dialog is open. With no other book to go to, there are no arrows.

The detail page's **Write files** menu can also write one thing at a time. **Write All** comes first and writes every one of them. Then the audio file writes, **Write Audio Tags** and **Embed Cover**, then the book folder's files: **Create OPF**, **Create NFO**, **Create JSON** (`metadata.json`) and **Create .cue** (Libex's chapters as a [cue sheet](/en-au/using/chapters/#create-cue)). On a phone these are in the Actions sheet under **Write to folder and files**, in the same order: **Write All**, then the two audio file writes, then the book folder's files, each with the file name it writes. A row for the cover, description or narrators only shows when the book has one. **Write All** writes the audio tags and the cover in one pass, so each audio file is rewritten once. A file that already has every tag and the cover is left as it is. The cover comes from the copy ABM keeps for the book, and is downloaded only when that copy is missing or can't be used.

If you know Sonarr: a book is an episode, a series is a season-and-show in one, and an author is a way to group both. The difference is that one book can belong to several series, and ABM uses the primary one (the lowest position) when it needs to pick.

## Series

**Library > Series** lists every series as Posters or Overview. Each shows a bar such as `3/7 Books`, coloured Downloading, Continuing (everything released is downloaded and more is coming), Complete, Missing Books or Missing Books (Unmonitored). The filter offers All, Monitored Only, Unmonitored, Missing, Wanted, Complete, One Book Short and Incomplete. Complete, One Book Short and Incomplete list exactly the series that the footer's Complete and Missing Books counts add up to: One Book Short is a series with a single released book still missing, and Incomplete is every series with missing books. A series page shows the whole catalogue, including books you don't own. Filter it to All, In Library or Not in Library. **Add Remaining** or **Select to Add** brings the missing books in as wanted, and **Refresh Series** pulls the catalogue again. **Monitor New Books** (All or None, chosen in the Add New dialog) decides whether books that come out later are added as wanted. See [Series tracking](/en-au/using/series-tracking/).

In Overview, each series shows its description with the same formatting as a book's Synopsis.

![The Series page: one tile per series with how many books are in the library](../../../../assets/docs/series.jpg)

![A series page: every book in the series in reading order, with which are in the library](../../../../assets/docs/series-detail.jpg)

## Authors

**Library > Authors** lists authors as Posters or Overview, with the same progress colours as Series. The filter offers All, Has Books and No Books. An author page shows their catalogue grouped by series, with downloaded and total counts for each series, counted the same way as the [Series list](/en-au/using/series-tracking/#status-you-see), plus their quality profile, genres and rating. **Refresh Catalog** pulls it again and **Search Author** searches for their wanted books. **Monitor New Books** works the same as for a series, and an author starts at None.

![The Authors page: one tile per author](../../../../assets/docs/authors.jpg)

![An author's page: bio, quality profile and every book by them, grouped by series](../../../../assets/docs/author.jpg)

Deleting a series or author also deletes the books it has in the library. The dialog lists those books first, and flags any that are co-authored or also in another series. When there are books you type `delete` to confirm. Two boxes are off by default: one stops lists from adding these books again, and the other deletes the book folders and their contents from disk. Deleting them from disk is refused, with nothing changed, while the recycle bin is on but can't take the files. Afterwards ABM removes any other author or series left with no books, except ones you added yourself.

## Going back to a list

Going back from a book, series or author page puts **Books**, **Series**, **Authors** and **Audible Library** back where you left them, with the item you opened where it was. That works in every view and on a phone. Opening a list from the menu, or reloading it, starts at the top.

Ctrl+H and Ctrl+E jump to the top and bottom of the Books list in any view. On a settings page with unsaved changes, Ctrl+S (Cmd+S on a Mac) saves them, even while you're typing in a field. It does nothing while a dialog is open. Press `?` for every keyboard shortcut.

## Quality profile inheritance

A book's quality profile comes from, in order: its own override, its primary series, its primary author, then the default profile. See [Profiles](/en-au/settings/profiles/).

## The edit dialog

The edit dialog on a book changes ABM's own settings for it, not its metadata:

- **Monitored**
- **Quality Profile** (No Change when editing several)
- **Path**, for one book (with a button to recompute it), or **Root Folder** for a selection
- **Tags**
- **Write files**: one list of everything the save can write. **Write All** comes first and ticks every item, so one save writes every file Audiobookshelf reads. Then cover.jpg, desc.txt, reader.txt, an OPF, an NFO, metadata.json, a .cue, **Write audio tags** and **Embed cover**, which writes the cover into the audio files. The OPF, NFO and .cue are named after the book's first audio file (for example `Dune.opf`), or after the book when there is no audio. Editing one book, the list names the exact `.opf`, `.nfo` and `.cue` it will write

Changing a book's **Path**, or the **Root Folder** of a selection, asks whether to move the files. **Yes, move files** moves them to the new place. **No, I'll move files myself** only points ABM at the new place, and the old folder doesn't have to exist. Neither is preselected. A book's new **Path** must sit inside a root folder. The **Root Folder** of a selection must be one of your root folders, not a folder inside one. Moved to another root folder, each book keeps its folder structure under the new root rather than being reorganized.

The same dialog opens for series and authors and applies to each of their books. For an author or series it also has:

- **Root Folder**: the root folder new books go to (see [Media Management](/en-au/settings/media-management/#where-new-books-go)). A series can pick **Inherit from author** to use the author's. This only affects books added from now on and never moves existing ones.
- **Move Books To**: moves the books they already have to another root folder, and asks the same move-files question. Each book keeps its folder path below the new root folder.

The **Root Folder** field is hidden when you have only one root folder. The write options run when you save. For each book the folder files are written first, then the audio tags. When **Embed cover** is ticked as well, the cover goes in with the tags in the same pass, so each audio file is rewritten once. Left unticked, the cover stays out of the audio files, whatever the **Cover Art** tag field says. A file the book has nothing to put in (no description, no narrator, no cover) is skipped, not treated as an error. For one book or a selection of books you see it as a warning when you save. For a series or an author there is no warning, but the task's log lists each skipped or failed file write. Values are checked before anything is queued, so a bad one is refused at once instead of failing later. Each book is saved as it goes, so one book that fails doesn't undo the others, and audio tag errors are listed per book in the task's errors on the Tasks page.

## Tags

Only books carry tags. Editing the tags of an author or series changes them on the books it already has in your library. Tags steer indexers, notifications, profiles and the calendar's iCal feed. An import list can tag the books it adds. See [Tags](/en-au/settings/tags/).

## Custom filters

Library, Series, the Audible Library page and the Calendar let you build a custom filter from conditions. The value for Author, Narrator, Series, Publisher, Language, Genres, Tags, Keywords, Quality Profile, Format and Plans is one editable box with a list of every value already in your library. Typing narrows the list, picking an item sets it, and whatever you type is the value. Press Enter or leave the box to keep typed text even when it matches nothing. The search ignores accents, so `Brontë` also finds `Bronte`. On a phone, the sheet's search box works the same way, and tapping a row picks it.

Monitored, Released, Upgradable and Virtual Voice are Yes or No choices. Genres, Tags, Keywords and Plans match each value on its own. A value that contains a comma matches one entry with that name, such as `Mystery, Thriller & Suspense`, or the whole list joined with commas. Runtime is the book's length in minutes. On a number, **is** covers the decimals you leave off: Audible Rating is 4.5 also finds 4.59, and is 4 finds everything from 4 up to 5. Spaces before or after a value are ignored.

On Books, **Files** is the number of audio files a book has, compared with is, greater than or less than. It is only offered on Books.

Discover has custom filters too, with a shorter list of conditions. You type the value instead of picking it from a list, because its catalogue is filtered on the server. Released and Virtual Voice are still Yes or No choices. See [Filtering](/en-au/using/discover/#filtering).

## Selection

Select rows to act on several at once: monitor, search, tag, rename, delete. An action that finishes right away, such as an edit or a rename, answers with a pop-up message. One that links to the book or lists what failed is also recorded in the [Notification Center](/en-au/system/notifications/). An action that starts a task, such as a search, reports there when the task ends, and its button stays busy until then. An import list RSS sync, from the Library or the Calendar, reports how many items it added. It shows a warning when a list did not sync or some items had a problem, and an error when no import list is enabled or none of them synced. The [Notification Center](/en-au/system/notifications/) lists each of those lists and items with its reason. A book's refresh, from Book Detail or from the book on a series or author page, reports how many files it found and how many were new. It shows a warning when it marked the book wanted, left its files alone, or scanned the folder without new metadata, with the reason: Libex couldn't answer, the book's store limits or refuses lookups, or no store has the book. The same warning shows when only [Local Storage](/en-au/metadata/control/#local-storage) answered, which fills in missing details and changes nothing else. When it left the files alone but updated the metadata, the warning says the metadata was updated. Any other refresh that couldn't scan the files shows an error with the reason, which also says when the metadata was updated, or why it wasn't. Renaming files shows a warning when it renamed none, because each file was missing on disk, already had its new name, or its new name was taken. When some books fail, it lists them, as an error if nothing was renamed and as a warning if some files were. When a rename or a move fails and some files can't be put back, the Notification Center says where each one is now. A refused book or file refresh shows the server's reason. Writing audio tags says how many files it updated, shows a warning when the write finished with warnings, and an error when some files failed. Deleting books runs as a task. Its result, including how many it actually deleted, is recorded in the [Notification Center](/en-au/system/notifications/), and the list refreshes in place. A delete that removes files, of one book or several, is refused with the reason before anything changes while the recycle bin is on but its folder doesn't exist, can't be written to or doesn't answer. See [Gotchas](/en-au/settings/media-management/#gotchas). Typing `delete` is only asked for deletes that remove files or data for good, such as a series or author with their books, a single file on disk, or the Workbench's delete-these-files choice. Removing a tag, profile, indexer or list entry is a plain confirm. A refused or failed delete of a book, series or author, a refused removal on Blocklist or Queue, and a refused or failed folder removal on a Library Import session each show as a pop-up message with the server's reason. Files a delete couldn't remove are named in an [Activity Log](/en-au/system/activity-log/#files-a-delete-left-on-disk) entry. With **Delete Book Folder** on, deleting a book removes its folder. When that folder holds anything of a book you aren't deleting with it, only the book's own files and sidecars go and the rest stays. That covers another book's files or folder, audio not imported yet (loose beside it or in a folder beneath it), and another book's description, reader or metadata file. Books you delete together count as one, so a folder that holds only them can be removed whole. A folder that is, or holds, a root folder, the recycle bin, a backup folder or ABM's own data always stays, and only the book's own files and sidecars go. When the book's folder is a link, only the book's own files go, and the folder the link leads to keeps everything else. Ticking **Delete Book Folder** first checks each book's folder and lists, under the book's title, the other files in it that would be deleted too, such as your own notes. A cover image in the folder is always listed, since ABM can't tell its own cover from one you swapped in. Books deleted together are checked as one, so a file in a folder they share is listed once. Each book shows up to 20 files, then how many more. A folder that stays lists nothing, since only the book's own files go. Delete waits until the check is done. For 200 books or more the check runs in the background as a **Delete Preview** task, and the dialog shows a progress bar and how many books it has checked so far. Closing the dialog, or unticking the box, while that check runs stops it, since its list is only for that dialog. When a folder can't be checked, the dialog says so and you can still delete. When the whole check fails or is stopped, the dialog says why in one line and you can still delete. A check that finishes or is stopped records nothing in the Notification Center, since the dialog shows how it went. One that fails is recorded there. Deleting a series or author with **Delete Book Folders** ticked lists the same files for each of their books. Organize previews every move and rename first; see [Book Naming](/en-au/settings/media-management/#book-naming). On a phone, see [Phone use](/en-au/phone/).

When the [Audiobookshelf connection](/en-au/settings/audiobookshelf/) is turned on, deleting books, or a series or author with books, also offers **Remove from Audiobookshelf**. It starts the same as **Delete Book Folder** and follows it until you change it yourself. With it on, ABM removes each deleted book's entry from Audiobookshelf once the delete is done, and every listener's progress and bookmarks for that book are lost. Only the entry goes. ABM never deletes files through Audiobookshelf, so files the delete moved to the recycle bin stay there. While ABM's last check of the connection found the Audiobookshelf user's Delete permission off, the choice can't be turned on and the dialog says why. A book that isn't linked to an Audiobookshelf item has nothing to remove. When Audiobookshelf can't be reached or refuses, the book is still deleted from ABM, the task records a warning saying what wasn't removed, the Notification Center shows "Deleted, but not removed from Audiobookshelf" unless something else in the delete failed too, and the next link check tries again.

With **Remove from Audiobookshelf** off, a book in a root folder paired with Audiobookshelf stays there. Deleting it with **Delete Book Folder** on, or its series or author with **Delete Book Folders** on, makes Audiobookshelf mark it missing, and it keeps every listener's progress until you remove it in Audiobookshelf. With **Delete Book Folder** off, the book and its progress stay in Audiobookshelf as they were. See [Deleting books](/en-au/settings/audiobookshelf/#deleting-books).
