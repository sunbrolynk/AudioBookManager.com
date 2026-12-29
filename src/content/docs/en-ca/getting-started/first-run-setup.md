---
title: First-run setup
description: The setup wizard on a new install, step by step.
---

On a new install, the first visit opens a setup wizard instead of the login page. It walks you through everything ABM needs, one step at a time. Once your account exists, the wizard keeps your place: if you leave or refresh before you finish, ABM brings you back to the step you were on the next time you open ABM, until you press **Go to Library** on the Finish step. An install that is already set up never opens the wizard. Every choice can be changed afterwards in **Settings**.

A chain of nine links runs across the top. Each link is one step, and the chain tells you where you are:

- **Done**: the step is finished.
- **Current step**: the step on screen.
- **Not started**: a step you haven't reached.
- **Later**: a step you passed without finishing, with **Skip for now** or by jumping past it. It stays waiting, and you can finish it from **Settings** whenever you like.

**Back** goes to the step before. **Continue** saves the step and moves on. Four steps, Audible, Audiobookshelf, Download client and Indexer, also have **Skip for now**.

Once your account exists, you can select any link in the chain, with the mouse or the keyboard, to go straight to that step. Account and the step you're on can't be selected. Jumping forward marks every unfinished step you pass over as Later, the same as **Skip for now**.

## 1. Account

Creates your login and signs you in. You choose a username and a password of at least 8 characters, and you type the password twice. Spaces around the username are dropped, and Basic can't use a username with a colon.

| Setting | Default | Effect |
|---|---|---|
| Authentication method | Forms (Login Page) | Forms uses a login page. Basic (Browser Popup) uses your browser's own sign-in prompt |
| Authentication required | Everywhere | Everywhere asks for sign-in from every address. Skip on local network lets devices on your home or office network in without signing in |

These are the same settings as on [Security and sign-in](/en-ca/settings/security/). The account is created when you press **Continue**. Once it exists, this step only confirms it.

## 2. Network

Network is the master switch. Metadata lookups, covers, Audible and most other internet traffic are blocked until you choose a route here, so the Metadata and Audible steps depend on it. **Continue** stays off until the route is complete. The step offers **Skip for now** only if its settings fail to load: it then shows the error with **Retry**, **Back** and **Skip for now**. You can also jump past it in the chain, and it then shows as Later. Until a route is chosen, that traffic stays blocked, and the Finish step shows Network as waiting.

| Choice | What you give ABM |
|---|---|
| Proxy | The proxy's type, hostname and port, and optionally a username and password. SOCKS4 is not supported |
| WireGuard | A `.conf` from your VPN provider, pasted or dropped in. If a tunnel is already saved, that one is used |
| Own VPN container | Nothing to enter. You tick a box saying all of ABM's traffic already leaves through a VPN or proxy container. ABM can't check this |
| Direct | Nothing to enter. You tick a box saying every service ABM contacts will see your own IP address |

**Continue** saves the route and then shows the **Public IP** check, so you can see the route works. **Change route** lets you pick again. These are the same settings as [Network](/en-ca/settings/network/).

## 3. Metadata

Choose where ABM looks books up. This comes before your folders because the first folder scan matches your books against it.

| Choice | What it means |
|---|---|
| Built-in | Libex runs inside ABM. No account and no extra service. It uses the route from the Network step |
| Hosted | ABM asks the public Libex instance at libexdb.com |
| Self-hosted | ABM asks your own Libex server. Enter its **Server URL**. **Test** checks it without saving |

There is also a **Local Storage** checkbox. It keeps a permanent local record of every book ABM looks up, searches, adds, imports or sees in Discover, and it works with all three sources. Once it is on, it can only be turned off in **Settings > Metadata**.

**Continue** saves the source, and turns Local Storage on if you ticked it. If the chosen source can't reach out yet, for example Built-in with no route chosen, the step says why. See [Choosing a metadata source](/en-ca/metadata/choosing-a-source/). If the step's settings fail to load, it shows the error with **Retry**, **Back** and **Skip for now**, and you can set the source later under **Settings > Metadata**.

## 4. Audible (optional)

Signs in to your Audible account so ABM can read your library. It goes through the route you chose on the Network step. If no route is chosen, or Audible traffic is blocked on it, the step says so and **Back to Network** takes you back. The sign-in itself is the same as on [Audible](/en-ca/audible/). Once you're signed in, the step shows the account and **Continue** is available.

You can **Skip for now** and connect Audible later under **Settings > Audible**.

## 5. Root folder

A root folder is where ABM keeps your books. Pick the folder your audiobooks live in, or where new ones should go. It should be the same folder your player (Audiobookshelf, for example) reads. You can browse the server's folders, and create a new one there. The folder you pick here becomes the default root folder. If you come back and pick a different folder while the default root folder holds no books, that root folder moves to the new folder in one step. It keeps its Audiobookshelf pairing, tag rules and Import Lists, and you can narrow it to a folder inside it, for example from `/data` to `/data/audiobooks`. If the new folder is refused, nothing changes. Picking a folder that is already a root folder makes it the default. Otherwise the new folder is added beside your other root folders, and none is removed. The step has no **Skip for now**, but you can jump past it in the chain, and it then shows as Later. You can add more roots later under **Settings > Media Management**.

## 6. Audiobookshelf (optional)

Connects ABM to your Audiobookshelf server, so ABM can keep it in step with your library. The fields are the same as on [Audiobookshelf](/en-ca/settings/audiobookshelf/): **Server address**, **API key** and **Verify TLS certificate**, with **CA bundle path** for a server that uses a certificate from your own authority. Turn **Verify TLS certificate** off only for a server with a self-signed certificate. **Test** checks the server without saving and lists its libraries.

Once the libraries are listed, a **Libraries** row for the root folder you just added lets you pick the Audiobookshelf library folder that is the same folder on disk. Pairing is optional. Until the libraries are listed, the step asks you to press **Test**.

**Continue** saves the connection turned on, with the pairing if you picked one. It runs the same checks as the settings page: a failed check or a refused pairing stops the save and shows why. A refusal about a pairing is shown with the root folder once the libraries are listed, and with the connection settings before then. Any other failure shows as a short pop-up message. **Continue** stays off until you type a server address. You can **Skip for now** and connect later under **Settings > Audiobookshelf**. Once a connection is saved, the step no longer offers to skip. If the step's settings fail to load, it shows the error with **Retry**, **Back** and **Skip for now**.

## 7. Download client (optional)

Choose one of the supported clients, Usenet or torrent: Deluge, qBittorrent, Transmission, rTorrent, SABnzbd, NZBGet or Blackhole. Fill in its details, press **Test**, then **Save**. The client is added right there, in the step. You can add another one, and **Refresh** reloads the list. The step counts as done once one client is saved.

You can **Skip for now** and add a client later under **Settings > Download Clients**. See [Download Clients](/en-ca/settings/download-clients/).

## 8. Indexer (optional)

The step first asks where your indexers come from: **Prowlarr** or **Add indexers yourself**.

- **Prowlarr**: add ABM as an app in Prowlarr, and Prowlarr sends ABM your indexers. The step lists what to do there: open **Settings > Apps**, press **+** and pick **Readarr**. In **Prowlarr Server**, replace `http://localhost:9696` with Prowlarr's own network address, such as `http://192.168.1.20:9696`: ABM connects back to it, and `localhost` would point ABM at itself. Paste the **ABM URL** into **Readarr Server** and the **API Key** into **API Key**, then press **Test** and **Save**. The ABM URL and API Key each have a copy button. The ABM URL is the address you opened ABM at. If Prowlarr can't reach ABM there, enter one it can reach. If you opened ABM at `localhost`, put the network address of the machine ABM runs on in its place, as the step tells you. Prowlarr only sends indexers that have audiobook or book categories. The step checks every few seconds, and once Prowlarr's indexers arrive it says how many Prowlarr has sent and lists them. Only indexers from Prowlarr are counted there.
- **Add indexers yourself**: **Add an indexer** opens the form. Choose an indexer type or preset, fill it in, then **Test** and **Save**, the same way as the download client. **Refresh** reloads the list. Prowlarr isn't one of the presets here; use the Prowlarr choice for it.

When you come back to the step, it opens on the choice your indexers came from. The step counts as done once ABM has an indexer, from either choice. You can **Skip for now** and add indexers later under **Settings > Indexers**. See [Indexers](/en-ca/settings/indexers/).

## 9. Finish

A summary lists each step with what was set: your Network route (and the Public IP, if it was checked), the metadata source, the Audible account, the root folder, the Audiobookshelf server address, and the client and indexer you added. Every step you left for later shows as waiting. If ABM can't read a step's state back, for example the list of download clients fails to load, that row shows **Could not check** and a **Retry** button appears. If nothing is waiting, the summary says every link is lit. **Go to Library** marks setup as finished and closes the wizard, so it won't open again. If that can't be saved, an error shows and you stay on Finish.

Anything you skipped is in **Settings** whenever you want it. The next sensible things are a quality profile and your books: see [Quick start](/en-ca/getting-started/quick-start/).
