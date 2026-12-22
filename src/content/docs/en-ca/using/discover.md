---
title: Discover
description: "Browse Audible catalogues ABM collects: coming soon, new releases, best and recommended."
---

**Discover** has four pages: **Coming Soon**, **New Releases**, **Audible Best** and **Recommended**. ABM fills them by scraping Audible pages and fetching each book's details from Libex, and keeps the result so browsing is fast.

![Discover, New Releases: books not in the library with cover, narrator, rating and description](../../../../assets/docs/discover.jpg)

![Discover, Coming Soon](../../../../assets/docs/discover-coming.jpg)

From any page you can add a book to the library. Recommended uses different genres each time it refreshes.

Books in a language you haven't picked under [Languages and Regions](/en-ca/settings/media-management/#languages-and-regions) are left out, unless they're in your library. **Show N books in other languages** shows them, and **Hide books in other languages** hides them again. A custom filter on Language shows every language, and the filter decides.

## Keeping it fresh

Refresh schedules and limits live in [Discover settings](/en-ca/settings/discover/). If a catalogue is empty, the page can refresh it for you once Libex is reachable.

## Gotchas

- The catalogues depend on Libex. If it is unreachable, refreshes are skipped and say why in the log.
- Discover shows what Audible lists. It says nothing about what your indexers carry.
