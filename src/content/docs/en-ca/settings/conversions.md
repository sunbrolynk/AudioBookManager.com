---
title: Conversion settings
description: Defaults, codec options, chapters, metadata and ffmpeg.
---

**Settings > Conversions** sets the defaults for [Conversions](/en-ca/using/conversions/). Any job can override them.

![Settings, Conversions: audio quality, chapter and metadata defaults](../../../../assets/docs/settings-conversions.jpg)

## General

| Setting | Default | Effect |
|---|---|---|
| Enable Conversions | on | Off, creating, bulk queuing or retrying a conversion is refused with HTTP 409, a job already queued fails with a message saying so, and **Auto-Reformat on Import** queues nothing. A saved choice ABM can't read counts as off |
| Conversion Folder | empty | Scratch space. Empty uses `/tmp/audiobook-manager`. Pick a folder outside your library and download folders: a folder that is, or holds, this one can't be added as a root folder or used by a Blackhole client. If you move this folder while a conversion is paused, ABM keeps the finished parts, but the job starts over when you resume it. It never deletes the moved parts, so remove them yourself when the job is done |
| Concurrent Conversions | 2 | 1 to 4. Keep this times **Threads Per Job** at or below your core count. The page warns when it's higher |
| Threads Per Job | Auto | FFmpeg threads for each job, in Advanced view. Auto leaves two cores for ABM and splits the rest across the jobs running at once, so 8 cores and 2 concurrent jobs gives 3 threads each. Or pick a fixed count |
| Process Priority | Normal | Low keeps the rest of the system responsive. High finishes sooner |

## Audio quality defaults

| Setting | Default |
|---|---|
| Default Output Format | M4B (also MP3, M4A, FLAC, Opus) |
| Default Bitrate | 128 kbps (64, 96, 128, 192, 256, or Copy, which doesn't re-encode where it can avoid it) |
| Default Sample Rate | Auto, which keeps the file's own rate. When the new format doesn't take that rate, ABM uses the next one up that it does, or its highest. Or 22050, 44100 or 48000 Hz, which resamples, except when Copy merges lossless files. Opus only takes certain rates, so 22050 becomes 24000 and 44100 becomes 48000 (the log says so) |
| Default Channels | Auto, which keeps the source layout. Mono mixes down to one channel for smaller files. Stereo forces two, and a mono original stays as loud as it was |

**Default Sample Rate** and **Default Channels** only accept the choices on the page. A bad saved value loads as Auto.

## Codec options

| Format | Encoder | Options |
|---|---|---|
| M4B, M4A | AAC | AAC Profile (AAC-LC by default) and AAC VBR, quality 1 to 5. Bitrate applies when VBR is off. AAC-LC is the only profile, because the encoder can't make HE-AAC. A saved HE profile loads as AAC-LC |
| MP3 | LAME | VBR quality 0 to 9 (4 by default) and Joint Stereo (on). Bitrate applies when VBR is off |
| Opus | libopus | Variable bitrate (on) and Application: Audio (default), VoIP or Low Delay |
| FLAC | FLAC | Compression level 0 to 12 (5 by default). Bitrate is ignored |

A bitrate of **Copy** skips re-encoding and every codec option, with four exceptions:

- Splitting an MP3, or a FLAC into FLAC files. An MP3 is encoded again at its own bitrate (its average when that varies), sample rate and channels. A FLAC is encoded again without loss, at the compression level above.
- A merge to FLAC. It is encoded again at the compression level above, so the file gives the whole book's length. That loses no quality.
- A merge whose files the new format can't hold, such as MP3s into an M4B. It re-encodes at the Default Bitrate, or 128 kbps when that is Copy too.
- A merge whose files weren't made the same way, or where the length of one can't be measured. They are encoded alike at a quality that matches theirs. See [Conversions](/en-ca/using/conversions/#where-the-new-files-go).

## Chapter handling

| Setting | Default | Effect |
|---|---|---|
| Default Chapter Behaviour | Auto | Preserve if they exist, generate if not. Others: preserve only, always generate, and No chapters, which drops the existing chapters |
| Chapter Naming Format | `Chapter {n}` | Names the chapters ABM has to make up. `{n}` is the number and `{title}` the source file's name. Chapter titles from the files are kept. For a book of several files, titles from Libex are used only when it lists one chapter per file |
| Silence Detection | off | For a file with no chapters, ABM makes chapters at the longest pauses in the audio. It is used by Split Chapters and by Ensure Chapters on a single file when Libex has no chapters. Off, such a file can't be split |
| Target Chapter Length | 600 s | Shown when Silence Detection is on, 60 s or more. Each chapter ends at the longest pause within half this length either side of it, or at this length if there is no pause. A short tail joins the last chapter, and the chapters cover the whole file |
| Chapter Image Handling | Keep in file | Or remove, or extract to a folder. It decides about the other pictures in an M4B or M4A file you convert, never about its cover. From a track of chapter images, a converted file keeps the first one. Extracted pictures go to a `chapter_images` folder beside the original, named after the file they came from. Nothing already in that folder is overwritten. If they can't be extracted, **Delete Original** keeps all the originals. Writing a cover with the tags at the end replaces all the pictures in the new file |

## Metadata handling

| Setting | Default |
|---|---|
| Preserve Metadata | All metadata |
| Embed Cover Art | on (JPEG only, for Audiobookshelf) |
| Cover Art Max Size | 1000x1000 |

Embed Cover Art and Cover Art Max Size apply to Convert Format, Merge Parts and Split Chapters. With Embed Cover Art on, the new files get the book's cover, made smaller when it is over the maximum size. With it off, or when the book has no cover, the new files keep the original's own. A merged file gets the one in the first original that has one. In both cases, when ABM writes tags at the end of the job with the Cover Art tag field in [Metadata settings](/en-ca/settings/metadata/) on, as it is by default, the book's cover then goes into every file it can tag at full size.

## File management

| Setting | Default | Effect |
|---|---|---|
| Delete Original | off | Default for each job, overridable. Originals go to the conversions folder of the [recycle bin](/en-ca/settings/media-management/#recycle-bin), or are deleted for good when recycling is off. A saved choice ABM can't read counts as off |
| Update Library Paths | on | Book records follow the converted files. Off, the book keeps listing its original files, unless the job has **Delete Original** on: its records follow the new files then, even when ABM keeps the originals because audio or a video track is missing or can't be counted, the pictures couldn't be extracted, or a merged file's length is off |
| Auto-Reformat on Import | off | Converts newly imported books that arrive in another format, using the defaults above. A saved choice ABM can't read counts as off, and so does this one while the saved default format or bitrate can't be read. A book it can't convert is skipped, such as one with some files already in that format, or one whose new file would have a name that's [already taken](/en-ca/using/conversions/#where-the-new-files-go). The Activity Log and the book's History say why |
| Backup Original Metadata | off | Before converting, writes a JSON file to a `.metadata_backup` folder inside the book's folder. It lists each original file's name, format and size, plus the tags and chapters embedded in it |

## Advanced FFmpeg

FFmpeg Path (empty finds it on PATH), Custom FFmpeg Arguments (added to every Convert Format and Split Chapters command, and to Merge Parts when it encodes the files; bad ones make conversions fail), Logging Level (error by default) and Keep FFmpeg Logs (off).

An audio filter in Custom FFmpeg Arguments (`-af`) runs together with ABM's own, and a filter graph (`-filter_complex`) makes the new file's audio. A `-map` that picks streams puts only those into the new file, so it also decides whether an MP3, M4B, M4A or FLAC file gets a cover. A `-map` that only leaves streams out takes them away from what ABM puts in. With `-vn`, the conversion puts no cover in. In Merge Parts the arguments work on each file before the files are joined, so there `-map` doesn't decide about the cover, only `-vn` does, and options for tags or the output file, such as `-metadata`, are lost. When Merge Parts joins the files without encoding them, it only follows `-vn`, and the Activity entry and the conversion's log say that the arguments weren't used. A conversion whose arguments leave no audio fails. With a filter graph or `-map`, a mono original made stereo can come out 3 dB quieter, and the conversion's log says so.
