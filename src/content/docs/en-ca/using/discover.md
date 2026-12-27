---
title: Discover
description: "Browse Audible catalogues ABM collects: coming soon, new releases, best and recommended."
---

**Discover** has four pages: **Coming Soon**, **New Releases**, **Audible Best** and **Recommended**. ABM fills them by scraping Audible pages and fetching each book's details from Libex, and keeps the result so browsing is fast.

![Discover, New Releases: books not in the library with cover, narrator, rating and description](../../../../assets/docs/discover.jpg)

![Discover, Coming Soon](../../../../assets/docs/discover-coming.jpg)

From any page you can add a book to the library. Recommended uses different genres each time it refreshes.

## Filtering

**Filter** offers All, Not in Library and In Library, plus your own saved filters. A filter covers the whole catalogue, so the book count and the pages are for the books it shows. When nothing fits, the page says "No books match this filter."

A custom filter can use Title, Author, Narrator, Series Name, Series Position, Year, Language, Publisher, Genres, Audible Rating, Runtime, Release Date, Released, Virtual Voice and Plans. A book has to match every condition. They work the same as on the [Library page](/en-ca/using/library/#custom-filters): capitals and accents don't matter, each author, narrator, genre and plan is matched on its own, and a book with no value for a field counts as "is not". A saved filter with a condition on any other field shows no books.

## Keeping it fresh

Refresh schedules and limits live in [Discover settings](/en-ca/settings/discover/). If a catalogue is empty, the page can refresh it for you once Libex is reachable.

## Gotchas

- The catalogues depend on Libex. If it is unreachable, refreshes are skipped and say why in the log.
- Discover shows what Audible lists. It says nothing about what your indexers carry.
