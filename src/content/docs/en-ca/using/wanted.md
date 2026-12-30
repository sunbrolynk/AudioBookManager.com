---
title: Wanted
description: Missing books and books below their quality cutoff.
---

**Wanted** has two pages.

## Missing

Monitored books with no files. A book goes on Missing or Cutoff Unmet by its files, the same as its status badge, so no book is on both. The Status filter and sort on both pages go by the badge too. Per row: **Auto Search**, **Interactive Search**, **Manual Import**, **Unmonitor**.

![Wanted, Missing: monitored books that have no files yet](../../../../assets/docs/wanted-missing.jpg)

- Auto Search asks every enabled indexer whose [tags](/en-ca/settings/indexers/) allow the book and grabs the best release that the profiles and the [indexer limits](/en-ca/settings/indexers/#options) allow.
- Interactive Search lists releases from the indexers whose tags allow the book, so you choose. When tags rule out every indexer, it says so instead of showing no releases. A pick from here counts as a manual grab. After you grab a release, it says where it was sent, or one of these with the reason:
  - **Grab not sent yet**: the grab waits in the [Queue](/en-ca/using/activity/#when-no-download-client-can-be-reached), or ABM is already sending that release.
  - **Grab sent but not answered yet**: the download client may have it but [hasn't said so](/en-ca/using/activity/#when-a-grab-is-cut-off). ABM keeps asking.
  - **Failed**: the grab ended.
- Manual Import points ABM at files you already have.

ABM also searches missing books on its own. Releases are held by the delay profile before grabbing. See [Profiles](/en-ca/settings/profiles/).

## Cutoff Unmet

Downloaded books whose quality is still below the cutoff of their profile ("Upgrade Until"). **Search All Cutoff Unmet** searches them. Only a copy that ranks above the one on disk is grabbed.

![Wanted, Cutoff Unmet: books whose files are below their profile's cutoff](../../../../assets/docs/wanted-cutoff.jpg)

**Media Management > Quality Upgrades** can run this search for you: **Automatic Upgrade Search** (on by default) every **Upgrade Search Interval** (24 hours by default). See [Media Management](/en-ca/settings/media-management/).

If you know Sonarr: this is the same idea as Wanted > Cutoff Unmet, with a ladder of formats (M4B, MP3 and so on, single or multi-file) in place of resolutions.
