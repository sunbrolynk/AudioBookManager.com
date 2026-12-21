---
title: Discover settings
description: Refresh schedule and scraping limits for the Discover catalogues.
---

**Settings > Discover** controls how the [Discover](/en-au/using/discover/) catalogues are filled.

## Refresh and catalogue status

Each catalogue (New Releases, Coming Soon, Audible Best, Recommended) has its own **Refresh** and **Clear** button, and the page shows how full each is.

## Schedule

| Setting | Effect |
|---|---|
| Auto Refresh | Refresh catalogues on a schedule |
| Frequency | Daily, weekly or monthly, with day and time. Day of Month is 1 to 28. Only used while Auto Refresh is on and Use CRON Expression is off |
| Refresh on Startup | Fill any empty catalogue when ABM starts |
| Use CRON Expression (advanced) | Run on a cron expression instead of the frequency, day and time. Only used while Auto Refresh is on |
| CRON Expression (advanced) | Five fields: minute, hour, day of month, month, weekday. `0 3 * * 0` runs on Sundays at 3 AM. Shown while **Use CRON Expression** is on. An expression that can't be read is refused when you save |

## Scraping

| Setting | Range | Effect |
|---|---|---|
| Pages to Scrape | 1 to 50 | Audible pages read per catalogue |
| Max ASINs per Refresh | 100 to 5000 | Books fetched from Libex per refresh |
| Batch Size | 10 to 900 | ASINs per Libex request. Larger is faster and may fail on some systems |

A value outside these ranges, or outside the schedule ranges above, is refused with HTTP 422 and nothing is saved.

The defaults live in the app and are not repeated here. Open the page to see them.

## Gotchas

Refreshes are skipped when Libex is not reachable, and logged once.
