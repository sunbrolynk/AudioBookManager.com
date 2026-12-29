---
title: Metadata
description: Where ABM looks books up, the Local Storage record and its backups, and the sidecar files and audio tags ABM writes.
---

**Settings > Metadata** decides where ABM looks books up, whether it keeps its own copy of every lookup, and what it writes into a book's folder and its files. How these files are used is on [Sidecar files](/en-au/using/sidecars/).

![Settings, Metadata: the Source section with its status and connection, and Local Storage with its counts and Download a Copy](../../../../assets/docs/settings-metadata.jpg)

![Settings, Metadata on a phone: Source and Local Storage as rows](../../../../assets/docs/phone-settings-metadata.jpg)

## Source

The section opens with cards for **Source**, **Status** and **Connection**. **Metadata Source** is Built-in (the default), Hosted (libexdb.com) or Self-hosted, which takes a **Server URL**. **Test** makes a real request to the selected source without saving. **Status** says whether it is ready, or shows Unsaved when you have picked a source but not saved yet. **Connection** shows the route lookups leave through (Server for Hosted and Self-hosted) and links to **Settings > Network**. **Public IP** has a **Check** button that shows the address your lookups leave from. On a phone these are rows, like the Settings menu, with the source picked from a list. Switching takes effect for every lookup at once. See [Choosing a metadata source](/en-au/metadata/choosing-a-source/).

## Local Storage

**Enable Local Storage** is off by default and is there for every metadata source. Once it is on, ABM saves every book, author and series a lookup returns, taken from the answers it receives, into a file of its own. It shows cards for **Books**, **Chapters** (books with chapters), **Authors**, **Series** and **Size**, and when it was last backed up. On a phone the counts sit in one **Stored lookups** row, and a count that can't be read shows a dash instead of 0. The totals cover every region, and the regions that hold data are named under them. A file that can't be opened is reported there and never stops lookups. How it is used is on [Your metadata, your control](/en-au/metadata/control/#local-storage).

Turning it on starts keeping lookups once you save. **Download a Copy** saves Local Storage as a single SQLite file. It works once something is stored and the file can be read.

Turning it off opens a **Turn Off Local Storage** dialog with three optional checkboxes:

- **Export to backup targets first.** Sends Local Storage to your export targets. If a damaged target may have been missed, the export fails, even with **Auto-Export on Backup** off.
- **Download a copy first.** Saves Local Storage as a SQLite file.
- **Delete Local Storage.** Deleted Local Storage can't be recovered unless you made a copy.

With none ticked, **Turn Off** keeps the local data, and it is used again the next time you turn Local Storage on. Ticking Delete changes the button to **Turn Off and Delete** and asks you to type `delete` before it works.

If the export or the download fails, nothing is turned off or deleted and Local Storage stays on.

## Storage Backups

Shown while Local Storage is on. These backups are separate from the ABM backups under [Backups](/en-au/system/backups/).

| Setting | Default | Effect |
|---|---|---|
| Backup Folder | blank | Where they are kept. Blank uses the default folder inside the backup folder, and so does a saved folder that can't be created, with a warning in the log. The same folders are refused as for the [ABM backup folder](/en-au/settings/general/#backups), and a blank field is checked where it falls back to |
| Automatic Backups, schedule | off, daily | Work like the schedule under [General](/en-au/settings/general/#backups) |
| Backup Retention | 28 days | Age at which automatic backups are removed. 0 keeps them forever. Manual backups are kept |
| Auto-Export on Backup | on | Send each backup to the export targets after it is made |
| Export Targets | none picked | Pick the saved targets to use. With none picked, every target marked **Auto** is used. Saving with a target picked that wasn't before asks for your current password |

The targets are the ones saved under General > Backups. If every target you picked is deleted, the export turns off instead of going to all of them. If your saved picks can't be read, only the ones ABM can still read are used. With none left, nothing is sent.

**Backup Now** runs one straight away while Local Storage can be read. The list shows each backup with **Download**, **Export**, **Restore** and **Delete**. **Restore**, beside **Backup Now**, takes a backup file you upload. Delete always asks you to confirm. Restore asks for your account password when one is set. A restore that fails leaves the current Local Storage as it was. If a backup is already gone, or an export can't reach its target, the action reports the reason instead of failing quietly, and nothing else is touched. If the backup folder can't be read, the page still opens and shows the last backup as never.

If the saved Storage Backups settings can't be read, this section says so and shows the defaults. No Local Storage backup is made until you save, and ABM removes no folder in that time either. Saving replaces them, even when you change nothing, so set the backup folder and schedule you want and pick your export targets again. If you've changed something else on the page, the first save covers just that, so save again for these. If you pick export targets, the [General backup settings](/en-au/settings/general/#backups) have to be readable for this save, so repair those first if they're damaged too.

The same notice appears when only the picked targets or **Auto-Export on Backup** can't be read. Backups are still made, but they don't go to every target you picked. With none of the picks readable, **Auto-Export on Backup** is shown as off. Check the picks before you turn it back on, because with none picked it uses every **Auto** target. An Auto-Export on Backup that can't be read is shown as off, so turn it back on too.

If only the saved **Backup Retention** can't be read, or is below 0, backups are still made but no old backup is removed, and the backup's result says so. The same notice appears, and the field shows 28 days. Check it before you save.

The Tasks page shows the job as **Local Storage Backup**. An ABM backup carries the Local Storage switch and its backup schedule, not the stored lookups, so restoring one turns Local Storage back on without bringing the lookups back.

## Files

Sidecar files and audio tags.

### Metadata File Creation

| Setting | Default | Effect |
|---|---|---|
| Create on Book Add | off | Write files when a book is added as wanted |
| Create on Import | on | Write files when an audiobook is imported |
| Create on Refresh | off | Create or update files when metadata is refreshed |
| Overwrite Existing | off | Replace files already in the folder |

Under **Files to Create**, all on by default: **Cover image** (`cover.jpg`), **Book info** (an `.opf` named after the first audio file, compatible with Audiobookshelf), **Description** (`desc.txt`) and **Narrator** (`reader.txt`). `metadata.json` and an `.nfo` are always written and have no setting; they show on the page as always-written rows. **Create on Refresh** and **Write Audio Tags on Refresh** show with **Show Advanced**.

### Audio File Tag Writing

Writes audio tags into the audio files themselves. Tag writing is on by default, so an import writes the tags unless you turn it off. If ABM can't read **Write Audio Tags**, **Write Audio Tags on Import** or one of the **Tag Fields**, it writes no tags until these settings are saved again.

| Setting | Default |
|---|---|
| Write Audio Tags | on |
| Write Audio Tags on Import | on, once tag writing is on |
| Write Audio Tags on Refresh | off |
| Write Audio Tags to Hardlinked Files | off |

**Write Audio Tags to Hardlinked Files** shows once tag writing is on and covers an audio file hardlinked to your download client. Off, ABM writes no tags or cover into those files and leaves them as they are. On, ABM gives each one its own copy before writing, so the book uses its full size on disk a second time. See [Sidecar files](/en-au/using/sidecars/#hardlinks).

The **Tag Fields** show once **Write Audio Tags** is on, all on by default: Title, Artist (Author), Album Artist (Author), Album (Title/Series), Genre, Year, Comment (Description), Narrator (Composer) and Cover Art.

Track numbers have no setting of their own. A book whose files have none is numbered in [listening order](/en-au/settings/media-management/#listening-order) the next time ABM writes its tags. When some files already have track or disc numbers, ABM numbers them all again only if a number is missing, repeated or out of order, and the names, the disc folders or the tags of every file make the order certain. It counts from 1, or from 0 when the opening is tagged track 0, on each disc when the disc numbers follow the order, otherwise through the whole book with the disc numbers removed. When the order isn't certain, the numbers already there stay, and a file without one gets a number only if all the others already match their places. When a file is missing, can't be read, or is a bare AAC or WMA file, no number is changed or added unless the order is certain and the numbers already there go against it. The other tags are still written.

Files split by chapter keep their chapter's name as the title when ABM tags them at the end of the split, whether they came from [Split Chapters](/en-au/using/conversions/#split-chapters) or an [Audible download](/en-au/audible/#adding-and-downloading). A split that makes only one file gets the book's title. Any tag write after that gives every file the book's title, unless the **Title** field is off.

## Gotchas

- Tag writing changes the audio files, and Audiobookshelf sees them as modified. A file that already has every tag and the cover is left as it is, so Audiobookshelf sees no change, and it still counts as written.
- M4B, M4A, MP4, MP3, FLAC, OGG and Opus files take tags and a cover. A bare AAC or a WMA file can't, so **Write Audio Tags** and **Embed Cover** leave it as it is and say so, instead of failing it.
- If metadata or a cover cannot be fetched during tag writing, the call returns warnings instead of failing.
- When a cover could not be embedded because the connection refused it, the book page and the edit dialog show a warning instead of plain success.
- The **Write Audio Tags** action follows the **Cover Art** tag field, and so do the tag writes ABM does on its own. In the Edit dialog and the series or author edit, the cover goes into the audio files only when **Embed cover** is ticked. **Write All** always embeds it, in the same pass as the tags, and a book with no cover gets the warning "No cover available to embed". When the book has a cover that could not be loaded, the warning gives the reason instead.
