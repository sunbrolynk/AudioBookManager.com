---
title: Indexers
description: Newznab, Torznab, Torrent RSS feeds and Prowlarr.
---

**Settings > Indexers** lists where ABM searches for releases.

## Types

- **Newznab** (usenet). Its presets fill in the address of a known Usenet indexer, so you only add your API key. A Newznab indexer only lists Usenet releases, so add a torrent indexer as Torznab.
- **Torznab** (torrent).
- **Torrent RSS Feed** (torrent). ABM reads the feed at each RSS sync and can't search it. See [Torrent RSS feeds](#torrent-rss-feeds).
- Indexers synced from [Prowlarr](#prowlarr).

## Prowlarr

In Prowlarr, go to **Settings > Apps > Add > Readarr** and enter ABM's URL and the API key from **Settings > General > Security**. For **Prowlarr Server**, enter the address ABM reaches Prowlarr at: ABM connects back to it when you test or save the app, and the test fails if it can't. Prowlarr then syncs its indexers to ABM, and they are marked as managed by Prowlarr.

The **Prowlarr** preset, under **Torznab** when you add an indexer, shows these steps with ABM's URL and API key to copy, and says when Prowlarr's indexers arrive. It has no form to fill in, because Prowlarr sends its indexers to ABM.

If the name of one of your own indexers contains the tracker's name as whole words, in upper or lower case, ABM keeps yours and skips Prowlarr's copy. "ABC API" contains "ABC" that way, but "ABCtorrents" doesn't. The same goes when one of yours has the address Prowlarr gives that tracker. The [Activity Log](/en-au/system/activity-log/) says which indexer was skipped and which of yours matched. To get Prowlarr's instead, rename yours, or delete it if the address is what matched. Prowlarr's arrives at its next sync if its **Sync Level** is **Full Sync**.

Prowlarr can only change or delete the indexers it added. When you rename one in Prowlarr, it is renamed in ABM too if Prowlarr's **Sync Level** is **Full Sync**.

## Torrent RSS feeds

Add **Torrent RSS Feed** for a site that lists its torrents in an RSS feed. An RSS sync grabs the wanted books in it, the same as from other indexers. Automatic and interactive searches leave it out. A private tracker belongs in Prowlarr instead.

- **Feed Address** is the full address of the feed. It often holds a personal key, so ABM treats all of it as a secret. Once saved, only the site is shown, like `https://example.com/***`. Leave it as shown to keep the saved address, or enter a full new one.
- **Cookie** is only for a site that needs a login to read the feed. A saved cookie is never shown again. Leave the field blank on edit to keep it. A new Feed Address requires entering the cookie again.

ABM sends the cookie only to the feed's own address, to read the feed and to fetch torrent files from there. A torrent link to another address doesn't get it. If a request is redirected to another address, the cookie isn't sent there or on any redirect after it.

ABM works out by itself where a feed keeps its torrent links, sizes and seeders. It leaves out a release without a title, a torrent file or magnet link, or a date. It also leaves out one without a size, unless **Allow Zero Size** is on. When the feed gives no seeders, **Minimum Seeders** doesn't leave the release out.

## Private trackers

Some private trackers restrict automation or AI-written apps, even through Prowlarr. Check your tracker's rules before you connect it. You're responsible for what ABM does with your account.

Many also want each torrent seeded for a set time or ratio. Set **Seed Ratio** or **Seed Time** on the indexer to at least what your tracker asks for. Reaching either one is enough, so if your tracker has only a time rule, fill in **Seed Time** alone. **Remove from Client** on the [download client](/en-au/settings/download-clients/) then removes a torrent only once it has reached that goal. With both empty, a goal set on the download client through the API applies. Without one, the torrent stays until qBittorrent, Transmission or Deluge has stopped it at a seed limit of its own, and if the client has no limit either, ABM never removes it.

A goal can't ask for a ratio and a time together. If your tracker requires both and the indexer doesn't tell ABM so (see below), leave both fields empty, turn **Remove from Client** and **Remove Failed** off, and remove the torrent yourself once it has met them. Check the seed limits in the client's own settings too: a client that stops at a lower one keeps the torrent but no longer seeds it.

A Seed Ratio or Seed Time of 0, with the other one empty, lets a torrent go right after the import, so don't use it for a private tracker. On an indexer synced from Prowlarr, 0 counts as empty.

When the indexer passes on how long or to what ratio the tracker wants a torrent seeded, ABM keeps that with the grab. **Remove from Client** and **Remove Failed** then wait for it as well, whatever your Seed Ratio or Seed Time says, even a 0. If the indexer gives both a time and a ratio, ABM waits for both. Any seed limit ABM sets in the download client is raised or left out if it would stop the torrent sooner. The same goes for a torrent its client already has, when you grab it again and the indexer asks for more by then. If the client had already stopped it at the old limit and it still has to seed for the new minimum, ABM starts it again where it can tell. If that took away the torrent's last limit and neither the indexer nor the download client has a goal, ABM counts it as done once the minimum is met. When neither the indexer nor the download client has a goal in ABM, the client's own limits still apply, and in rTorrent they always do. If one of them stops a torrent before the minimum, ABM leaves that torrent in the client. rTorrent doesn't report how long a torrent has seeded, so for this minimum ABM counts only from the last time the torrent was started, which includes a restart of rTorrent.

Not every indexer passes this on, so still set a goal that fits your tracker's rules. You can always remove a torrent yourself on the Queue page.

## Fields

| Field | Applies to | Effect |
|---|---|---|
| Name | all | Label. Required |
| Enable RSS | all | Include in RSS sync |
| Enable Automatic Search | Newznab, Torznab | Use for searches ABM starts |
| Enable Interactive Search | Newznab, Torznab | Use when you search by hand |
| Feed Address, Cookie | Torrent RSS Feed | Where the feed is, and the login it needs. See [Torrent RSS feeds](#torrent-rss-feeds) |
| Allow Zero Size | Torrent RSS Feed | Also use releases the feed gives no size for. No size limit applies to those. Off by default |
| URL, API Path, API Key | Newznab, Torznab | Where and how to connect. Credentials go in the field, never in the URL |
| Categories | Newznab, Torznab | Which categories to search. Blank searches every category |
| Minimum Seeders | torrent | Skip this indexer's releases with fewer seeders |
| Seed Ratio, Seed Time (minutes) | torrent | How long ABM keeps a torrent from this indexer in the download client. Reaching either one is enough. With both empty, a goal set on the download client through the API applies, then the client's own seed limit. Without either, the torrent stays. See [Download Clients](/en-au/settings/download-clients/) |
| Freeleech Only | Torznab | Automatic searches, RSS syncs and held releases take only releases this indexer marks as freeleech. Off by default. See [Options](#options) |
| Minimum Size, Maximum Size | all | Skip this indexer's releases outside these sizes, in MB. Blank or 0 is no limit. A release whose size the indexer doesn't give is never skipped for it |
| Minimum Age, Retention | Newznab | Skip this indexer's releases younger than this many minutes, or older than this many days. Blank or 0 is no limit |
| Indexer Priority | all | 1 (highest) to 50 (lowest), default 25. When the same release comes from two indexers, the lower number wins. An automatic search first leaves out a copy its own indexer's limits refuse. In an automatic search it also decides between releases with the same quality, **Preferred** score and protocol, before seeders, age and size |
| Download Client | all | Send grabs from this indexer to one client. (Any) uses any |
| Tags | all | Use this indexer only for books with a matching tag, in RSS grabs, automatic search and a book's interactive search. An indexer with no tags is used for every book |

A saved API key is never shown again. Leave the field blank on edit to keep it. Changing the URL or the API Path requires re-entering the key, so it cannot be sent to a new address by accident.

## Testing an indexer

**Test** reads the indexer's list of categories, then asks for the newest releases in the ones you chose, the way an RSS sync does. Most indexers list their categories without checking the API key, so the second request is what catches a wrong key. The test fails, and says why, when:

- ABM can't connect to the indexer, or gets back an error or something that isn't a Newznab or Torznab feed.
- The indexer refuses the API key or the account, or is limiting requests.
- The indexer lists no categories.
- There are no releases in the categories you chose. **Categories** still lists the ones the indexer has, so you can correct your choice.
- A Newznab indexer lists no Usenet releases. If it is a torrent indexer, add it as Torznab.

For a Torrent RSS feed, **Test** reads the feed and says how many of its releases ABM can use. It fails when the feed is empty, or when ABM can use no more than half of its releases, and names the first problem.

**Test All** runs the same test on every indexer, including disabled ones. Its results count for or against each indexer's health, except a test that fails for having no categories, no releases or no Usenet releases. The API's `POST /api/indexers/test-all` tests only enabled indexers. **Test** in an indexer's own window doesn't count.

After a failure, ABM leaves an indexer alone for a while. Another failure during that time, such as a failed test, makes the wait longer only when the indexer itself asks for a longer one. A new URL, API Path, API Key, Feed Address, Cookie or indexer type, saved in ABM or sent by Prowlarr, ends that wait. So does turning on **Allow Zero Size**. The next search or RSS sync uses the indexer straight away.

## Fetching releases

ABM fetches each release's torrent or NZB file from the indexer itself, so ABM has to be able to reach the indexer, or Prowlarr for the ones it syncs. From your home network, ABM only fetches at the address in the indexer's own settings. When Prowlarr sends ABM on to another address in your home network for a usenet release, the grab fails and says so. Add that indexer to ABM directly instead.

If a torrent indexer in Prowlarr has **Redirect** on, Prowlarr sends ABM to the tracker's address instead of handing over the torrent. The same goes for a Prowlarr indexer you added to ABM yourself. ABM doesn't open that address. It gives Prowlarr's link to your download client, which then has to reach Prowlarr and the tracker itself. A torrent Blackhole can't open links, so turn **Redirect** off for that indexer.

An indexer that doesn't answer a fetch, has a server error or says its limit is reached is left alone for a while, for searches and RSS too. One that wants a login or no longer has the release isn't.

When an indexer has no file for a release or refuses it, an automatic search, an RSS sync and held releases go on to another release. ABM tries at most three such releases from one indexer in a search, in an RSS sync, or among one book's held releases. It stops trying for a book that was grabbed another way in the meantime or that you no longer want. Automatic searches and RSS syncs then leave a release that is gone, too large or unreadable alone for a day. Saving the indexer or restarting ABM ends that day early, and a search you start yourself doesn't wait for it.

What happens to the grab itself is under [Activity](/en-au/using/activity/#when-the-indexer-doesnt-hand-over-a-release).

## Options

These apply to every indexer.

| Setting | Default | Effect |
|---|---|---|
| Minimum Age | 0 (minutes) | Skip usenet releases younger than this. 0 is no limit |
| Retention | 0 (days) | Skip usenet releases older than this. 0 is no limit |
| Maximum Size | 0 (MB) | Skip usenet and torrent releases larger than this. 0 is no limit |
| RSS Sync Interval | 15 (minutes) | How often RSS is polled. 0 turns RSS sync off. Follow each indexer's own rules |

When an indexer has its own **Minimum Age**, **Retention** or **Maximum Size**, the stricter of the two limits applies. **Minimum Age** can be at most 525600 minutes, which is a year. None of the limits can be negative.

The limits cover automatic searches and RSS syncs. When the wait of a [delay profile](/en-au/settings/profiles/#delay-profiles) ends, size, retention and the Minimum Age are checked again. When a limit rules out a release that matches a book you want, the log of the search or sync names the release and the limit. When an RSS sync finds a release for a wanted book that is too young, it waits in the Queue and is grabbed once it is old enough, even if the feed no longer lists it. If you raise the Minimum Age while it waits, it waits until it reaches the new one. Lowering it doesn't shorten the wait. When a delay profile applies too, the longer of the two waits counts. An automatic search skips a release that is too young instead. While a **Minimum Age** is set, a usenet release without a readable date is always skipped. The limits don't stop you from grabbing a release yourself in **Interactive Search**.

**Freeleech Only** on an indexer limits automatic searches, RSS syncs and held releases to releases whose download the indexer says doesn't count. A release it says nothing about counts as not freeleech, and so does one that is only partly free. For a held release, the indexer's latest answer counts. **Interactive Search** still lists every release and grabs the one you pick. It marks the free ones **Freeleech**, whether this setting is on or not. A Prowlarr sync leaves the setting as you set it.

After a break, such as an outage, an RSS sync reads each feed back to the last sync, up to 10 pages for each indexer. A Torrent RSS feed has only one page. Each page counts as one request toward the indexer's limit. When it can't get that far, the task and its log name the period that may have been missed, so you can search for your wanted books. When a later page fails, the next sync tries again. A feed without dates is read only one page deep, so nothing tells you when releases were missed. An indexer's first sync also reads only the newest page and grabs nothing from it.

When an RSS sync finds a release for a book while ABM is sending another one for it, the new one waits in the Queue. ABM grabs it if the other one fails, and drops it if the other one goes through. While ABM [can't tell](/en-au/using/activity/#when-a-grab-is-cut-off) whether the other one arrived, it stays in the Queue.

After an indexer was down, the next RSS sync looks back to the last one that read its feed, so releases from the outage are still picked up as long as the feed lists them.

An RSS sync stopped from [Tasks](/en-au/system/tasks/) leaves the indexer it was reading to be read again on the next sync.

If you know Sonarr: it is the same split between RSS, automatic and interactive search per indexer.

## Deleting an indexer

Deleting an indexer also removes its releases that were never grabbed, its pending grabs and its held releases. Downloads already sent to a client keep their book. Any enabled [release profile](/en-au/settings/profiles/#release-profiles) limited to that indexer is turned off, and the delete confirmation names those profiles. This is the same whether you delete one indexer, several at once, or Prowlarr removes it.
