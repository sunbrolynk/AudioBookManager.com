---
title: Moving a library in
description: Bring an existing collection into ABM safely.
---

## Before you start

1. Back up the collection. Library Import copies by default, but plan for mistakes.
2. Set up a root folder and a quality profile, and make sure Libex is reachable.
3. Decide copy, move or hardlink. Copy is safest. Hardlink saves space if the library and the source are inside one volume. Between two volumes, even of the same disk, ABM copies instead. See [Media Management](/en-gb/settings/media-management/).

## The steps

1. **Library > Library Import**, scan the folder.
2. Read the list. Matches show a percentage. Fix **Needs a look** and **Unmatched** rows with **Find a match**, or join rows that are one book split across folders.
3. Check the cover and extra files per folder only if you want to override the defaults.
4. Select the rows and add them.
5. Watch the task. The summary says how many files were copied instead of hardlinked and what failed.

## If your collection is already where you want it

Adding the folder as a root folder doesn't add any books by itself. ABM's scans only check books it already knows about, so it won't pick up what's in there. The books still have to come in through Library Import: the root's **Unmapped Folders** count under **Settings > Media Management** opens Library Import for that root.

Importing puts each book in ABM's own Author/Series/Book layout under the root folder the import goes into. When the scanned folder is outside every root, you can add it as a root folder or pick the root in the Import Workbench. Pick hardlink to leave the originals untouched without using more space. Books already inside a root folder are added where they are and their files are renamed in place. A file loose at the top of a root folder, or sharing a folder with other books, is moved into its own book folder in that same root. Nothing is copied. A joined row (several files put together as one book) counts as an import from outside when any of its files sits outside the root folder its folder is in: it is copied, moved or hardlinked into the root folder chosen for it, and On Import is sent.

## Gotchas

- A book already in the library is shown as such. To keep the copy you have, leave the row unticked, or answer **Delete these files, keep the library copy**, which deletes the scanned files.
- Delete in the bar removes the folders you ticked yourself on screen, with audio or without, after you type `delete`. It goes to the recycle bin if enabled and leaves other books in the same parent folder alone. A folder that can't be deleted is reported on its own row while the others still go. "Delete these files, keep the library copy" is decided at Add.
- An ASIN found in a description is a hint, not a match, unless the title also agrees.
- A match the files don't confirm, by their ASIN or by runtime plus series position or title, waits under **Needs a look** unticked, and **Select All** passes it by. See [Library Import](/en-gb/library-import/#how-a-match-is-accepted).
- ABM writes a `metadata.json` and an `.nfo` for every book it imports, so Audiobookshelf sees ABM's details. The cover and the other files are set under **Settings > Metadata**. See [Sidecar files](/en-gb/using/sidecars/).
