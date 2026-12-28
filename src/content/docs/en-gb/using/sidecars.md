---
title: Sidecar files
description: The metadata.json, NFO, cover, OPF, description, narrator and cue files ABM writes beside a book.
---

A sidecar is a small file beside the audio. Audiobookshelf and other players read them. ABM writes these:

| File | Contents | Setting |
|---|---|---|
| `metadata.json` | Audiobookshelf's own metadata file, plus an `abm` block that marks it as ABM's. Audiobookshelf reads it before anything else. It lists the book's translators next to its authors and narrators. A name or series the book has twice is written once. It says whether the book is explicit and whether it is abridged; a flag ABM does not know is left out, so Audiobookshelf keeps its own value. A detail ABM has no value for, such as a subtitle or publisher, is written empty, so Audiobookshelf clears its own. The published year is written only when it is four digits. It carries no tags, so tags you set in Audiobookshelf stay | None, always written |
| `<audio file name>.nfo` | The title, author, narrator and series lines Audiobookshelf reads. Named after the book's first audio file, or after the book when it has no audio. ABM always overwrites it | None, always written |
| `cover.jpg` | The book's cover. Not written when the folder already has a `cover.*` | Cover image |
| `.opf` | Metadata in OPF form, with translators marked as translators. Named after the book's first audio file (for example `Dune.opf`), or after the book when it has no audio | Book info |
| `desc.txt` | The description as plain text, without HTML. Skipped when there is none | Description |
| `reader.txt` | The narrators. Skipped when there are none | Narrator |
| `<audio file name>.cue` | A cue sheet of Libex's chapters, named like the `.opf`. Written only when you ask for it, and skipped with the reason when the audio is not Libex's edition or Libex has no chapters. See [Chapters](/en-gb/using/chapters/#create-cue) | None, written on request |

Every description ABM writes, in `desc.txt`, `metadata.json`, the `.opf` and `.nfo`, the audio tags and what it sends to Audiobookshelf, is plain text. Only real HTML tags are removed, so text in angle brackets such as `Book 1 <of 3>` is kept.

Together with the folder layout, these are the files Audiobookshelf reads for a book's details, so it sees the same book ABM does.

## When they are written

`metadata.json` and the `.nfo` are written every time a book is added, imported or refreshed, whatever the settings say. That covers a finished download, an upgrade, a manual import, Library Import and a finished conversion. The `.opf` and `.nfo` leave out genres so a cleared genre stays cleared; genres are in `metadata.json` only. Books already in the library get these files on their next import or refresh. Once you have [taken over](/en-gb/settings/audiobookshelf/#take-over) an Audiobookshelf server, ABM also checks linked books' `metadata.json` every night and [puts it back](/en-gb/settings/audiobookshelf/#putting-metadatajson-back) when it is missing or changed.

`cover.jpg`, the `.opf`, `desc.txt` and `reader.txt` each have a setting under **Settings > Metadata > Files to Create**, all on by default. They are written only when the matching trigger is on as well: **Create on Book Add** (off), **Create on Import** (on, which covers downloads, Library Import and Audible downloads) and **Create on Refresh** (off). **Overwrite Existing** is off, so a file that is already there stays. Nothing is written until the book's folder exists.

The edit dialog's **Write files** list writes any of these files, plus the audio tags and the cover embed, for one book or a selection of series and authors. **Write All** at the top of the list ticks every item. A book's detail page can also write one at a time from its **Write files** menu, and on a phone they are in the **Write to folder and files** sheet. If a book has nothing to put in a file (no description, no narrator, no cover), ABM says there is nothing to write and moves on instead of showing an error. See [Metadata settings](/en-gb/settings/metadata/).

If writing a sidecar, an audio tag or auto-tagging fails after an import, the book is still imported and the failure is shown with its reason as a warning. It appears on the task log, in the book's History as "post import failed", and in the Activity Log. When a book is added, a failed step shows in the book's History as "post add failed", labelled "metadata:" or "auto-tagging:". After a refresh the failure goes on the refresh's run log instead. The rows in a book's History are on **Activity > History** too, under **Failed**.

## The cover is special

A cover you chose yourself is locked. See [The cover lock](/en-gb/metadata/cover-lock/).

When ABM puts a book's cover into the audio files, or [uploads it to Audiobookshelf](/en-gb/settings/audiobookshelf/#covers), it takes the cover you chose, else the image in the book's folder, else the automatic one. An image in the folder that is a symlink is ignored, so put a real image file there.

## On import

Importing also brings across a book's existing non-audio files, governed by **Media Management > Importing**. When the source has an `.opf`, a description or a narrator file, ABM takes at most one of each. The `.opf` is named after the audio, the description becomes `desc.txt` and the narrator file becomes `reader.txt`. A destination that already exists is left alone, and a new cover is never written over an existing `cover.*`.

## Hardlinks

A hardlinked import keeps the original untouched. When ABM writes any of these files it writes a new file instead of editing in place, so the source you imported from keeps its content.

Audio tags and an embedded cover go inside the audio file, so a hardlinked audio file is left untagged by default and the write says so. Turn on **Write Audio Tags to Hardlinked Files** in [Metadata settings](/en-gb/settings/metadata/) to tag them anyway: ABM then gives the file its own copy first, so the seeding download keeps its bytes and the book takes its full size on disk a second time. An audio file that another book in ABM also points at is never tagged, so one book's tags don't overwrite the other's.

## Gotchas

- Besides these, **Backup Original Metadata** in [Conversion settings](/en-gb/settings/conversions/) writes a JSON file to a `.metadata_backup` folder before a conversion. It is a record for you, not something a player reads.
- A release `.nfo` is not imported unless you choose it, because ABM writes its own and Audiobookshelf reads one per book.
- A `metadata.json` is handled by ABM when it carries ABM's own block. Another tool's `metadata.json` follows the **Book info files** setting under **Media Management > Importing**.
- In a folder shared by several books, only files named after this book's audio belong to it.
- A new sidecar or saved cover gets the permissions your system's umask allows, as any new file would. A file ABM replaces keeps the permissions it had.
- Deleting a book's files removes its whole folder when nothing else needs it. When the folder holds another book's files or folder, only the deleted book's own files and ABM's `.opf`, `.nfo`, `desc.txt`, `reader.txt` and `metadata.json` go. The same goes for a folder that is, or holds, a root folder, the recycle bin, a backup folder or ABM's own data, and that folder always stays. When the book's folder is a link, only the book's own files go, and the folder the link leads to keeps everything else.
