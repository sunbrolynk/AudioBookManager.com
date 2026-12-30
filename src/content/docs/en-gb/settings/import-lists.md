---
title: Import Lists
description: Pull wanted books in from an RSS feed.
---

**Settings > Import Lists** adds books automatically from outside sources.

## Sources

Every list is an RSS feed: an **RSS Link** you supply, with an optional **Website URL** and an optional **Cookie** for a feed that needs one. The website must be http or https.

With **Enable Automatic Add** on, a list adds the books in its feed that ABM can match, so pick a feed that only holds books you want.

## Per list

| Field | Effect |
|---|---|
| Name | Label. Required |
| Monitor | Whether books it adds are Monitored (the default) or Unmonitored |
| Auto-Download on Sync | On by default. Each sync searches for the books the list just added and sends what it finds to your download client. Only for a list that adds books monitored |
| Root Folder | Where they go. A new list starts on the default root folder. Must be one of your configured root folders. Picking any other folder with Browse Folders says so and keeps the root folder that was there. Refresh reloads your root folders and keeps the list's root folder while it is still one of them |
| Quality Profile | A profile, or Inherit (use default) |
| Tags | Put on every book the list adds, before its first search and notification. A new name becomes a tag when you save. A book already in your library keeps its own tags |

When the server refuses a save, the form shows its reason.

**Sync Now** on a list syncs it right away. A pop-up message says how many books it added and how many items it skipped, or gives the server's reason when the sync is refused. Only one import list sync runs at a time: starting another is refused with "An import list sync is already running.", and a scheduled one, or one started on [Tasks](/en-gb/system/tasks/), is skipped. Items the list couldn't look up, match or add are also listed in the [Notification Center](/en-gb/system/notifications/), each with its reason. If an Audible store other than your home store limits or refuses ABM's lookups during a sync, that store is left out for the rest of it, and the result names it.

## How feed items are matched

A feed item titled `Title By Author` is read that way. Any other title is read as a release name, author first: `Maren Ashcombe - The Ashen Court 01 - Bound by Salt [M4B]` is Bound by Salt by Maren Ashcombe, with tags such as `[M4B]`, `(Unabridged)`, `(2021)` and `64kbps` dropped.

ABM also reads the feed's own author field. A field made for the book's author, such as `author_name`, decides which book is added. If the title names someone else, ABM tries the field first, then the title's author. A general one, such as `author` or `dc:creator`, can hold whoever posted the item, so ABM only tries it first when the title names no author, and the title alone decides if it leads to no book. An author name with no Latin letters, such as a Japanese or Russian one, counts as a general one in either kind of field. If the feed gives an ASIN, ABM looks that up first and uses the book only when its title and author fit the item.

An item is skipped when your library already has a book with that title by the same author. When the book names no author, or the item has none in its title or a field made for the book's author, the title is enough. ABM looks every other item up in the metadata source. A book is added only when the match has the same title, compared on whole words, and the same author when the title or a field made for the book's author names one. A book found through a general field such as `author` has to be by the name in it. If there is none, the title alone is enough. A title in a script other than Latin, such as Japanese or Russian, matches a book with the same title and the same volume number. Anything else counts as unmatched in the sync's result, such as "Added 2 of 5 items, 3 unmatched", and the list adds nothing for it. The sync's log names each one with "No confident match". When a book was added but its series or author catalogue couldn't be filled, the sync names the book and the reason.

## Options

| Setting | Default | Effect |
|---|---|---|
| RSS Sync Interval | 12 (hours) | How often lists sync. 0 turns syncing off |
| Clean Library Level | Disabled | What happens to a book a list added once it is on none of your lists |

Clean Library Level choices: Disabled, Log Only, Keep and Unmonitor Audiobook, Remove Audiobook and Keep Files, Remove Audiobook and Delete Files. The last one deletes files. Pick it only if you mean it. Files it can't remove are named in an [Activity Log](/en-gb/system/activity-log/#files-a-delete-left-on-disk) entry.

Cleaning only touches books that an enabled list added. A book you added yourself, or one from a list you disabled or deleted, is left alone. It runs once, at the end of a sync of every enabled list: the scheduled one, **Run Now** on [Tasks](/en-gb/system/tasks/), or **Import List RSS Sync** on the [Library](/en-gb/using/library/) or the [Calendar](/en-gb/using/calendar/). **Sync Now** on one list never cleans.

A book is kept while any enabled list still has it. ABM goes by the book each feed item was matched to, by an ASIN the feed gives, and by the title a book had when a list added it, so renaming a book doesn't matter. That title comes from the book's history, so it is lost once **Book History Retention** on the [General](/en-gb/settings/general/) page removes it. ABM then keeps the book as long as any item on an enabled list has a similar title or the same author. When an item's title alone leads to no book that was already in your library, ABM keeps every book that could be it: a book with a similar title or the same author. An item whose title names no author keeps every book. An item stops holding other books back once its own book is in your library. When the feed of a list that adds books gives an author or ASIN in its own field, ABM also searches by the title alone before cleaning, and keeps the book that search leads to. A kept book is looked at again on the next sync.

If you stop the sync during the cleaning, the books already handled stay that way and the rest are left as they are. The task's result says how many books were handled.

Nothing is cleaned when you stop the sync before the cleaning begins, when Clean Library Level was **Disabled** or couldn't be read as the sync began, or when an enabled list:

- couldn't be read, is waiting after earlier failures, or was skipped because its folder is no longer a root folder;
- has no items in its feed, or an item with no title or link;
- had a search that failed, or that only Local Storage could answer because Libex was down, or couldn't add any of its books;
- was enabled, or given another feed link, while the sync was going.

The sync's log says when the level was turned on too late, and names each list that held the cleaning back and why, the books it kept because it wasn't sure, and the feed items behind them. A sync you stopped before the cleaning names none. If the cleaning itself fails partway, the books the sync added stay, and the books it had already cleaned stay cleaned. With Remove Audiobook and Delete Files, the cleaning also stops, and deletes nothing more, when ABM can't read its [Media Management settings](/en-gb/settings/media-management/#gotchas). The sync's log shows the error, how many books it had handled and, if it failed on one, that book. So does the sync's result on [Tasks](/en-gb/system/tasks/) for a scheduled sync, or its [Activity Log](/en-gb/system/activity-log/) entry for one you started on the Library or the Calendar, whose pop-up message doesn't mention it.

The result of a scheduled sync, or one you start with **Run Now** on Tasks, also says how many books it cleaned, such as "2 books cleaned". With Log Only it counts none, since nothing changed.

## Exclusions

**Import List Exclusions** keeps a book out of everything ABM adds on its own. Each entry has an **ASIN**, **Title** and **Year**. The ASIN and title are required, and spaces before and after them are dropped. Use **Lookup ASIN** to fill them in. It searches the home store and every extra store you chose under [Languages and Regions](/en-gb/settings/media-management/#languages-and-regions). If none of them has the book, it says when one of them couldn't be checked. Only the ASIN is matched, so another book with the same title still comes in.

An excluded book is left out of:

- import list syncs;
- author and series refreshes with [Monitor New Books](/en-gb/using/series-tracking/#monitor-new-books) set to All;
- the books an author or series add brings in;
- a series page's **Add Remaining**, **Select to Add** and **Complete Series**, even for books you picked;
- **Add Series** in a book's add dialog, which leaves out every excluded book in the series, including the first;
- the [Audible library sync](/en-gb/audible/#sync);
- the retry of a failed Audible download.

An author or series add says how many books it left out as on the exclusion list.

Adding an excluded book yourself still works and takes it off the list. That covers adding a single book in Add New or Discover, adding one book from an author or series page, and adding or downloading one book from the Audible Library page. The Activity Log records the removal. A Library Import or Manual Import brings the book in and leaves it on the list.

## Gotchas

- A root folder a list adds books to can't be removed while the list uses it. Move the list to another root folder first. See [Root Folders](/en-gb/settings/media-management/#root-folders).
- A list whose folder is no longer one of your root folders says so on its card and in its edit form. The edit form starts with no root folder and can't be saved until you pick one. If the list adds books automatically, its sync skips it before fetching the feed, adds nothing and writes **List skipped** with the reason to the sync's log. While it is also enabled, the Notification Center raises one **Import list needs a root folder** item with an **Edit list** button that opens the list's edit form, and [System Status](/en-gb/system/status/) lists it as an error. The item clears when you pick a root folder, turn the list or its automatic adding off, delete the list or add that folder as a root folder. The list never falls back to the default root.
- A saved cookie is never shown again. Leave the Cookie field blank on edit to keep it. Changing the RSS link requires entering the cookie again, so it cannot be sent to a new address by accident. If the feed redirects to another address, the cookie isn't sent there or on any redirect after it. A saved RSS link shows only its site, like `https://tracker.example.com/***`, because the rest of the link can carry your passkey. Leave it as it is to keep the saved link, or enter the full link to replace it. A partly edited one is refused. If the app key changes and the link can't be read, the list says so and you enter the link again.
- Feeds from a tracker that doesn't let apps built with AI help connect to it are blocked. Saving a list whose RSS link or website is on a blocked site is refused with the reason, and a feed that redirects there is refused when it syncs. When ABM starts or restores a backup, it deletes any RSS list whose link or website is on one and writes each one it deletes to the [Activity Log](/en-gb/system/activity-log/). A list whose RSS link can't be read, such as after the app key changes, and whose website isn't on a blocked site can't be checked, so ABM keeps it and notes that in the [logs](/en-gb/system/logs/). Once the link can be read again, the next start deletes it if it is on a blocked site.
- RSS links are stored encrypted.
- The API accepts only `monitored` or `unmonitored` for Monitor.
- Lists fire the notifications On Import List Synced and On Import List New Items. See [Connect](/en-gb/settings/connect/).
- A tag can't be deleted while a list uses it. See [Tags](/en-gb/settings/tags/#gotchas).
