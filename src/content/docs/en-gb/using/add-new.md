---
title: Add New
description: Search for a book and add it as wanted.
---

**Library > Add New** searches Libex for books and adds the ones you pick. The search matches title, author, series or an ASIN. A **Title** search first lists **Best matches**, Libex's best matches for what you typed. The title results follow, without the books already listed there, 50 at a time. The next 50 load as you scroll, or with **Load more**, until Libex has no more, up to 500.

## Languages and stores

Books in a language you haven't picked under [Languages and Regions](/en-gb/settings/media-management/#languages-and-regions) are left out of the book results. Author and series results aren't filtered. When some books are left out, **Show N books in other languages** shows them, and **Hide books in other languages** hides them again. Showing them lasts for that one search: a new search or mode hides them again. A lookup by ASIN is never filtered, and neither is a book already in your library. A page of results can come back with every book left out while more pages follow, so keep scrolling or show them.

Every search covers the home Audible store and each store added under **Also Search These Audible Stores**, at once, in every mode. A book found in more than one store is listed once. While more than one store is searched, each result carries a store label, such as US or UK. If a store can't be reached, the other stores' results still show, with a note naming the store that failed and why. With [Local Storage](/en-gb/metadata/control/#local-storage) on, its saved books show too, and the note still names it. Adding a book found in another store fetches its details from that store.

## What adding does

An added book becomes **Wanted** in the root folder and quality profile you chose, and ABM starts searching for it according to the monitor setting. Adding a book that is already in the library is detected by ASIN only. A different edition of the same title is a different ASIN.

## The book's description

The Add dialog shows the book's description with its formatting from Libex: paragraphs, bold, italics and lists. It does so whether you add from this search, [Discover](/en-gb/using/discover/), the [Calendar](/en-gb/using/calendar/), a series' missing books or the [Audible library](/en-gb/audible/). A series shows its own description, formatted the same way.

## Author and series search

The search has modes for Title, Author, Series, Books by author, Books in series and ASIN. Author and Series find authors and series themselves; Books by author and Books in series find books. Adding an author or series builds its catalogue and adds its books as wanted according to **Monitor**:

| Monitor | Adds |
|---|---|
| All Books | Every book, including ones not released yet |
| Future Books | Only books not released yet |
| Missing Books (default) | Books you do not own |
| None | The catalogue only |

Books in a language you haven't picked are skipped, and the task's result says how many. Books in your library aren't affected, so **All Books** still monitors one in any language.

You also pick the root folder (not asked when you have only one), the quality profile, and whether books that appear later are added too (**Monitor New Books**). That is on by default for a series and off for an author. New books it finds go to the series' root folder, else the author's, else the default. See [Media Management](/en-gb/settings/media-management/#where-new-books-go). An author or series already in your library shows "In Library" with an **Add missing books** action.

With **Start search** ticked, adding an author or series also searches the books it selects that are already in your library, still wanted and not already downloading, so an add that was cut short or repeated does not leave them unsearched. Automatic searches skip a book that already has a download in flight.

The add runs as a background task, and its progress shows under Running in the [Notification Center](/en-gb/system/notifications/). If the task cannot be queued, **Add missing books** fails with "Could not queue the task." instead of reporting that books are being added. If a book, author or series is saved but its follow-up catalogue fill doesn't start, a warning says so. Add all shows a warning when some books fail, and records each book's reason in the [Notification Center](/en-gb/system/notifications/).
When every book it would add is on the [exclusion list](/en-gb/settings/import-lists/#exclusions), it warns that no books were added and says how many are on the list.

## If search returns nothing

A search that gets no answer from Libex fails with an error rather than an empty list. See [Troubleshooting](/en-gb/troubleshooting/#the-metadata-source-is-unavailable).

## A book Libex doesn't have

Search, ASIN lookup and Add New can't find a book that has been delisted from Audible, whichever metadata source you use (Built-in, Hosted or Self-hosted). With [Local Storage](/en-gb/settings/metadata/#local-storage) on (it's off by default), a copy of the book ABM has saved still shows, marked **Local Storage**, and a lookup by ASIN marks it **Local Storage · Delisted?**. A live answer from Libex carries no badge. Without a saved copy, such a book can't be added this way, but one you own still comes in through the [Audible library sync](/en-gb/audible/#sync). Books that were never sold on Audible (no Audible ASIN) can't be added.
