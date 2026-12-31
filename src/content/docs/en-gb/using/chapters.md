---
title: Chapters
description: Compare a book's embedded chapters with Libex and fix them.
---

![A book's Libex chapters beside its embedded ones, each marked Matches, Differs, Missing or Extra](../../../../assets/docs/book-chapters.jpg)

A book's detail page shows the chapters Libex has next to the chapters actually embedded in your files. Libex is the reference. The question the view answers is whether your files carry what Libex says they should.

## Reading the comparison

Each Libex chapter gets a badge, an icon plus a word:

- **Matches**: an embedded chapter starts within 2 seconds and the title is the same ignoring case, accents, spaces and punctuation. "Chapter 1" and "Chapter One" are different titles.
- **Differs**: the title differs, or the same title starts more than 2 seconds but no more than 30 seconds away.
- **Missing**: nothing embedded pairs with it.
- **Extra**: an embedded chapter that no Libex chapter pairs with.

For a chapter that differs, the badge gives the reason when you point at it: the embedded title, or how many seconds off the embedded start is. On a phone that reason sits under the chapter, and a **Libex** / **Embedded** switch picks which list you see; the embedded list is grouped by file, with extra chapters marked.

Multi-file books are laid end to end on one timeline, in [listening order](/en-gb/settings/media-management/#listening-order), the same order **Merge Parts** joins them in. A chapter that continues across a file as "(cont.)" reads back as one chapter. If Libex cannot be reached, you see the embedded list and a line saying why. It never errors the page.

## Wrong edition

Libex timings fit only the edition they describe. If your audio length differs from Libex's by more than 15 seconds or 0.5 percent, whichever is larger, a warning gives both lengths and both **Update embedded chapters** and **Create .cue** are blocked. There is no override.

## Update embedded chapters

Replaces the chapters in every audio file with Libex's, after you confirm. It runs as a chapter job in the [conversion queue](/en-gb/using/conversions/), without re-encoding. If the book already has another conversion queued or running, the update waits behind it. A second Update for the same book is refused while the first is still queued or running. When it finishes it shows as "Chapters updated" in the Notification Center, the Activity Log and the book's History.

- Each file is rewritten to a temporary file, checked, then swapped in. The check requires that it is readable, holds exactly the same audio, is in the same codec, has all of its audio tracks, pictures and video tracks, and carries exactly the number of chapters asked for. If the check fails, or the original can't be read to its end, the original stays. FLAC, AAC and WAV files can't be given new chapters, and neither can OGG files unless they hold Opus audio. Such a file stays as it was, and the job fails with the reason.
- It follows the same file rules as writing audio tags. A hardlinked file, such as one shared with a seeding download, is skipped unless **Write Audio Tags to Hardlinked Files** is on in [Metadata settings](/en-gb/settings/metadata/). Symlinks and read-only files are always skipped. Skipped files are named in the job's events, and the job fails when no file could be written.
- The edition is checked again just before writing. If it no longer matches, nothing is written.
- If a job stops partway, files already rewritten stay rewritten. The error says "N of M files already updated". Run Update again after fixing the cause. Pause and shutdown stop it between files, the same as cancel.
- Unavailable, with the reason shown: the chapters already match, no ASIN or no Libex chapters, Libex gives no running time, wrong edition, an unreadable file, every file refused by the file rules, or conversions turned off in [Conversion settings](/en-gb/settings/conversions/).

## Create .cue

Writes a cue sheet from the Libex chapters into the book folder, named after the first audio file, or after the book when it has no audio. It overwrites an existing file of that name. It is in the book page's **Write files** menu, in the phone's **Write to folder and files** sheet, and in the edit dialog's **Write files** list for one book, a series or an author. **Write All** includes it everywhere it appears, and so does the series and author bulk edit. A book whose chapters can't be written (wrong edition, no Libex chapters) is skipped with the reason. Deleting a book that shares its folder with others removes only that book's own `.cue`. See [Sidecar files](/en-gb/using/sidecars/).

## Gotchas

- An MP3 or `.aac` file that doesn't record its length is measured when ABM reads the chapters, which can take a while the first time for a long book. ABM remembers the result until the file changes or ABM restarts. If a file can't be measured, its length is an estimate, and a correct edition can look like the wrong one.
- A rewritten file looks changed to Audiobookshelf and is rescanned.

## The default chapter behaviour for conversions

Separate from the above: **Settings > Conversions > Chapter Handling** decides what a conversion does with chapters. See [Conversion settings](/en-gb/settings/conversions/).
