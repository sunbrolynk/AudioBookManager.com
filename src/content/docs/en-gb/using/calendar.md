---
title: Calendar
description: Upcoming releases and an iCal feed.
---

**Calendar** shows release dates of the books ABM knows about, coloured by status. Views are month, week, forecast, day and agenda. The week starts on **First Day of Week** and the week view's headers use **Week Column Header**, both from [UI settings](/en-gb/settings/ui/); the Calendar has no start-of-week or time format option of its own. A failed load shows an error with a Retry button instead of an empty month. A book that was downloaded but has no files left shows as Missing Files, the same as in the Library, and the legend has its colour.

![The Calendar in month view with Collapse Multiple Books on: upcoming and recent releases, each with its status colour](../../../../assets/docs/calendar.jpg)

![The Calendar on a phone, as a day-by-day list](../../../../assets/docs/phone-calendar.jpg)

## Coming soon and recent

The Dashboard's Coming soon covers 14 days, today included. In the API, `GET /api/calendar/recent` looks back from today the same way. Books come from your library and from the series and author catalogues, and only monitored books are listed. Each book appears once, even when it shows up in more than one of them. Editions of the same title by the same first author releasing on the same date are collapsed into one row: the copy in your library wins, then the edition in your home language. A book with no title or no author is never merged with another. A catalogue book in a language you haven't picked under [Languages and Regions](/en-gb/settings/media-management/#languages-and-regions) is left out of the Calendar and the iCal feed, and there is no control to show it. A book in your library, and one with no language listed, always shows.

## Options

In month, week and forecast views, every book shows as the same event: its title with the status colour on its edge, and its author and series under it when **Show Book Info** is on. A day grows to fit every book releasing on it. Click a day's date in any of these views to open that day in the day view, the full page with each book's cover, narrator and runtime. The agenda shows them too. On a phone, every view is a list of days instead, and the options below work there too.

The **Options** button offers:

- **Collapse Multiple Books** (off by default): books from one series releasing on the same day share one event with the series name, their positions (such as #1-#3) and one status. The event shows **Downloaded** only when every book is downloaded, **Downloading** when any book is downloading, and **Unmonitored** when none is monitored. Click its arrow to see the books one by one. The day view and the agenda always list each book.
- **Show Book Info** (on by default): show the author and series under each title.
- **Full Color Events** (off by default): colour the whole event with the status colour instead of only its edge.

You can also build a custom filter for the calendar. See [Custom filters](/en-gb/using/library/#custom-filters).

## One event per book

A book in your library shows only as your own, on its own release date. When it has none, it shows on the date its series' or author's catalogue gives, and that date isn't saved to the book. If the two disagree, the series catalogue's date is used. The Calendar never offers to add a catalogue release with the same ASIN, even when your copy is unmonitored, has no release date or has a different one. A library book with no date in either place doesn't show at all, and an unmonitored one shows only with a filter that includes unmonitored books.

Audible sometimes lists one recording twice under different authors. Two listings with the same title and release date show once when they share an author and have the same narrators, language and length. Lengths within 2% or 3 minutes, whichever is more, count as the same.

The Dashboard's Coming soon and the iCal feed follow the same rules.

## iCal feed

Subscribe from a calendar app with the feed URL (copy it, or use **Subscribe in Calendar App**). Options:

- **Include Unmonitored**: include unmonitored books in the feed.
- **Show as All-Day Events**: events are all-day.
- **Tags**: only include books in your library that have at least one of these tags. Type tag names separated by commas or spaces; upper and lower case don't matter. Leave it empty to include everything. Releases from series and author catalogues have no tags, so they are left out when you fill this in. If no book has a matching tag, the feed is empty.

The tags are part of the feed URL. If you change them here, copy the URL again. If a tag is renamed through the API, type its new name here and copy the URL again, because the old name no longer matches.

The feed URL shows dots in place of your API key until you press the eye button. **Copy URL** and Subscribe always use the full link.

The full link carries your whole API key as `apikey=`, which is how a calendar app gets in without signing in. It works from outside your network when the calendar app can reach ABM. Anyone with the URL can use ABM's API, and the Calendar page warns about this: a cloud calendar such as Google holds the URL on its servers. Subscribe only from an app you trust, or keep the feed on your own network. If a URL leaks, regenerate the key under **Settings > General > Security**, then copy the subscribe URL again, because the old one stops working. See [Security and sign-in](/en-gb/settings/security/).
