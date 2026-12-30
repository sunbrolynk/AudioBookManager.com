---
title: Series tracking
description: Following a series so new books arrive as wanted.
---

A series in ABM is a catalogue: every book Libex knows in it, with the ones you own marked. It exists whether or not you own anything in it.

A series or author page leaves out the catalogue's books in a language you haven't picked under [Languages and Regions](/en-ca/settings/media-management/#languages-and-regions), unless you own them. **Show N books in other languages** shows them, and **Hide books in other languages** hides them again.

![A series page: every book in order with its position, status and rating](../../../../assets/docs/series-detail.jpg)

## Monitor New Books

Each series and author has a **Monitor New Books** choice, All or None. You set it in the [Add New](/en-ca/using/add-new/) dialog when you add one, and again from the same dialog for one already in your library. It starts at All for a series and None for an author. When a refresh finds a book that was not in the catalogue before, All adds it as wanted and None leaves it. All skips a new book in a language you haven't picked. The first time a catalogue is built nothing counts as new. In a series, a book ABM only knew from Local Storage counts as new once Libex has it, if it came out since you added the series or has no release date. The choice is saved on the series or author, and refreshes apply it. The series and author pages don't show it. A book on the [Import List Exclusions](/en-ca/settings/import-lists/#exclusions) is never added this way. The books it adds go to the series' root folder, else the author's, else the default root folder; see [Media Management](/en-ca/settings/media-management/#where-new-books-go).

## Filling gaps

Open a series and add its missing books. They enter as wanted with the profile and root folder you choose, and ABM searches for them like any other wanted book.

When Libex can't load every book in a series, ABM keeps the ones it could load. Until the whole list has loaded once, the series page says some may be missing, and adding the series, **Add whole series**, **Add Remaining** and **Complete Series** add the books it knows and say that some couldn't be loaded. Each refresh tries again, so add the rest later. If Libex can't be reached and the list comes only from Local Storage, they add no missing books and say so.

With **Monitor New Books** on All, a book that finally loads is added as a new release only if it came out since you added the series, or has no release date. An older one stays in the catalogue. The same goes for the books of a series Libex had none for at first. A book Audible has no record of doesn't count as missing.

## Status you see

The Series list shows how many of each series' books are downloaded, as `3/7 Books`, where the total counts the books in a shown language, the books with no language listed and the books in your library, with a colour for Downloading, Continuing, Complete or Missing Books. Its status and whether it's complete are counted the same way, and showing the books in other languages on the series page doesn't change them. Open a series to see each book's own status, where a downloaded book with no files on disk reads Missing Files.

## Gotchas

- A series you added by hand stays, even with no books, until you remove it.
- Box sets with a range position such as "1-7" sort after books with a real number when ABM has to pick a primary series.
- Books that share a position, such as two editions both numbered 1, are ordered by release date, older first, wherever books sort by series position. The older one gives the series its cover.
- Deleting a series also deletes the books it has in the library, after a confirmation that lists them. See [Library](/en-ca/using/library/#authors).
