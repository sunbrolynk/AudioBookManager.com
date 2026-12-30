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

Defaults for every job come from [Conversion settings](/en-gb/settings/conversions/). Each job can override them.

When you merge books into M4A or M4B at a bitrate and at least two files go in from each picked book, all of them AAC audio, the files made the same way are joined without re-encoding, and on the desktop page the Options panel shows an **Auto-optimized** notice. ALAC files are encoded to AAC at the bitrate you pick. [Where the new files go](#where-the-new-files-go) says when a merge with **Copy (no re-encode)** encodes files anyway.

## The queue

Jobs wait in a queue and run up to **Concurrent Conversions** at a time (2 by default). Finished jobs move to History, which you can clear.

Output is written to a private work folder and placed in the library only when finished. Each file goes in under a temporary name and is renamed into place, so a half-written book never shows up. If ABM stops while it places them, it removes its own leftover copies at the next start. A free-space check runs before a new job starts and again before placement. Source files are never overwritten, except by Ensure Chapters (see below).

## Where the new files go

- **Convert Format** puts each new file beside the one it was made from, with the same name and the new extension. A book kept in disc folders keeps them.
- **Merge Parts** makes one file in the book's folder, named from the Standard Book format in [Book Naming](/en-gb/settings/media-management/#book-naming). With **Rename Books** off, it takes the first file's name.
- **Split Chapters** puts the parts beside the file they were cut from and names them after its title tag, or its file name when it has none, such as `Title - Chapter 01.m4b`. When you split one file of a book that has several, the parts always go by that file's name, because the files of one book usually share a title. The preview reads the number of parts and their names from the file itself. A file without chapters can't be split, so the preview says so and no job is made for it, unless **Silence Detection** is on: then the number isn't known until the job runs. A book with several files is refused the same way, unless you pick just one of them. A FLAC merged by ABM 0.37.0 or earlier can't be split with Silence Detection. Convert it to MP3 first.

Merge Parts joins the files in [listening order](/en-gb/settings/media-management/#listening-order), and the preview lists them in that order.

Merge Parts joins the files without encoding them again in two cases: when you pick **Copy** and the new format can hold them, and when they are all AAC and go to M4B or M4A, whatever bitrate you pick. A merge to FLAC is always encoded, which loses no quality.

Merging or converting a book of several files takes chapter names from Libex only when Libex lists one chapter for each file. Otherwise a merge names the chapters it makes up with the [Chapter Naming Format](/en-gb/settings/conversions/#chapter-handling).

The files also have to be made the same way. When they differ in codec, sample rate, channels, audio profile or bit depth, or come from different programs, ABM encodes them alike before it joins them, even when Copy is picked. It uses the highest sample rate and channel count among them that the new format takes. A sample rate or channel count set in [Conversion settings](/en-gb/settings/conversions/#audio-quality-defaults) wins, except where Copy keeps lossless files lossless. With Copy, Opus files in mono that follow one in stereo count as matching.

The conversion's log says why the files were encoded and to what, also when the merge fails. With Copy, it depends on what keeps them from being joined as they are:

- **They differ, but the new format can hold them all.** FLAC files merged to FLAC and ALAC files merged to M4B or M4A stay lossless, at the highest sample rate, channel count and bit depth among them, up to 24 bit, whatever Conversion settings say. Other files are encoded at the highest bitrate among them, up to what the new format takes and never less than your default bitrate. ALAC files mixed in with AAC ones don't count toward that bitrate.
- **The new format can't hold them**, such as MP3 files merged to M4B. They are encoded at your default bitrate, with the codec options from Conversion settings.

If your default bitrate is itself Copy, 128 kbps stands in for it.

After a merge, ABM compares the length of the new file with that of its original files together. If they differ by more than a merge normally adds or takes away, the merge still finishes, and a warning appears in the [Activity Log](/en-gb/system/activity-log/) and in the conversion's log. **Delete Original** then keeps the original files. Play the new file to check that nothing is missing. When the originals aren't all AAC or ALAC, a new file that is too long is only noted in the conversion's log. Files that don't record their length, such as `.aac` files and some MP3s, are read first to measure them, so a merge of them takes longer. If one can't be measured, all the files are encoded, even if they could have been joined without encoding, and the conversion's log says that its length was not compared. If the new file's length can't be told, the log says that it was not checked.

A new file never replaces one that's already there. If another file has the name a new one would get, such as a `Book.m4b` beside the `Book.mp3` you're converting, the preview marks the book as skipped with "Book.m4b already exists in the … folder; move or rename it first", and no job starts for it. A merged file that would get the name of one of its own parts is skipped too, and so are two files that would both end up with one name. ABM checks the names again when the job starts and when it places the files, and the job fails if one has been taken. A job you resumed that finds a name taken as it starts goes back to paused with the reason instead, and keeps its finished parts. Move or rename the other file, then resume it. When the book has other conversions queued, the preview can't tell which names will be free, so the first check is when the job starts.

Converting a file to the format it is already in is refused, with "Book.mp3 is already in MP3 format". The same goes for the format it will be after queued work.

## Split Chapters

Each file's title tag is its chapter's name. When Libex lists as many chapters for the book as the file has, its names are used, matched in order; otherwise the names come from the original file. The tags ABM writes at the end of the job leave that title alone (see [Audio file tag writing](/en-gb/settings/metadata/#audio-file-tag-writing)). A split that makes only one file gets the book's title instead. [Where the new files go](#where-the-new-files-go) says where the files are put and how they are named.

With Embed Cover Art on, each MP3, M4B, M4A, FLAC or Opus file gets the book's cover, or the front cover inside the original when the book has none. With it off, each file keeps the original's own. When ABM writes tags at the end of the job with the Cover Art tag field on, as it does by default, every file it can tag then gets the book's cover at full size, if the book has one. To keep the split's covers, turn off Cover Art under Tag Fields in [Metadata settings](/en-gb/settings/metadata/).

A split never leaves a file with no audio in it. A chapter that starts at or after the end of the audio fails the job with an error naming it, such as "Can't split: chapter 4 starts at 30.200s, at or after the end of the audio at 30.000s". The length of an MP3 or a bare AAC file is only an estimate, so for those the job fails once a file comes out empty, and the error names the chapter and says "no readable audio was written". Either way nothing is placed in the library, and the original file and the book's records stay as they were.

## Ensure Chapters

Ensure Chapters writes new chapters into the book's own files. Each file is rewritten to a temporary copy, checked, then swapped in. The original stays if the check fails, which includes a copy that doesn't hold exactly the same audio, a copy with fewer audio tracks, pictures or video tracks, or an original that can't be read to its end. Every audio track, picture and video track in the file stays. It follows the same file rules as writing audio tags: a file hardlinked to a seeding download is skipped unless **Write Audio Tags to Hardlinked Files** is on in [Metadata settings](/en-gb/settings/metadata/), and symlinks and read-only files are always skipped. Skipped files fail the job only when every file is skipped. FLAC, AAC and WAV files can't be given new chapters, and neither can OGG files unless they hold Opus audio. The job fails for such a file with the reason, and the file stays as it was. On a multi-file book, pause, cancel and shutdown stop it between files. However it ends, the book's file lengths and sizes are measured again. When a one-file book has no chapters, Libex has none for it and [Silence Detection](/en-gb/settings/conversions/#chapter-handling) is off or fails, the file gets a chapter every 5 minutes. The last one runs to the end of the file and holds what is left. When Libex does have chapters, the last one also runs to the end of the audio, and any that would start after it are left out. In a book of several files, each file without chapters gets one that covers all of it. A file that doesn't record its length is read first to measure it. The job shows as "Chapters updated" in the Notification Center, the Activity Log and the book's History. Writing Libex's chapters into a book's files works the same way; see [Chapters](/en-gb/using/chapters/).

## After a conversion

ABM refreshes the book's file records, size and quality, so a converted book shows its new quality. With **Update Library Paths** on, as it is by default, the book lists the new files instead of the originals, and an original you keep stays in its folder (see [Conversion settings](/en-gb/settings/conversions/#file-management)).

If **Delete Original** is on, the originals are removed last, once the new files are in place and the book's records are saved. They go to the `conversions` folder of the [recycle bin](/en-gb/settings/media-management/#recycle-bin) when recycling is on, and are deleted for good when it is off. Deleting the book deletes those binned originals too. An original is kept when it can't be removed, when it changed or couldn't be read while the job ran, or when another book uses it too. The originals are also kept when a merged file plays for longer or shorter than the audio in it, or when **Extract to folder** couldn't save their pictures. ABM also counts the audio before it removes anything: each converted file against its own original, and a merge or split in total. If audio is missing, or it can't be counted, all the originals are kept. They also stay when one of them holds more audio tracks than the new files: MP3 and FLAC hold one track, and a merge takes the first track of each file. ABM doesn't copy a video track, so an original that has one is kept too. The originals also stay when the tracks can't be counted. Counting the audio reads every file in full, so it can take several minutes on a long book, and longer on a slow machine. A difference of a fraction of a second is normal and doesn't count, and a book in many files is allowed a little more. A FLAC merged by ABM 0.37.0 or earlier is always kept, even after you convert it to MP3, because nothing in the file shows where its audio ends. Check the MP3, then delete the FLAC yourself. The originals also stay when a new file is no longer where the job put it, or when ABM can't read the [Media Management](/en-gb/settings/media-management/) settings. The Activity Log says when originals were kept, and the job's log says why.

The new files are placed all together or not at all. If placing them or saving the book's records fails (the library folder is full, say, or another file has taken one of the names), ABM takes back what it had placed, the originals stay, and the job fails. The finished output is kept in its work folder and the error names the folder. **Retry** starts the job over and discards that kept output, so it asks first. If an original is missing or can't be read, the kept output stays, since it could be the only copy. It also stays when an original was replaced by another file, such as another edition, or edited by another program: **Retry** moves the earlier output to a folder of its own and starts over from the file that's there now. The job's log names that folder, and ABM never deletes it, so remove it yourself when you don't need it. The same happens when a new conversion finds output an earlier one left in its work folder, for example after you deleted that book or restored an older backup. **Clear history** keeps failed or cancelled jobs whose finished output is still in their work folder. It doesn't look at output that was moved aside, so note that folder before you clear a job that finished after a **Retry** like this. If an original can't be read when a job starts, the job stops and says so: a resumed job goes back to paused, a new one fails. A job that converts, merges or splits also fails, with nothing converted, when ABM can't read the Media Management settings as it starts.

A conversion that finishes while a library scan is reading that book waits for the scan to move on. If the scan holds the book for more than 10 minutes, the job fails with "Book N is being scanned; gave up waiting…". Nothing in the library changes and the original files stay as they were. The finished output is kept in the job's work folder and the error names the path. Retry the job afterwards.

From placing its output until the originals are removed, a conversion locks the book's files, so nothing else can rename, delete, tag or import over them at the same moment. Organize, bulk edits, Library Import, Manual Import and Audible downloads wait up to 10 minutes for them. A rename, delete or tag write from a book's page waits up to 30 seconds, then leaves the files alone and says they're busy, so try it again shortly. A finished download is imported on a later check. The files aren't locked while FFmpeg runs, so a long conversion doesn't hold up a rename. Organize skips a book that has a conversion queued, running or paused, and says why. If another task keeps the files for more than 10 minutes, the job fails with "Another task kept writing the files of '…' past the wait". Nothing is placed, the originals and the book's records stay as they were, and the finished output is kept in the job's work folder, which the error names.

## Restart, cancel and duplicates

A book never has two conversions running at once. If a book already has one queued, running or paused, a new conversion for it waits its turn instead of being refused, and runs on the files the earlier one produces. The queue shows "Waiting for the earlier conversion of this book" on it. The preview shows each book as it will be once the queued conversions finish, with a note like "After the queued convert to MP3".

An identical request (same operation and target format) is refused with "A conversion for this book is already queued or running" (HTTP 409). A bulk request skips that book and gives its title with the reason. When several books are left out, the message gives the first and how many more, and the [Notification Center](/en-gb/system/notifications/) lists them all. Seven other cases are refused with HTTP 400, or skipped with the reason in a bulk request: merging a book that is already a single file, splitting a book that has several files without picking one, splitting a file that has no chapters while **Silence Detection** is off, splitting a file that can't be read, converting to the format the book will already be after the queued work, picking files a queued job will replace (pick them after it finishes), and a new file whose name is taken (see [Where the new files go](#where-the-new-files-go)). If you pick only some of a book's files, only those are converted. If a job can't be handed to the queue, it is marked failed with "The conversion could not be queued" instead of sitting there waiting.

Cancelling a conversion's task on the Tasks page releases that book's queue, so the jobs waiting behind it carry on. Stopping a running conversion's task there cancels its job straight away, without finishing the book it is converting.

**Cancel** stops a waiting, running or paused job. **Restart** starts a job over from scratch as a new job with the same settings. It works on a waiting, running, paused or cancelled job, from its row on the Conversions page or the phone sheet, and it asks first because the old job is cancelled and its unfinished output is discarded. If an original is missing, can't be read or was replaced by another file, what was already converted is kept. The old job stays in History. A failed job has **Retry**, and a finished one can't be restarted. After you start a conversion from a book, each of its jobs has Pause, Resume and Cancel on the Conversions page.

Cancelling while the new files are being placed or saved takes them out again, and the originals stay. If ABM stopped just after placing a job's files, before it saved them, **Cancel** and **Restart** take those files out of the library too, but only while every original is still there and unchanged. Otherwise the new files stay, since they could be the only copy. The same goes for new files ABM can't look at, say because a network share dropped out. A cancelled job then lists them in its message, and Restart is refused with the reason. If an original is missing, can't be read or was replaced by another file, what was already converted is kept in the job's work folder, and the job's message names the folder.

## Pause and resume

There are three ways to pause, and none of them cancels anything:

- **Pause** on one running job suspends its ffmpeg processes where they are. Resume continues from the same point.
- **Pause** on a job that is still waiting holds it in the queue, so the next job starts instead. Resume puts it back in its original place in line.
- **Pause queue** (top of the queue, or the top bar on a phone) stops new jobs from starting and suspends every running job.

A job you paused yourself stays paused when the queue resumes, and across a restart. A job running when ABM stops comes back as paused and does not start by itself. Resume continues from the last finished part for merges, splits and multi-file converts. A single-file convert starts that file again. If an original was replaced or edited by another program since, the job starts over from the file that's there now, and finished parts from the earlier one are moved aside the same way as with **Retry**. If you changed a conversion setting that affects the output since ABM stopped, such as the encoder or sample rate, the job also starts over when you resume it, and its finished parts are discarded as long as the originals are unchanged. A convert of several files does the same if the book's cover changed, and a split if the cover its files get or the settings they are cut or named by changed, or if an ABM update changed how it cuts them. A running job you paused while ABM stayed on carries on with the settings it started with. If ABM had already placed files for the job before it stopped, Resume takes them out first, under the same rule as Cancel and Restart above. When it can't, because an original is gone or changed, a new file can't be looked at or another task is busy with the book's files, the job goes back to paused and says why. It does the same when an original is missing and part of the work is already done, when another file has taken a new file's name, or when the book's files no longer suit the job, such as a merge with only one file left.

The 6 hour run limit counts only unpaused time. If the saved queue state cannot be read at start-up, the queue starts paused and says so. Press Resume queue to rewrite it.

If you know Sonarr: there is nothing like this in the arrs. Think of it as a small encoder queue that happens to live inside the manager.

## Gotchas

- Concurrent Conversions times Threads Per Job should not exceed your CPU core count. On Auto, ABM splits the spare cores across the jobs running at once for you.
- A converted file has a new size and modified time, so Audiobookshelf will rescan it.
- Converting a file hardlinked to a seeding torrent creates a new file. The seeding copy keeps the old bytes. Ensure Chapters skips such a file instead, unless hardlinked tag writes are on.
