---
title: Tags
description: Tags and auto-tagging rules.
---

These are ABM's labels, not the details stored in your audio files.

**Settings > Tags** manages tags and **Auto Tagging**.

## Tags

A tag is one word: lowercase, no spaces, no commas, up to 100 characters. Entering `Sci-Fi` makes `sci-fi`. Only books carry tags: the edit dialog of an author or series tags the books it already has in your library, not ones added later. Tags are matched by the calendar's [iCal feed](/en-ca/using/calendar/#ical-feed), indexers, delay and release profiles and Connect agents. An [import list](/en-ca/settings/import-lists/) puts its tags on the books it adds.

If you know Sonarr: tags work the same way. A profile with a tag applies only to things carrying it.

## Auto tags

An auto tag is a rule that applies tags to books that match.

| Field | Effect |
|---|---|
| Name | Label. Required |
| Enable | On or off |
| Remove Tags Automatically | When a book stops matching, take the tags off |
| Tags | What to apply |
| Conditions | What a book must match. Each can be negated or required |

Condition types: Genre, Monitored, Language, Root Folder, Status, Tag, Year (range), Series Type, Author (contains), Narrator (contains), Runtime in minutes (range), and Rating (range). Status goes by what the book's badge shows, so a book with files counts as downloaded, and a downloaded book whose files are gone counts as missing files.

**Apply** runs selected rules now. Rules also run when books change.

## Tags and Audiobookshelf

ABM's tags stay in ABM. ABM never writes them into your book files, including the `metadata.json` it writes for Audiobookshelf, and never sends them to Audiobookshelf. Tags you set in Audiobookshelf are separate: ABM doesn't read or change them, and nothing ABM writes clears them when Audiobookshelf scans.

I recommend managing tags in ABM only. If you also keep tags in Audiobookshelf, the two sets stay separate, and keeping them in step is up to you.

## Gotchas

- A tag can't be deleted through the API while an import list, indexer, notification, release profile or delay profile uses it. The answer names what does.
- Deleting a tag or removing a root folder also deletes every auto-tag condition that names it. A rule with other conditions keeps running on those. A rule left with no conditions, or with no tags to apply, is deleted too.
- A rule that still refers to a tag or root folder that no longer exists is skipped entirely, in both directions, so a broken rule never mistags or strips tags.
- **Remove Tags Automatically** takes off only the tags the rule itself applies, including one you or an import list put on the book.
- Tags are renamed through the [API](/en-ca/system/api/). That also renames them on the import lists, indexers and Connect agents that use it.
