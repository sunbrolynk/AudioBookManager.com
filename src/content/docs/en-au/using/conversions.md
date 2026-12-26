---
title: Conversions
description: Convert, merge, split and add chapters to audio files, with a queue you can pause.
---

**Library > Conversions** runs ffmpeg jobs on your library. There are four kinds of job.

![The Conversions page: pick books, then convert, merge, split or add chapters](../../../../assets/docs/conversions.jpg)

| Job | What it does |
|---|---|
| Convert Format | Re-encodes to M4B, MP3, M4A, FLAC or Opus |
| Merge Parts | Combines several files into one, with chapters |
| Split Chapters | Splits one file into a file per chapter. Each part runs from its chapter's start to the next chapter's start, the first from the very beginning and the last to the very end, so no audio is left out. A file whose chapter starts don't rise in order fails with "Can't split: the chapter starts don't rise in order" |
| Ensure Chapters | Adds or fixes chapter markers without re-encoding |

Defaults for every job come from [Conversion settings](/en-au/settings/conversions/). Each job can override them.

When you merge books into M4A or M4B at a bitrate and at least two files go in from each picked book, all of them AAC audio, the parts are copied instead of re-encoded, and on the desktop page the Options panel shows an **Auto-optimized** notice. ALAC files are encoded to AAC at the bitrate you pick, and with **Copy (no re-encode)**, files that can't be copied into the format you picked (MP3s into an M4B, say, or files in different codecs) are re-encoded at the **Default Bitrate**, or 128 kbps when that is Copy too.

## The queue

Jobs wait in a queue and run up to **Concurrent Conversions** at a time (2 by default). Finished jobs move to History, which you can clear.

Output is written to a private work folder and placed in the library only when finished. Each file goes in under a temporary name and is renamed into place, so a half-written book never shows up. A free-space check runs before a job starts and again before placement. Source files are never overwritten, except by Ensure Chapters (see below).

Converting a file to the format it is already in is refused, because it would overwrite the original. The same goes for the format it will be after queued work.

## Split Chapters

Each file's title tag is its chapter's name. When Libex lists as many chapters for the book as the file has, its names are used, matched in order; otherwise the names come from the original file. The tags ABM writes at the end of the job leave that title alone (see [Audio file tag writing](/en-au/settings/metadata/#audio-file-tag-writing)). The files are named after the original's title tag, or its file name when it has none, and the chapter number, such as `Title - Chapter 01.m4b`, until you rename them.

With Embed Cover Art on, each MP3, M4B, M4A or FLAC file gets the book's cover, or the front cover inside the original when the book has none. With it off, each file keeps the original's own. When ABM writes tags at the end of the job with the Cover Art tag field on, as it does by default, every file it can tag then gets the book's cover at full size, if the book has one. To keep the split's covers, turn off Cover Art under Tag Fields in [Metadata settings](/en-au/settings/metadata/).

A split never leaves a file with no audio in it. A chapter that starts at or after the end of the audio fails the job with an error naming it, such as "Can't split: chapter 4 starts at 30.200s, at or after the end of the audio at 30.000s". The length of an MP3 or a bare AAC file is only an estimate, so for those the job fails once a file comes out empty, and the error names the chapter and says "no readable audio was written". Either way nothing is placed in the library, and the original file and the book's records stay as they were.

## Ensure Chapters

Ensure Chapters writes new chapters into the book's own files. Each file is rewritten to a temporary copy, checked, then swapped in, and the original stays if the check fails. It follows the same file rules as writing audio tags: a file hardlinked to a seeding download is skipped unless **Write Audio Tags to Hardlinked Files** is on in [Metadata settings](/en-au/settings/metadata/), and symlinks and read-only files are always skipped. The job fails only when every file is skipped. On a multi-file book, pause, cancel and shutdown stop it between files. However it ends, the book's file lengths and sizes are measured again. It shows as "Chapters updated" in the Notification Center, the Activity Log and the book's History. Writing Libex's chapters into a book's files works the same way; see [Chapters](/en-au/using/chapters/).

## After a conversion

ABM refreshes the book's file records, size and quality, so a converted book shows its new quality. If **Delete Original** is on, the old files go to the `conversions` folder of the [recycle bin](/en-au/settings/media-management/#recycle-bin) when recycling is on, and are deleted for good when it is off. Deleting the book deletes those binned originals too.

If placing the result fails (the library folder is full, say), the job fails and the finished output is kept in its work folder. The error names the folder. **Retry** starts the job over and discards that kept output, so it asks first. **Clear history** keeps jobs that still hold unplaced output.

A conversion that finishes while a library scan is reading that book waits for the scan to move on. If the scan holds the book for more than 10 minutes, the job fails with "Book N is being scanned; gave up waiting…". Nothing in the library changes and the original files stay as they were. The finished output is kept in the job's work folder and the error names the path. Retry the job afterwards.

While a conversion places its output, and again while it removes the originals and updates the book's file records, it locks the book's files, so nothing else can rename, delete, tag or import over them at the same moment. Organize, bulk edits, Library Import, Manual Import and Audible downloads wait up to 10 minutes for them. A rename, delete or tag write from a book's page waits up to 30 seconds, then leaves the files alone and says they're busy, so try it again shortly. A finished download is imported on a later check. The files aren't locked while FFmpeg runs, so a long conversion doesn't hold up a rename. If another task keeps the files for more than 10 minutes, the job fails with "Another task kept writing the files of '…' past the wait". When that happens before placing, nothing is placed, the finished output is kept in the job's work folder and the error names the folder. When it happens at the end, the converted output is already in the library, the original files and the book's records are left as they were, and the error names where the converted output is.

## Restart, cancel and duplicates

A book never has two conversions running at once. If a book already has one queued, running or paused, a new conversion for it waits its turn instead of being refused, and runs on the files the earlier one produces. The queue shows "Waiting for the earlier conversion of this book" on it. The preview shows each book as it will be once the queued conversions finish, with a note like "After the queued convert to MP3".

An identical request (same operation and target format) is refused with "A conversion for this book is already queued or running" (HTTP 409). A bulk request skips that book and lists the reason. Three other cases are refused with HTTP 400: merging a book that is already a single file, converting to the format the book will already be after the queued work, and picking files a queued job will replace (pick them after it finishes). If you pick only some of a book's files, only those are converted. If a job can't be handed to the queue, it is marked failed with "The conversion could not be queued" instead of sitting there waiting.

Cancelling a conversion's task on the Tasks page releases that book's queue, so the jobs waiting behind it carry on. Stopping a running conversion's task there cancels its job straight away, without finishing the book it is converting.

**Cancel** stops a waiting, running or paused job. **Restart** starts a job over from scratch as a new job with the same settings. It works on a waiting, running, paused or cancelled job, from its row on the Conversions page or the phone sheet, and it asks first because the old job is cancelled and its unfinished output is discarded. The old job stays in History. A failed job has **Retry**, and a finished one can't be restarted. After you start a conversion from a book, each of its jobs has Pause, Resume and Cancel on the Conversions page.

## Pause and resume

There are three ways to pause, and none of them cancels anything:

- **Pause** on one running job suspends its ffmpeg processes where they are. Resume continues from the same point.
- **Pause** on a job that is still waiting holds it in the queue, so the next job starts instead. Resume puts it back in its original place in line.
- **Pause queue** (top of the queue, or the top bar on a phone) stops new jobs from starting and suspends every running job.

A job you paused yourself stays paused when the queue resumes, and across a restart. A job running when ABM stops comes back as paused and does not start by itself. Resume continues from the last finished part for merges, splits and multi-file converts. A split starts over instead, and says so, if the cover its parts get, or the settings they are cut, encoded or named by, changed since the pause, or if an ABM update changed how it cuts them. A single-file convert starts that file again.

The 6 hour run limit counts only unpaused time. If the saved queue state cannot be read at start-up, the queue starts paused and says so. Press Resume queue to rewrite it.

If you know Sonarr: there is nothing like this in the arrs. Think of it as a small encoder queue that happens to live inside the manager.

## Gotchas

- Concurrent Conversions times Threads Per Job should not exceed your CPU core count. On Auto, ABM splits the spare cores across the jobs running at once for you.
- A converted file has a new size and modified time, so Audiobookshelf will rescan it.
- Converting a file hardlinked to a seeding torrent creates a new file. The seeding copy keeps the old bytes. Ensure Chapters skips such a file instead, unless hardlinked tag writes are on.
