---
title: Troubleshooting
description: Fixes for the problems you are most likely to hit.
---

## Files left by an interrupted import (.abmstage)

An import first stages every file next to its final name, then swaps them in once all of them have arrived. If something fails, ABM puts back what it moved. If it cannot put a part back, that part stays in the book's folder as a hidden file ending in `.abmstage`. It can be the only copy, so ABM keeps it and the error names it. A new file can also stay under its real name, such as when Manual Import or Library Import copied it and the file it was copied from is already gone. The error names that one too.

If ABM is stopped, crashes or loses power while it replaces a book's files, the next start finishes the job before any import runs. The app log names every file it could not settle. What happens depends on how far the replace got:

- **The new copy was already saved to the library.** It is kept, and the old files go to the recycle bin, or are deleted for good when the bin is off. If an old file can't be removed, or the recycle bin is on but can't be used, the old file is kept and ABM tries again at the next start.
- **A new file is missing, or isn't the size the library recorded.** The old files are kept. Any that were already moved aside stay as `.abmstage` files you recover as below.
- **The new copy was not saved to the library.** The old files go back on their own names, and the new files go back where they came from. New files that were copies whose original is still there, or an Audible download, are removed.
- **A file can't go back.** An old file stays as an `.abmstage` file. A new file is kept when its old place now holds a different file, or one ABM can't check, as an `.abmstage` file if ABM had already taken it off its name. ABM tries again at each start, or you recover the file as below. The same goes for a replace that fails while ABM is running, as long as the record of that replace was saved; the log says which.
- **A new file is in neither its old place nor its new one.** It is named in the log, unless it was an Audible download.
- **A file changed since then,** such as one a later import put on the same name. It is left alone.
- **A folder is missing at start,** such as a share that isn't mounted yet, or the drive or ABM's database reports an error. ABM leaves that replace alone and tries again at the next start.
- **The drive can't save the library's record of an import.** The old files stay as `.abmstage` files until ABM next starts. That start removes them, or puts them back if the record was lost.
- **The record of a replace is damaged.** It is named in the log at every start and kept in `/config/swap-journal` with a `.failed` ending.

While any `.abmstage` file is in a book's folder, ABM refuses to import into that folder, so a later import can't be undone when ABM next starts. That covers completed downloads, Audible downloads, Manual Import, and Library Import adding files to a book you already have. In a Manual Import only that book's files fail, and the rest carry on. An empty `.abmstage` name ABM reserved and never filled doesn't count, and neither do the files of an import that is still running. The import stops with this message, followed by the names of the files in the way:

> Files left by an interrupted import are in the way. Recover or remove them, then retry:

To recover:

1. Check the app log for the file or its folder. After a completed download, **Activity > History** names the file too. If either says the files are kept for the next start of ABM, or that the next start tries again, restart ABM and don't move or delete them by hand. If the file is gone afterwards, go straight to step 4. If it is still there and every folder and share it needs is available, ABM can't put it back by itself, so carry on with step 2 even if the log says it will try again.
2. Find the file named in the error. If it kept its real name instead of ending in `.abmstage`, check that it plays and copy it somewhere outside the book's folder before you delete or import anything, because it can be the only copy. Then go to step 4.
3. Move it back into the download, or into the book's folder under its real name. Or delete it if you do not need it. It can be the book's old copy, so check first that the files the book has now play. It can also be a copy that was cut off partway, so check that it plays before you move it back.
4. Retry the import.

## Everyone is asked to sign in behind a reverse proxy

:::caution[Not recommended]
I don't recommend putting ABM on the internet, the same advice the Servarr apps give. Reach it from outside through a VPN such as WireGuard or Tailscale. If you proxy it anyway, the guide is here: [Reverse proxy](/en-au/guides/reverse-proxy/).
:::

Without `TRUSTED_PROXIES`, a request that carries forwarding headers is never treated as local, so it has to sign in. This is on purpose.

1. Set `TRUSTED_PROXIES` to your proxy's address, for example `172.20.0.5`. A proxy on the same host needs `127.0.0.1`.
2. Make the proxy send `X-Forwarded-For` or `X-Real-IP`. nginx proxy manager, Traefik and Caddy do by default.
3. Restart ABM.

The app log says which it is:

- "carries reverse-proxy headers, but ... is not in TRUSTED_PROXIES": add the proxy to `TRUSTED_PROXIES`.
- "... is in TRUSTED_PROXIES but didn't name a client address": configure the proxy to send `X-Forwarded-For` or `X-Real-IP`.

The opposite case: a proxy that sends no forwarding headers looks like a local client. ABM notices, makes that address sign in and shows a Reverse Proxy warning on System > Status. Make the proxy send `X-Forwarded-For`, or set Authentication Required to Enabled. If the address isn't a proxy, clear it under Settings > General > Security. See [Security](/en-au/settings/security/#reverse-proxies).

## A script, app or tool gets 401 from the API

Every API call needs the API key, including from your own network and when signed in. A login token or the local-address setting doesn't get a tool in. Give it the key from **Settings > General > Security**, as `X-Api-Key` or `?apikey=`, then test with `GET /api/system/status`. Prowlarr and other tools already using the key are unaffected.

## A page stays blank or shows errors after updating

Reload the tab. An open page from before the update does not have the API key yet. A Library Import page left open from before the update can't save its changes until you reload it. If you proxy ABM, also pass `/initialize.json`, `/media-cover/`, `/backup/` and `/logfile`. See [Reverse proxy](/en-au/guides/reverse-proxy/).

## My calendar subscription stopped updating

The subscribe URL carries the API key, so regenerating the key makes the old URL stop working. Copy the URL again from the Calendar page and resubscribe.

## Live updates don't connect behind a proxy

Make sure the proxy passes websocket upgrades, the `Sec-WebSocket-Protocol` header and the original `Host` header. If it can't pass `Host`, add ABM's public address to **CORS Allowed Domains** in **Settings > General > Security** and restart ABM. See [Reverse proxy](/en-au/guides/reverse-proxy/).

## Covers disappear, or the page misbehaves behind a proxy

The Content-Security-Policy header only allows HTTPS cover images. Check the browser console for violations. Serve covers over HTTPS, or set `SECURITY_HEADERS_CSP_ENABLED=false`.

## A large request returns 413

Raise `MAX_REQUEST_BODY_BYTES`. A reverse proxy can also enforce a lower limit and answer 413 itself.

## The metadata source is unavailable

Adds, searches, refreshes and Discover need the metadata source. When ABM can't get an answer, the error names the source and the real reason, for example that the VPN is down, instead of showing an empty list. Causes: the source is down, or ABM's connection can't reach it. A refresh, import or sync over many items stops when ABM has no usable connection to the source, or your home store limits or refuses its lookups, with one notification per kind of outage. In a refresh or sync, a single timeout only skips that item. In an import, once a store times out or is too busy to answer one book's own lookup, its other rows get no lookup of their own, so any still without details fail too. In a refresh, import or sync, any other Audible store that limits or refuses ABM's lookups costs only its own books, series, authors and Audible accounts. See [What a refresh changes](/en-au/metadata/control/#what-a-refresh-changes).

1. Check the [ABM status page](https://status.audiobookmanager.com) and the [Libex status page](https://status.libexdb.com) to see whether it is down for everyone.
2. Check that the container can reach the internet, and that a connection is chosen under **Settings > Network**, and that the proxy there is right if you use one.
3. Try again after a minute.
4. Meanwhile, **Manual Import** still works for books already in your library. With [Local Storage](/en-au/metadata/control/#local-storage) on, you can also add a book it has a saved copy of.

A background task that hits an outage fails with the reason. It is retried by itself, up to six times or for six hours, whichever comes first.

## A refresh changed a book's details

Title, description, authors, narrators and similar fields come from the metadata source, and a refresh applies what it now says. ABM has no way to edit them by hand. What you control is the cover (lockable), which files are written, tags, and whether refreshes write sidecars and tags. See [Your metadata, your control](/en-au/metadata/control/).

## A book shows Missing Files

The book was downloaded but its files are not where ABM looks. Check the mount and permissions, then run **Refresh & Scan**. When its folder cannot be read, the refresh leaves the book's files alone and says why. A library scan does the same, and its task shows as **Completed with errors** and lists the reason.

## Imports stop with "Files left by an interrupted import"

See the `.abmstage` section above.

## Downloads finish but never import

The message on the import says what is wrong, and names the folder as ABM sees it:

- **"ABM can't reach" the folder.** ABM doesn't have it at that path. Mount the downloads folder in ABM at the same container path the client uses, for example `/path/to/downloads:/data/torrents`, or add a [remote path mapping](/en-au/settings/download-clients/#remote-path-mappings).
- **"ABM has no permission to read" the folder.** The folder is there. Give the user ABM runs as access to it.
- **"ABM can't read" the folder.** The folder is there, but the disk or share it is on gives an error. Check that disk or share.
- **"ABM can read" the folder, but the download or its files are not there.** ABM most likely sees another folder at that path than the client does. Check that the volume is the folder the client saves to, or add a mapping.
- **"No audio files in" the download.** ABM found it, but there is no audio in it. Remove it and pick another release.
- **"Could not read from the download client which files the download has".** ABM needs the torrent's file list from the client and didn't get it. Check that the client is running. ABM tries again by itself.

An unreadable subfolder blocks the whole download until its permissions are fixed. ABM checks such a download again every cycle, so it imports once the path works. **Test** on any client except Blackhole can suggest the mapping it needs. A SABnzbd or NZBGet download that says other downloads share its folder needs the client set to save each download in its own job folder. A SABnzbd client that shows as unhealthy and refuses grabs is usually missing ABM's category; add it in SABnzbd under **Config > Categories**. See [Download Clients](/en-au/settings/download-clients/).

ABM also leaves a finished download alone when:

- You or another app added it to a client with no category, or outside the client's category. Set the category on the client in ABM and on the download, and it is imported within about a minute when it clearly matches a wanted book. With no category set, you can import it by hand from the [Queue](/en-au/using/activity/#queue).
- **Enable** is off under [Completed download handling](/en-au/settings/download-clients/#completed-download-handling). Import it by hand from the Queue.
- It is a torrent ABM imported before, and you deleted the book or its files since. Use **Import Now** or **Manual Import** on it in the Queue to have the book back.
- ABM isn't sure which book it is. The Import column on the Queue says why. Pick the book with **Manual Import**.

## Manual Import says ABM keeps its own files there

The message looks like "Can't import /data/book.m4b: the file is in /data, which holds /data/config, where ABM keeps its own files. Choose a file in another folder." ABM doesn't import a file from a folder that is, or holds, its config, database or a backup folder, or from one only ABM writes to, such as its logs or covers.

Keep your downloads in a folder of their own, such as `/data/downloads` beside `/data/config`. Move the file there and import it again.

## A grab says the release couldn't be fetched

ABM fetches the torrent or NZB file itself, so it has to reach the indexer, not only your download client. The message says what the indexer answered.

- ABM can't reach the indexer: check its address and the connection under **Settings > Network**. This also happens when only your download client's VPN can reach the tracker.
- The answer is something other than a torrent or NZB file: log in on the indexer's site and check whether you've reached its download limit.
- The address is on your home network and isn't the indexer's own: add that indexer to ABM directly.
- The release isn't at Prowlarr's own address and your client is a torrent Blackhole: turn **Redirect** off for that indexer in Prowlarr, or use another download client.
- Nothing shows that it is a Usenet release: a torrent indexer was added as Newznab. Add it as Torznab instead.

See [When the indexer doesn't hand over a release](/en-au/using/activity/#when-the-indexer-doesnt-hand-over-a-release).

## Docker cannot reach the metadata source or indexers

Check DNS and that a connection is chosen under **Settings > Network** before anything else. In Docker, ABM can only reach Libex and your indexers if the container can reach the internet.

## Audible downloads fail with "throttled"

Audible is refusing download licences for the account. This isn't an ownership problem, and the book is still yours.

If the error says to sign in to the account again, the account still uses an old device registration that Audible refuses licences to. Waiting won't fix it. On **Settings > Audible**, use Re-authenticate (Sign in again on a phone) on that account. Signing in again keeps its Audible library and your downloaded books, so don't delete the account and add it back. The account also shows a warning there until you sign in again.

If the error says to try again later, the account is up to date and Audible is throttling it for now. ABM holds attempts for that account for 48 hours, and the error shows when the hold ends. Nothing is sent to Audible in the meantime. Wait it out, or sign the account in again to start fresh.

Either way, the account's other downloads still waiting for a licence stop without asking Audible again. Running diagnostics sends nothing either. The download test just reports it.

## ABM refuses the redirect URL

The message "That isn't the exact address from the browser bar" means the address you pasted isn't exactly what the browser showed after sign-in. It must be https, on the exact sign-in host, with no port and no username or password. `https://www.amazon.com:443/...` is refused. Start the sign-in again and copy the whole address bar.

## ABM stops at startup saying a newer version upgraded the database

You started an older version of ABM against a database a newer version had already upgraded. ABM stops before touching the database, and the container log says "This database was upgraded by a newer version of ABM", with the database's revision. Run that newer version again. To go back to the older one, put back a copy of `/config` from before the upgrade, from your own backups. A [backup](/en-au/system/backups/) made in ABM can only be restored from inside a running ABM, and the older version won't start on this database. With a restart policy such as `unless-stopped`, Docker keeps restarting the container, and each start stops the same way.

## ABM stops at startup saying another Audiobook Manager holds the lock

Another copy of ABM is already running on the same database. ABM keeps a lock file next to the database, `abm.db.lock` in `/config` by default, and a second copy that finds it held stops before it upgrades the database or touches any tasks, so it never marks the running copy's tasks as interrupted. The container log names the lock file and the database. Stop the other copy, or point this one at its own `/config`. The lock ends when the copy holding it exits, even after a crash, so there is never a stale lock to delete and the file is safe to leave in place. It isn't part of a backup, and a restore doesn't need it. On a network share that refuses file locks, ABM logs a warning and starts without this check.

## Still stuck

Ask in the [ABM Discord](https://discord.gg/qeJRrM6AZ), [open an issue](https://github.com/sunbrolynk/AudioBook-Manager/issues), or email [support@audiobookmanager.com](mailto:support@audiobookmanager.com).
