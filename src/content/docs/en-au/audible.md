---
title: Audible
description: Connect Audible accounts, sync, and mirror your library.
---

ABM connects to one or more Audible accounts and keeps a copy of each account's library on the **Audible Library** page. Anything you own can be downloaded, decrypted to M4B and imported like any other book. With mirroring on, each sync also adds the books you're missing to ABM and downloads them.

## Accounts

Add an account under **Settings > Audible**. You can connect more than one. Each account keeps its own library.

### Signing in

1. Pick the marketplace and a display name, then open the Amazon sign-in from ABM.
2. Sign in on Amazon's page. ABM never sees your password.
3. Amazon sends you to a page that may look blank or say the page can't be found. That's expected. The address looks like `https://www.audible.` and your marketplace's domain, then `/ap/maplanding?` and more. Copy the whole address from the browser's address bar.
4. Paste it into ABM as the redirect URL.

ABM checks the pasted address strictly. It must be https, on the exact sign-in host, with no port and no username or password in it. Something like `https://www.amazon.com:443/...` is refused as an invalid redirect URL. Copy the address exactly as the browser shows it.

Accounts added before the newer sign-in still use an old device registration, and Audible refuses download licences to those as throttled. Waiting doesn't fix it. Such an account shows a warning with the reason on **Settings > Audible**, and downloads and the mirror skip it until you sign in to it again. Books Audible serves without DRM are downloaded as they are, without decryption and without chapter or cover embedding.

Every account on **Settings > Audible** can sign in again at any time, not only when its sign-in stops working. Signing in again registers the account afresh and takes the new credentials. It keeps the account's Audible library, its downloaded and imported books, and their links to your ABM library, so you never need to delete an account and add it back. If a sign-in stops working, the account says it needs to sign in again, in Settings and on the health page. Do not delete the account to fix this: deleting it removes its Audible library from ABM (a later sync rebuilds it once the account is added back) and removes its device from Audible. Your books and their files in the ABM library stay. If Audible doesn't confirm the device was removed, the Notification Center says so; remove it from the devices list in your Amazon account. Deleting an account while one of its downloads is running works; the download finishes and lands the book. One still queued fails with "The Audible account this download was queued under has been removed".

Each account has an **Enabled** checkbox (a switch on a phone). Turn it off to pause an account without signing it out. A disabled account shows as Disabled instead of needing to sign in again, keeps its stored sign-in and its library, and syncs, downloads and the health check skip it. Turn it back on, or sign in on it again, and it picks up where it left off. Through the API, `PATCH /api/audible/accounts/{account_id}` with `{"is_active": false}` does the same.

## Sync

Sync refreshes each account's library from Audible. Each account also has its own **Sync now** button, which syncs just that account. It is greyed out while the account is disabled or a sync is already running. The Audible settings page shows its progress and result, and reports a failure with the real error. It also runs on a schedule.

A sync leaves podcasts and episodes out and removes any an earlier sync stored. A title that has left your account is marked as no longer in it instead of looking current.

A download needs an account that is active, doesn't need to sign in again, isn't on the old device registration and still lists the book. When more than one active account owns a book, one that Audible is throttling is passed over for one that isn't, unless you picked it. Otherwise the download is refused with "No active, signed-in Audible account currently lists this book". A book that already has a download queued or running isn't queued again, from any button or retry: the single download answers with the existing one, and a bulk request lists it as "Already queued". A single Add & Download whose download cannot be queued still adds the book. It succeeds with no task and the warning "Added to the library, but the download could not be queued" in the [Notification Center](/en-au/system/notifications/). A bulk download lists a book that cannot be queued as skipped with the reason "Could not be queued", and its notification says how many could not be queued. When nothing at all was queued, it is a refusal. Every refusal from the Audible Library page (downloads, bulk add, add and download, sync) is recorded in the Notification Center with the reason. When the server answers success but starts no task, the reason is "The server did not start a task" ("Sync did not start" for a sync). A bulk download button stays busy until every download it queued has ended. Adding a book without a download from the dialog records "Added" and the book's title in the Notification Center.

ABM asks Audible for download licences one at a time per account, with a short pause between them. The audio itself still downloads in parallel. A download waiting its turn says so on **System > Tasks**. If Audible refuses a licence as throttled, the downloads still waiting on that account stop without asking Audible again. An account on the old device registration is told to sign in again. An up-to-date account is told to try again later and is held for 48 hours, or until it signs in again.

A bulk download or a retry treats an Audible title as already downloaded when its book in ABM has files.

A bulk add stopped from [Tasks](/en-au/system/tasks/) keeps the books it already added but queues no downloads, not even for those.

The **Audible Library** page lists everything synced. Filter it to All, Not in Library, Downloaded, Wanted or Downloadable Only, or build a custom filter (see [Custom filters](/en-au/using/library/#custom-filters)).

## Mirror Audible library to ABM

Mirror makes your ABM library follow your Audible library.

- It is on by default.
- It adds your purchases and your free titles. Podcasts are left out.
- Each sync handles at most 25 titles.
- Turning it on asks you to confirm and shows how many titles the next sync will add and download.
- Plus Catalogue titles and loans are left out, and nothing is queued while the library's disk is low on space.
- A title whose download keeps failing waits longer between tries: 1 hour, then 6, then 24.
- It also downloads titles you want that have no files yet.
- Titles removed from Audible stay in ABM.
- Books you have unmonitored in ABM, and books on the [Import List Exclusions](/en-au/settings/import-lists/#exclusions), are left out. The sync's message says how many it left out. You can still download any of them yourself.
- An account Audible is throttling is skipped for 48 hours, or until it signs in again. An account on the old device registration is skipped until it signs in again.

## Settings

Schedules, download behaviour and diagnostics are on [Audible settings](/en-au/settings/audible/).
