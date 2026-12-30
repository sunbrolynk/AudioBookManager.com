---
title: Profiles
description: Quality profiles, delay profiles and release profiles.
---

**Settings > Profiles** is one page with three sections. They answer three different questions about a release.

![Settings, Profiles: quality, delay and release profiles on one page](../../../../assets/docs/settings-profiles.jpg)

![Settings, Profiles on a phone](../../../../assets/docs/phone-settings-profiles.jpg)

## Quality profiles

A quality profile is a ladder of formats, worst at the bottom to best at the top. A rung is a format (M4B, M4A, MP3, FLAC, OGG, Opus, AAC, WMA) in either a single-file or multi-file form. Rungs can be grouped so they rank equally, and a rung can be switched off. Automatic searches, RSS syncs and held releases leave alone a release that ABM places on a rung that is off. A quality profile needs a name.

| Setting | Meaning |
|---|---|
| Upgrades Allowed | If off, ABM never searches for or grabs a better copy of a book that has files |
| Upgrade Until | The cutoff. Once this quality is reached, ABM stops upgrading |
| Grab off-ladder formats | Grab a format not on the list rather than skip the book |
| Default profile | The profile used when nothing more specific applies |

One profile is the default. A book uses, in order, its own profile, its primary series' profile, its primary author's profile, then the default. A profile in use cannot be deleted.

A search grabs a release for a book that has files only if the profile allows upgrades, the release's rung is on the ladder and enabled, the book is below its cutoff, and the new rung ranks strictly higher. A completed download, or an Audible download where you didn't choose to replace your copy, replaces what the book has only when it ranks higher, the book is below its cutoff and the profile allows upgrades. A copy at the same rung or lower is turned away as not an upgrade. See [Media Management](/en-au/settings/media-management/#importing).

If you know Sonarr: this is a quality profile where qualities are audio formats and file layout rather than resolution. Custom formats do not exist. [Release profiles](#release-profiles) cover similar ground.

There are no bitrate or size tiers: quality means format and file layout only. For a release, ABM takes the format from the indexer or the title and guesses the layout from the title (an M4B with no part or track numbers counts as single-file), then checks it again once the files are imported. The **Preferred Quality** on [Audible settings](/en-au/settings/audible/) is something else: the quality Audible downloads come in.

## Delay profiles

A delay profile holds a release back before grabbing, to give a better release time to appear.

| Setting | Meaning |
|---|---|
| Enable Usenet / Enable Torrent | Allow grabs from that protocol |
| Usenet Delay / Torrent Delay | Minutes to wait before grabbing a release of that protocol |
| Preferred Protocol | Which to prefer when both find a match |
| Bypass if Highest Quality | Skip the delay when a release already meets the profile's cutoff |
| Tags | The profile applies only to items with a matching tag |

When the delay is over, ABM checks the held releases against the size, retention and freeleech [limits](/en-au/settings/indexers/#options), your release profiles and the protocols the delay profile allows again, and grabs the best one that still passes, in the same order as an automatic search. Quality decides first, then the preferred terms, then the preferred protocol, then the indexer's priority, then seeders, age and size. If the indexer has no file for that one or refuses it, the next best gets its turn. One that got no turn stays held for the next check. A usenet release that is still younger than the **Minimum Age** is left out and keeps waiting, unless ABM grabs another one for the book first.

Delay profiles are shown as a table, as in Sonarr.

## Release profiles

A release profile adds rules on top of quality.

| Field | Meaning |
|---|---|
| Name | Required, and unique among release profiles |
| Enable Profile | On or off |
| Must Contain | The release must contain at least one term (case insensitive) |
| Must Not Contain | A release with any of these terms is rejected |
| Preferred | Terms that score a release up or down. Write `/regex/` to use a regular expression |
| Narration language | Restrict to a language |
| Indexer | Apply to one indexer, or any. Deleting that indexer turns the profile off and sets it back to any indexer, keeping its terms |
| Tags | Apply only to items with a matching tag |

Release profiles are shown as a table.

Unlike Sonarr and Radarr, every release profile has a name.

## Gotchas

- Profiles never delete files. They decide what to grab and what counts as an upgrade.
- Tags on a delay or release profile limit it to books that carry one of those tags.
