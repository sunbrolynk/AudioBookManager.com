---
title: Download Clients
description: Supported clients, completed download handling and remote path mappings.
---

**Settings > Download Clients** connects the program that does the downloading.

## Supported clients

Deluge, qBittorrent, Transmission, rTorrent, SABnzbd, NZBGet and Blackhole (a watch folder). That is the full list.

## Fields

Which fields show depends on the client.

| Field | Effect |
|---|---|
| Name | Label. Required |
| Host, Port, URL Base | Where the client listens |
| Use SSL, Verify TLS certificate | HTTPS and whether the certificate is checked |
| Username, Password, API Key | Credentials. A saved secret is never shown |
| Category | Category or label ABM puts on its downloads, for example `audiobooks`. When it is set, ABM reads back the downloads in it, and any it sent itself that the client holds elsewhere, and leaves other apps' downloads alone. If you change the category in qBittorrent or SABnzbd while a download is running, ABM loses sight of that download. When ABM checks on [a grab that was cut off](/en-au/using/activity/#when-a-grab-is-cut-off), it looks at every category. rTorrent can't take a category that starts with `$`, so ABM refuses it when you save or test the client |
| Directory | Transmission and rTorrent: optional folder the client saves ABM's downloads in. Blank uses the client's default folder, and in Transmission a subfolder of it named after the category. A Directory is used as it is, without that subfolder. For rTorrent it can't start with `$` |
| Torrent Folder or NZB Folder, Watch Folder | Blackhole: where ABM saves each release's file for the client to pick up, and where finished downloads appear. Enter the full path |
| Client Priority | Which client wins when several fit |
| Remove from Client, Also Delete Files, Remove Failed | What ABM removes from the client after import or failure. Of the failed downloads, ABM only handles the ones it sent to the client itself. One that you or another app added stays there, and ABM doesn't blocklist it or search for a replacement |
| Queue Page Remove Action | What removing a row on the Queue page does: dismiss from ABM only, remove from the client and keep files, or remove and delete files |

By itself ABM imports what it sent to the client, and any other download in the category set for that client. Without a category it only imports what it sent, but the Queue lists every download in the client, so set one when other apps use it too. A qBittorrent subcategory doesn't count as the category, and neither does `*` in SABnzbd. In Transmission, a torrent without a label counts only when it is in the category's subfolder of the default download folder. With a Directory set, it has to be inside that Directory, in a folder with the category's name. One that doesn't count, but has the category's name somewhere in its folder path, still shows in the Queue for you to import by hand.

A finished download you added to a client yourself is imported within about a minute when it counts as in the category and clearly matches a wanted book ([what counts as a clear match](/en-au/using/activity/#queue)). With no category set, ABM leaves it in the [Queue](/en-au/using/activity/#queue) for you to import. One that matches no book is named in the log once, and ABM tries it again when the download or your library changes.

When you delete a book's files, or delete the book and add it again later, the torrent they came from isn't imported again while it stays in the client, not by itself and not by **Import All**. To have the book back, use **Import Now** or **Manual Import** on that download in the Queue.

ABM fetches the torrent or NZB file from the indexer itself and hands it to the client. The client doesn't need to reach your indexers or Prowlarr, but ABM does. The exception is a torrent that Prowlarr [redirects](/en-au/settings/indexers/#fetching-releases): the client opens that link itself. A magnet link is sent as it is. ABM takes torrent files up to 10 MB and NZB files up to 40 MB, and doesn't accept a zipped NZB.

**Test** checks the connection, and for SABnzbd the API key too. A disabled client is not an unhealthy one. A failing client is retried with a back-off. A grab waits up to a day when no enabled client for it can be reached; see [Activity](/en-au/using/activity/#when-no-download-client-can-be-reached). It also waits when [the indexer can't be reached](/en-au/using/activity/#when-the-indexer-doesnt-hand-over-a-release).

For Blackhole, everything that lands in the watch folder counts as in the category, so a file you put there yourself is imported when it clearly matches a wanted book. It shows as downloading, at 0%, until its files have stayed the same for 30 seconds, so ABM doesn't import a download that is still being copied. Removing a download deletes its entry from the watch folder. Only an entry directly in the watch folder is removed, never a path inside one or an entry that is a link. Nothing is removed from a watch folder at the top of the filesystem (`/`) or one that is itself a root folder, the recycle bin, a backup folder, ABM's program folder or another folder ABM keeps its own files in, and an entry that is, or holds, one of those is never deleted. An entry also stays, whole, when a book uses one of its files where it lies, or when ABM can't tell whether one does. Removing it on the [Queue](/en-au/using/activity/#queue) page asks first. **Keep the files** only hides the download from the Queue, because a Blackhole download is nothing but its files. **Delete the files too** deletes the entry, and the book loses its audio.

**Test** and **Save** refuse a Torrent, NZB or Watch folder that is, or holds, a system folder, a root folder, the recycle bin, a backup folder, the [Conversion Folder](/en-au/settings/conversions/#general), ABM's program folder or another folder ABM keeps its own files in. A folder inside a system folder is refused too, and so is a relative one, such as `watch`. The message names the folder and says why. Use a folder that holds only downloads. If a saved client already has such a folder, you can still save its other settings, but **Test** fails and names the folder.

Test also checks that ABM can see the folder the client saves to. That is the Directory as you entered it when one is set, otherwise the save path the client reports:

- qBittorrent: with automatic torrent management on and a Category set, the category's save path, or a folder named after the category in the default save path when the category has none. Otherwise the default save path.
- Deluge: the move-completed folder when moving completed downloads is on, otherwise the download folder.
- Transmission and rTorrent: the default download folder. In Transmission with a category, downloads go into a subfolder of it, which Test doesn't check.
- SABnzbd and NZBGet: the folder for finished downloads. A folder set on the category itself isn't checked.

For Blackhole, Test checks that both folders exist and that ABM can write to them.

The path goes through your remote path mappings once before ABM looks for it. If the folder still can't be found, Test warns without failing. The warning names the path the client uses, and where your mapping sent it when one applied. When no saved mapping covers the path and ABM can work one out from its own mounted folders, the warning suggests it, and **Add this mapping** adds it. For example, when the client saves to `/downloads/audiobooks` and ABM has that folder as `/data/downloads/audiobooks`, it suggests mapping `/downloads` to `/data/downloads`. When a saved mapping already covers the path, including one that maps a path to itself, there is no suggestion: correct that mapping instead. When the folder is there but ABM can't read it, the warning says that, and a mapping won't help: fix the permissions or the disk.

## Completed download handling

| Setting | Default | Effect |
|---|---|---|
| Enable | on | Import finished downloads automatically. When ABM isn't sure which book a download is, the download waits in the [Queue](/en-au/using/activity/#queue). While this is off, every finished download stays there until you import it, and ABM does nothing about failed ones. **Import Now**, **Manual Import** and **Import All** still import |
| Redownload Failed | on | When a download fails, search for another release, for a monitored book that isn't downloaded and has no other download in progress |
| Redownload Failed from Interactive Search | on | The same for a release you picked yourself in Interactive Search. Turn it off and ABM doesn't search for another one. It only applies while Redownload Failed is on |

While **Enable** is on, a failed release goes on the [Blocklist](/en-au/using/activity/#blocklist) whichever way the two redownload settings are set. With **Remove Failed** on, ABM also removes it from the client. If that fails, ABM tries again about every half hour.

When a replacement search fails with an error, or no indexer answers it, ABM keeps it and tries again after about 5 minutes, then less often, at most about an hour apart. A replacement search that hasn't run yet because ABM restarted, or because of an error before the search, is kept too and runs at the next check. The result of the Completed Download Check says how many replacement searches are waiting. A kept search is dropped if by then the book has been deleted, unmonitored, downloaded or grabbed again, or Redownload Failed has been turned off. The search waits instead while another release is being sent for that book, while a grab for it waits in the Queue, or while [a grab that was cut off](/en-au/using/activity/#when-a-grab-is-cut-off) may still be on its way. If ABM can't read the settings above, it leaves failed downloads alone and searches for no replacement, and the completed download check says why. It doesn't count a stalled download as failed in that time either.

A torrent that finished downloading is imported even when its tracker reports a problem. One its client is still checking waits until the check is done. An unfinished torrent ABM grabbed counts as failed once it has received nothing for 60 minutes while qBittorrent calls it stalled, or while Transmission or rTorrent reports a tracker error. The time is `stall_timeout_minutes`, which is set through the [API](/en-au/system/api/). A finished torrent whose files Deluge couldn't move to another folder isn't counted as failed, and is imported once the error is cleared in Deluge.

When a finished download holds the same book more than once, in different formats, ABM imports only one copy: the format the book's quality profile ranks highest, then a single file over one split into several, then the higher bitrate, then the bigger copy, then the order M4B, M4A, MP3, FLAC, OGG, Opus, AAC, WMA. A step is skipped when it isn't known for every copy. Matching the download to a book measures one copy too, picked the same way with the default quality profile. Library Import picks between copies in a folder by the same order. ABM leaves the other copies in the download; they are deleted only if **Also Delete Files** removes the download after import. A single file beside a set of parts counts as a second copy only when their runtimes agree; otherwise they are parts of one book. The cover and other extra files still come along with the copy ABM takes. When the download's folder also holds audio from another book, only extra files named after the imported audio come along.

While a client is offline, paused after a failure or disabled, its downloads stay with their books: a book counts as downloading until ABM hasn't seen its download for 14 days, and ABM doesn't send the same release again by itself. You can still grab it by hand. When you delete a client, its books stop counting as downloading after about 15 minutes. With no client enabled, ABM only checks this when you open the Queue page.

A torrent with a seed goal stays in the client until it reaches the goal, whether ABM removes it after an import (**Remove from Client**) or after a failure (**Remove Failed**). One that failed before it finished and never seeded is removed at once. One that fails after it has seeded for a while stays until it reaches the goal or you remove it. ABM asks about a waiting torrent again about every half hour, so it is removed within about that long after reaching the goal. If that removal fails, a later check tries again. While ABM can't read how far it has seeded, the torrent stays. So does one you removed and added again while it waited. An imported one also stays while a grab of it is not finished yet, for example when it was grabbed again. The goal is a ratio, a time in minutes or both, and reaching either one is enough.

The goal comes from **Seed Ratio** and **Seed Time** on the [indexer](/en-au/settings/indexers/) the torrent was grabbed from. If both are empty there, the client's own goal applies (`seed_ratio` and `seed_time`), which is set through the [API](/en-au/system/api/). With no goal anywhere, the client's own seed limit decides: ABM removes the torrent once qBittorrent, Transmission or Deluge has stopped it at that limit. qBittorrent's inactive seeding limit doesn't count, because its time runs on while you have a torrent paused. With qBittorrent 5.3 or later, every limit of a torrent has to be reached unless qBittorrent says that one is enough. If there is no limit, or the client is rTorrent, the torrent stays. A goal of 0 on its own lets a torrent go right after the import, except on an indexer synced from Prowlarr, where 0 counts as empty. If the client can't be reached, ABM tries again on later checks. A torrent keeps the goal its indexer had when it was grabbed. When an indexer has a Seed Ratio or a Seed Time, only that goal counts for its torrents. A field left blank there means no limit, not the download client's own limit.

ABM only removes a torrent it can prove it sent. The proof is the torrent's id, never its name. A torrent you add yourself in the client's category is still imported when it clearly matches a wanted book, but it then stays in the client until you remove it. If it fails, ABM doesn't remove it, blocklist the release or search for a replacement. Outside the category, ABM leaves it alone. When ABM can't get the torrent file and sends only its download link, qBittorrent and rTorrent don't report the id. ABM then marks the torrent and reads the id once the client lists it, so in qBittorrent you may see a tag that starts with `abm-` for a moment. qBittorrent before 4.3.2 can't take the tag. There, ABM treats such a torrent like one you added yourself, and you import an upgrade for a book that already has files with **Manual Import**.

When the indexer says how long or to what ratio its tracker wants a torrent seeded, the torrent stays until it has met that too, whatever the goal, even a 0. See [Private trackers](/en-au/settings/indexers/#private-trackers), also for when ABM starts a stopped torrent again and when it removes one that has no goal and no limit left.

In qBittorrent, Transmission and Deluge, seeding time stands still while a torrent is stopped. One stopped before its goal stays until you start it again and it reaches the goal, or until you remove it.

ABM also gives the client the part of the goal it can apply itself, so it stops seeding there:

- **qBittorrent** gets the ratio and the time. Versions before 4.3.4 can't be given a goal, so their own limits still apply.
- **Transmission** gets the ratio. It only has a limit for time without activity, so it gets the time as that, and a busy torrent seeds on until ABM removes it.
- **Deluge** has no time limit, so it gets the ratio and ABM waits for the time itself. With only a Seed Time on the indexer and **Remove from Client** off, nothing stops the torrent.
- **rTorrent** gets no goal. ABM waits for both itself. rTorrent doesn't report how long a torrent has seeded, so ABM counts from when the download finished, including any time it was stopped.
- **qBittorrent 4** gets one only when its own action for a reached limit is to pause the torrent or to turn on super seeding. If it would remove the torrent, or ABM can't read the setting, ABM sends no goal and waits itself. For an indexer's goal it also switches qBittorrent's limits off for that torrent, so it isn't removed too early. With **Remove from Client** off, it keeps seeding.

When ABM removes a download after an import or a failure and a book uses one of its files where it lies, even one moved or renamed inside the download's folder since, or ABM can't tell whether one does, the download leaves the client but all its files stay, even with **Also Delete Files** on. A download ABM grabbed that failed before it finished and was never imported is removed as the client is set. Any other failed download keeps its files when ABM can't find them or can't read all of them, for example without a [remote path mapping](#remote-path-mappings). NZBGet is different: it deletes a failed download's files itself when the download is removed, whatever **Also Delete Files** says. So when the files must stay, ABM leaves a failed download in NZBGet, even one marked good later. For Blackhole the whole entry stays.

On Torrent Blackhole, ABM can't tell how long a torrent has seeded. **Remove from Client** leaves its files in the watch folder, whatever the seed goal, unless the goal is 0 on its own and the indexer gave no minimum for the torrent. You can still remove it on the Queue page.

ABM can't have rTorrent delete a torrent's files, or SABnzbd or NZBGet the files of a download that finished. They stay on disk when the download is removed, even with **Also Delete Files** on, until you delete them yourself.

Whether imports hardlink or copy is **Use Hardlinks instead of Copy** in [Media Management](/en-au/settings/media-management/). Mount the downloads folder in ABM at the container path the client uses, for example `/path/to/downloads:/data/torrents`. The same goes when the client runs in an LXC container or on another machine. When the paths can't match, add a remote path mapping.

## Remote path mappings

When the client reports `/downloads/audiobooks` and ABM sees it as `/data/downloads/audiobooks`, add a mapping. You don't need one when both have the folder under the same path.

| Field | Effect |
|---|---|
| Host | The client host the mapping is for |
| Remote Path | The path as the client reports it |
| Local Path | The same folder as ABM sees it |

A mapping matches whole folders only, so a mapping for `/data` does not catch `/data2`. Every field is required, when adding, editing or editing several at once. Each host gets one mapping per remote path, so a mapping that would be a second one is refused, and so is moving several mappings to a host where two would share a remote path. If you already have two for the same host and remote path, only the older one is used, so delete the one you don't want.

## Gotchas

- An unreadable subfolder in a finished download stops the import of that download completely. Nothing is removed from the client, and it is retried later.
- A finished download ABM can't reach is checked again every cycle, so fixing the mount, the permissions or a mapping is enough for it to import. The completed download check says how many it skipped for that. Until then the Queue names the folder, and [System > Status](/en-au/system/status/) lists the client.
- A download you rename in its client still imports. When only the client can tell which files belong to a torrent, for example when they lie loose in a folder with other downloads, ABM asks it for the torrent's file list. Without that list ABM imports nothing and tries again later.
- SABnzbd and NZBGet: give each download its own job folder. A finished download the client reports at a folder other downloads share is skipped with a message, and nothing in that folder is moved. ABM recognises SABnzbd's complete and category folders, a folder named after the category, and a drive root. SABnzbd categories match whatever their case.
- qBittorrent: a torrent it already has counts as grabbed, whether ABM sends a file or a magnet link. That includes a hybrid torrent, one in both the v1 and v2 formats.
- SABnzbd: create ABM's category in SABnzbd under **Config > Categories** first. A fresh SABnzbd has no `audiobooks` category. Until it exists, **Test** fails and names the missing category, grabs to that client are refused, and the client shows as unhealthy.
- A release whose download address is not an http or https link or a complete magnet link is refused at once, even while the client can't be reached. So is a magnet link with a parent folder (`..`) in it, or one for a Usenet client. The failed grab says "The release's download address is not a web or magnet link ABM can send". That comes from the indexer, so pick another release. The log names the release and says what is wrong with its address.
- Docker: mount the downloads folder at the same path in both containers when you can. Mappings are the fallback.
