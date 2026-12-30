---
title: Moving a library in
description: Bring an existing collection into ABM safely.
---

## Before you start

1. Back up the collection. Library Import copies by default, but plan for mistakes.
2. Set up a root folder and a quality profile, and make sure Libex is reachable.
3. Decide copy, move or hardlink. Copy is safest. Hardlink saves space if the library and the source are inside one volume. Between two volumes, even of the same disk, ABM copies instead. See [Media Management](/en-au/settings/media-management/).

## The steps

1. **Library > Library Import**, scan the folder.
2. Read the list. Matches show a percentage. Fix **Needs a look** and **Unmatched** rows with **Find a match**, or join rows that are one book split across folders.
3. Check the cover and extra files per folder only if you want to override the defaults.
4. Select the rows and add them.
5. Watch the task. The summary says how many files were copied instead of hardlinked and what failed.

## If your collection is already where you want it

Adding the folder as a root folder doesn't add any books by itself. ABM's scans only check books it already knows about, so it won't pick up what's in there. The books still have to come in through Library Import: the root's **Unmapped Folders** count under **Settings > Media Management** opens Library Import for that root.

Importing puts each book in ABM's own Author/Series/Book layout under the root folder the import goes into. When the scanned folder is outside every root, you can add it as a root folder or pick the root in the Import Workbench. Pick hardlink to leave the originals untouched without using more space. Books already inside a root folder are added where they are and their files are renamed in place. A file loose at the top of a root folder, or sharing a folder with other books, is moved into its own book folder in that same root. Nothing is copied. A joined row (several files put together as one book) counts as an import from outside when any of its files sits outside the root folder its folder is in: it is copied, moved or hardlinked into the root folder chosen for it, and On Import is sent.

## Moving from two volumes to one

If ABM has your library and your downloads as two volumes, it copies every torrent. One volume that holds both lets it [hardlink them](/en-au/settings/media-management/#when-torrents-are-copied-instead). No files move on disk. ABM only learns the new paths.

The steps use this example. Put your own folders in their place:

```yaml
# Before
- /path/to/data/media/audiobooks:/audiobooks
- /path/to/data/torrents:/downloads

# After
- /path/to/data:/data
```

1. Let running downloads finish, then press **Backup Now** under **System > Backups**.
2. In `docker-compose.yml`, replace the two volume lines with the one line for the folder that holds both. Keep the `/config` line. Don't leave the old lines in beside the new one. Run `docker compose up -d`. ABM can't find your books' files until step 4, so don't delete books or scan the library before then.
3. Under **Settings > Media Management**, press **Add Root Folder** and pick your library's new path, here `/data/media/audiobooks`. Press **Set Default** on its row. It shows your books' folders under **Unmapped Folders** for now. Don't import them.
4. In **Library > Books**, clear any filter. If you have other root folders that stay as they are, use a custom filter where **Path** starts with the old root folder instead, or their books are pointed at the new one too. Press **Edit Books**, tick **Select All** and press **Edit**. Set **Root Folder** to the new one, press **Save**, then **Move Books**, and answer **No, I'll move files myself**. Books without files are listed with "no folder recorded". That's fine.
5. Point everything else that uses the old root folder at the new one: the **Root Folder** of your lists under **Settings > Import Lists**, and any **Root Folder** condition under **Settings > Tags > Auto Tagging**. Do this before step 6, which deletes conditions that still name the old root folder. Authors and series set to the old root folder follow your new default once it's removed. The exception is a series whose author uses another root folder you keep: its new books would go there, so change the series' **Root Folder** under **Edit** on its page first.
6. Back under **Settings > Media Management**, remove the old root folder. The dialog must say **0 books under this folder**. If it doesn't, cancel and repeat step 4. Choose **Remove from ABM only**.
7. Under **Settings > Download Clients**, add a **Remote Path Mapping** with the path your client uses as **Remote Path**, here `/downloads`, and the same folder in ABM as **Local Path**, here `/data/torrents`. If there already is a mapping for that path, edit it instead. You don't need one if the client has the folder at the same path as ABM. Blackhole has no mapping: change its folders in the client's settings.
8. If you use Audiobookshelf, pair its library folder with the new root folder under **Settings > Audiobookshelf**. Removing the old root folder removed its pairing.

If your recycle bin or Conversion Folder was inside one of the old volumes, change its path too.

## Gotchas

- A book already in the library is shown as such. To keep the copy you have, leave the row unticked, or answer **Delete these files, keep the library copy**, which deletes the scanned files.
- Delete in the bar removes the folders you ticked yourself on screen, with audio or without, after you type `delete`. It goes to the recycle bin if enabled and leaves other books in the same parent folder alone. A folder that can't be deleted is reported on its own row while the others still go. "Delete these files, keep the library copy" is decided at Add.
- An ASIN found in a description is a hint, not a match, unless the title also agrees.
- A match the files don't confirm, by their ASIN or by runtime plus series position or title, waits under **Needs a look** unticked, and **Select All** passes it by. See [Library Import](/en-au/library-import/#how-a-match-is-accepted).
- ABM writes a `metadata.json` and an `.nfo` for every book it imports, so Audiobookshelf sees ABM's details. The cover and the other files are set under **Settings > Metadata**. See [Sidecar files](/en-au/using/sidecars/).
