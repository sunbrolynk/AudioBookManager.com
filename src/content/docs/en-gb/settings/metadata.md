---
title: Metadata
description: Which sidecar files and audio tags ABM writes, and when.
---

**Settings > Metadata** decides what ABM writes into a book's folder and its files. How these files are used is on [Sidecar files](/en-gb/using/sidecars/).

![Settings, Metadata: the Source section with its status and connection, and Local Storage with its counts and Download a Copy](../../../../assets/docs/settings-metadata.jpg)

![Settings, Metadata on a phone: Source and Local Storage as rows](../../../../assets/docs/phone-settings-metadata.jpg)

## Source

The section opens with cards for **Source**, **Status** and **Connection**. **Metadata Source** is Built-in (the default), Hosted (libexdb.com) or Self-hosted, which takes a **Server URL**. **Test** makes a real request to the selected source without saving, **Status** says whether it is ready, and **Connection** shows the route lookups leave through and links to **Settings > Network**. Switching takes effect for every lookup at once. An install that used Hosted before shows Built-in until you pick Hosted again. See [Choosing a metadata source](/en-gb/metadata/choosing-a-source/).

## Metadata File Creation

| Setting | Default | Effect |
|---|---|---|
| Create on Book Add | off | Write files when a book is added as wanted |
| Create on Import | on | Write files when an audiobook is imported |
| Create on Refresh | off | Create or update files when metadata is refreshed |
| Overwrite Existing | off | Replace files already in the folder |

Under **Files to Create**, all on: **Cover image** (`cover.jpg`), **Book info** (an `.opf` named after the first audio file, compatible with Audiobookshelf), **Description** (`desc.txt`) and **Narrator** (`reader.txt`). **Create on Refresh** shows with **Show Advanced**.

## Audio file tag writing

Writes audio tags into the audio files themselves. Tag writing is on by default, so an import writes the tags unless you turn it off.

| Setting | Default |
|---|---|
| Write Audio Tags | on |
| Write Audio Tags on Import | on, once tag writing is on |
| Write Audio Tags on Refresh | off |
| Write Audio Tags to Hardlinked Files | off |

**Write Audio Tags to Hardlinked Files** shows once tag writing is on and covers an audio file hardlinked to your download client. Off, ABM writes no tags or cover into those files and leaves them as they are. On, ABM gives each one its own copy before writing, so the book uses its full size on disk a second time. See [Sidecar files](/en-gb/using/sidecars/#hardlinks).

Tag fields, all on by default: Title, Artist (Author), Album Artist (Author), Album (Title/Series), Genre, Year, Comment (Description), Narrator (Composer) and Cover Art.

Files split by chapter keep their chapter's name as the title when ABM tags them at the end of the split, whether they came from [Split Chapters](/en-gb/using/conversions/#split-chapters) or an [Audible download](/en-gb/audible/#adding-and-downloading). Any tag write after that gives every file the book's title, unless the **Title** field is off.

## Local Storage

**Enable Local Storage** is off by default and is there for every metadata source. Once it is on, ABM saves every book, author and series a lookup returns, taken from the answers it receives, into a file of its own. It shows the file's size, how many books, authors and series it holds, and when it was last backed up. The totals cover every region, with a breakdown by region when more than one region has data. A file that can't be opened is reported there and never stops lookups. How it is used is on [Your metadata, your control](/en-gb/metadata/control/#local-storage).

**Download a Copy** saves the library as a single SQLite file.

Turning it off opens a **Turn Off Local Storage** dialog with three optional checkboxes:

- **Export to backup targets first.** Sends the library to your export targets.
- **Download a copy first.** Saves the library as a SQLite file.
- **Delete Local Storage.** Deleted Local Storage can't be recovered unless you made a copy.

With none ticked, **Turn Off** keeps the local data, and it is used again the next time you turn Local Storage on. Ticking Delete changes the button to **Turn Off and Delete** and asks you to type `delete` before it works.

If the export or the download fails, nothing is turned off or deleted and Local Storage stays on.

## Storage Backups

Shown while Local Storage is on. These backups are separate from the ABM backups under [Backups](/en-gb/system/backups/).

| Setting | Default | Effect |
|---|---|---|
| Backup Folder | blank | Where they are kept. Blank uses the default folder inside the backup folder, and so does a saved folder that can't be created, with a warning in the log. The same folders are refused as for the [ABM backup folder](/en-gb/settings/general/#backups) |
| Automatic Backups, schedule | off, daily | Work like the schedule under [General](/en-gb/settings/general/#backups) |
| Backup Retention | 28 days | Age at which automatic backups are removed. 0 keeps them forever. Manual backups are kept |
| Auto-Export on Backup | on | Send each backup to the export targets after it is made |
| Export Targets | none picked | Pick the saved targets to use. With none picked, every target marked **Auto** is used. Saving with a target picked that wasn't before asks for your current password |

The targets are the ones saved under General > Backups. If every target you picked is deleted, the export turns off instead of going to all of them.

**Backup Now** runs one straight away. The list shows each backup with **Download**, **Export**, **Restore** and **Delete**. **Restore from a file** takes a backup you uploaded. Delete always asks you to confirm. Restore asks for your account password when one is set. A restore that fails leaves the current library as it was. If a backup is already gone, or an export can't reach its target, the action reports the reason instead of failing quietly, and nothing else is touched.

The Tasks page shows the job as **Local Storage Backup**. An ABM backup carries the Local Storage switch and its backup schedule, not the stored lookups, so restoring one turns Local Storage back on without bringing the library back.

## Gotchas

- Tag writing changes the audio files, and Audiobookshelf sees them as modified. A file that already has every tag and the cover is left as it is, so Audiobookshelf sees no change, and it still counts as written.
- M4B, M4A, MP4, MP3, FLAC, OGG and Opus files take tags and a cover. A bare AAC or a WMA file can't, so **Write Audio Tags** and **Embed Cover** leave it as it is and say so, instead of failing it.
- If metadata or a cover cannot be fetched during tag writing, the call returns warnings instead of failing.
- When a cover could not be embedded because the connection refused it, the book page and the edit dialog show a warning instead of plain success.
- The **Write Audio Tags** action follows the **Cover Art** tag field, and so do the tag writes ABM does on its own. In the Edit dialog and the series or author edit, the cover goes into the audio files only when **Embed cover** is ticked. **Write All** always embeds it, in the same pass as the tags, and a book with no cover gets the warning "No cover available to embed".
