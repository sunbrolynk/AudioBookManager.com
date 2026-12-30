---
title: Connect
description: Notifications, media servers and custom scripts.
---

**Settings > Connect** sends events to other places. It is called Connect, as in Sonarr.

## Agents

**Notification Agents**: Discord, Slack, Telegram, Pushover, Pushbullet, Simplepush, ntfy, Gotify, Notifiarr, Email, SendGrid, Webhook and Apprise. **Media Servers**: Jellyfin and Emby. **Other**: Custom Script. Audiobookshelf is not a Connect agent.

## Events

Each connection chooses which events fire it.

On Grab, On Import, On Upgrade, On Conversion, On Health Issue, On Health Restored, On Task Failed, On Application Update, On Grab Failed, On Import Failed, On Download Failed, On Conversion Failed, On Import List Synced, On Import List New Items, On Audible Download Done, On Audible Download Failed.

On Import fires when a completed download is imported, when Manual Import imports a book, when an Audible download finishes and is added, and when Library Import imports a book from outside every root folder. A joined row in Library Import fires it too when any of its files sits outside the root folder its folder is in. A completed download that replaces the book's whole copy with one that ranks higher fires On Upgrade instead. Any other replace, such as a part sent again, fires On Import. Scans never fire it, and neither does adding books that are already in a root folder. See [Library Import](/en-gb/library-import/).

When several releases for a book fail in one automatic search, RSS sync or check of held releases, On Grab Failed fires once for that book. It doesn't fire when a release was grabbed for the book in the end, or when you no longer want the book by then.

## Per connection

| Field | Effect |
|---|---|
| Name, Enable | Label, required, and on/off |
| Include covers | Attach the book cover when the agent can |
| Tags | Fire only for items with a matching tag |
| Conditions | AND-ed rules on fields such as author or size. A malformed condition passes rather than silencing an alert |
| Priority | Where the agent supports it |

**Test** sends a test message. **Test All** tests every connection.

## Custom messages

A custom message rewrites the text for an event. Pick a **Format**, a **Cover** (Auto uses the book cover, None, or a Custom URL), write the **Title** and body, and click a variable to insert it. The default template for each event is a starting point. If every variable on a line of the body is empty, that line is left out, so a book with no quality won't show a bare "Quality:" line. The preview shows the result, and you can send a test through a connection. A custom cover URL has to be a public address; one on your LAN is refused.

`{description}` is the book's full description as plain text on one line, cut to 500 characters. A book without a full description sends its short one. A message in the Email format also carries a plain-text copy for mail apps that don't show HTML, which keeps its lines, list items and table cells apart.

Any other variable with several lines, such as a long `{error_message}`, keeps them in the message body. In a title, an email subject and the separate fields sent to webhooks and scripts, a space takes the place of each line break.

`{region}` is the code of the book's Audible store, such as `us`. A book with no store saved uses your home Audible store (`us` by default), in messages and in conditions.

## Gotchas

- Secrets such as tokens are stored encrypted, blank on edit, and kept when left blank. Changing the destination needs them re-entered.
- A failed-task alert about a metadata outage goes out once per outage, not once per failure, and a scheduled run never sends one.
- Webhook headers are a JSON object and stored as a secret.
