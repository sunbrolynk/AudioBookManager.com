---
title: Calendar
description: Upcoming releases and an iCal feed.
---

**Calendar** shows release dates of the books ABM knows about, colored by status. Views are month, week, forecast, day and agenda. The week starts on **First Day of Week** and the week view's headers use **Week Column Header**, both from [UI settings](/settings/ui/); the Calendar has no start-of-week or time format option of its own. A failed load shows an error with a Retry button instead of an empty month. A book that was downloaded but has no files left shows as Missing Files, the same as in the Library, and the legend has its colour.

![The Calendar in month view: upcoming and recent releases with their covers and status](../../../assets/docs/calendar.jpg)

![The Calendar on a phone, as an agenda list](../../../assets/docs/phone-calendar.jpg)

## Coming soon and recent

The Dashboard's Coming soon covers today through the next 14 days, counting today as the first day, and recent mirrors it looking back. Books come from your library and from the series and author catalogs, and only monitored books are listed. Each book appears once, even when it shows up in more than one of them. Editions of the same title by the same first author releasing on the same date are collapsed into one row: the copy in your library wins, then the edition in your preferred language. A book with no title or no author is never merged with another. No book is hidden because of its language.

## Options

In month view, each day lists every book releasing on it and grows to fit them. Click a day's date to open that day in the day view.

The **Calendar Options** button offers: show one-line entries on any day with two or more books instead of from three, color the whole event with the status color, and show author and series information. **Collapse Books** is on by default and only changes how month view draws a day's books, never which books it lists. With it on, a day with more than one book shows each as a one-line entry. With it off, a day shows full cards for up to two books and one-line entries from three on.

You can also build a custom filter for the calendar. See [Custom filters](/using/library/#custom-filters).

## iCal feed

Subscribe from a calendar app with the feed URL (copy it, or use **Subscribe in Calendar App**). Options:

- **Include Unmonitored**: include unmonitored books in the feed.
- **Show as All-Day Events**: events are all-day.
- Tags: the feed then contains only books with at least one matching tag.

The feed URL carries your API key as `apikey=`, which is how a calendar app gets in without signing in. It works from outside your network when the calendar app can reach ABM. Anyone with the URL can use ABM's API, and the Calendar page warns about this: a cloud calendar such as Google holds the URL on its servers. Subscribe only from an app you trust, or keep the feed on your own network. If a URL leaks, regenerate the key under **Settings > General > Security**, then copy the subscribe URL again, because the old one stops working. See [Security and sign-in](/settings/security/).
