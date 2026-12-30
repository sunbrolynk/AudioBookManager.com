---
title: Audible
description: Connect Audible accounts, sync, and mirror your library.
---

ABM connects to one or more Audible accounts and keeps a copy of each account's library on the **Audible Library** page. Anything you own can be downloaded, decrypted when it has DRM, and imported like any other book. With mirroring on, each sync also adds the books you're missing to ABM and downloads them.

## Accounts

Add an account under **Settings > Audible**. You can connect more than one. Each account keeps its own library.

### Signing in

1. Pick your **Marketplace**, press **Connect Audible Account**, then **I Understand, Open Amazon Login**. Amazon's page opens in a new tab. If it doesn't, press **Click here to open it again**. If that does nothing, allow pop-ups for ABM in your browser and press it again.
2. Sign in on Amazon's page. ABM never sees your password.
3. Amazon sends you to a page that may look blank or say the page can't be found. That's expected. The address looks like `https://www.audible.` and your marketplace's domain, then `/ap/maplanding?` and more. Copy the whole address from the browser's address bar.
4. Paste it into ABM as the **Redirect URL**, add a **Display Name** if you like and press **Complete Login**.

ABM checks the pasted address strictly. It must be https, on the exact sign-in host, with no port and no username or password in it. Something like `https://www.amazon.com:443/...` is refused as an invalid redirect URL. Copy the address exactly as the browser shows it.

Accounts added before the newer sign-in still use an old device registration, and Audible refuses download licences to those as throttled. Waiting doesn't fix it. Such an account shows a warning with the reason on **Settings > Audible**, and downloads and the mirror skip it until you sign in to it again. Books Audible serves without DRM skip decryption, but get the same chapters and cover as a decrypted download. Chapters come from Libex and replace the ones in Audible's file; when Libex has none, the file keeps its own. The cover is the one your library shows: a cover you set yourself, then a cover image in the book's folder, then the Libex cover, and Audible's own only when there is none of those or the Libex cover can't be fetched. If embedding into a DRM-free file fails, ABM keeps the file as downloaded and the download log says so.

Every account on **Settings > Audible** can sign in again at any time, not only when its sign-in stops working. Signing in again registers the account afresh and takes the new credentials. It keeps the account's Audible library, its downloaded and imported books, and their links to your ABM library, so you never need to delete an account and add it back. If a sign-in stops working, the account says it needs to sign in again, in Settings and on **System > Status**. Do not delete the account to fix this: deleting it removes its Audible library from ABM (a later sync rebuilds it once the account is added back) and removes its device from Audible. Your books and their files in the ABM library stay. If Audible doesn't confirm the device was removed, a pop-up message says so; remove it from the devices list in your Amazon account. Deleting an account while one of its downloads is running works; the download finishes and lands the book. One still queued fails with "The Audible account this download was queued under has been removed".

Each account has an **Enabled** checkbox (a switch on a phone). Turn it off to pause an account without signing it out. A disabled account shows as Disabled instead of needing to sign in again, keeps its stored sign-in and its library, and syncs, downloads and the health check skip it. Turn it back on, or sign in on it again, and it picks up where it left off. Through the API, `PATCH /api/audible/accounts/{account_id}` with `{"is_active": false}` does the same.

## Sync

Sync refreshes each account's library from Audible. Each account also has its own **Sync now** button, which syncs just that account. It is greyed out while the account is disabled or a sync is already running. The Audible settings page shows its progress and result, and reports a failure with the real error. It also runs on a schedule.

A sync leaves podcasts and episodes out and removes any an earlier sync stored. A title that has left your account is marked as no longer in it instead of looking current.

## Adding and downloading

On the **Audible Library** page, **Add to Library** puts a book in your ABM library, and **Add & Download** also downloads it from Audible. Select several books to do either for all of them at once. Both ask for the root folder, the quality profile and whether the book is monitored, as [Add New](/en-ca/using/add-new/) does. The root folder starts on **Automatic (author / series root)**, which places the book as in [Where new books go](/en-ca/settings/media-management/#where-new-books-go), and you only choose one when you have more than one root folder. **Monitored** starts on. The quality profile starts at **Inherit (use default)**, so the book takes its profile from its series, its author or the default (see [Quality profile inheritance](/en-ca/using/library/#quality-profile-inheritance)). Picking a profile gives the book its own. A book that is already in your library keeps its own root folder, quality profile and monitored setting, whatever you pick.

**Add & Download** also asks for the **Download Format**. It starts at **Audible download format** on [Media Management](/en-ca/settings/media-management/#importing), which is also what the mirror and every other Audible download use. The format you pick is for every book you selected, including the ones already in your library. When all of them are already there, **Add & Download** skips these questions and uses the default format.

- **M4B**: one file, with the chapters and cover embedded.
- **M4A**: the same file with an `.m4a` extension instead.
- **Split by chapter (one M4B per chapter)**: one file per chapter, cut at each chapter's start. Each file has the cover, and its title tag is its chapter's name (see [Audio file tag writing](/en-ca/settings/metadata/#audio-file-tag-writing)).

Every choice is lossless: the audio is never re-encoded. A split book's files are named with the Standard Book format in [Book Naming](/en-ca/settings/media-management/#book-naming), so the format has to give each part its own name, which a part token such as `{part:00}` does. When two parts would get the same name, the download fails with "The Standard Book Format gives more than one file the name" and the names. A DRM-free MP3 stays one MP3 file whichever format you pick, since M4B or M4A would re-encode it and cutting it by chapter would damage the audio at each cut. Any other book that can't be split is kept as one file too. Either way, the task's progress says "Kept as one file:" with the reason: an MP3, no chapter data, too few chapters, more than 2000 chapters, a chapter time that isn't usable, chapter starts that don't rise in order, a chapter that starts at or after the end of the audio, audio whose length can't be read, or a split that failed.

A download needs an account that is active, doesn't need to sign in again, isn't on the old device registration and still lists the book. Without one, it is refused with "No active, signed-in Audible account currently lists this book". When more than one active account owns a book, one that Audible is throttling is passed over for one that isn't, unless you picked it. A book that already has a download queued or running isn't queued again, from any button or retry: the single download answers with the existing one, and a bulk request lists it as "Already queued". A single Add & Download whose download cannot be queued still adds the book. It succeeds with no task and shows the warning "Added to the library, but the download could not be queued". A bulk download lists a book that cannot be queued as skipped with the reason "Could not be queued", and its message says how many could not be queued. The [Notification Center](/en-ca/system/notifications/) names each of those with its reason. When nothing at all was queued, it is a refusal. Every refusal from the Audible Library page (downloads, bulk add, add and download, sync) shows as a pop-up message with the reason. When the server answers success but starts no task, the reason is "The server did not start a task" ("Sync did not start" for a sync). A bulk download button stays busy until every download it queued has ended. Adding a book without a download from the dialog shows "Added" and the book's title.

ABM asks Audible for download licences one at a time per account, with a short pause between them. The audio itself still downloads in parallel. A download waiting its turn says so on **System > Tasks**. If Audible refuses a licence as throttled, the downloads still waiting on that account stop without asking Audible again. An account on the old device registration is told to sign in again. An up-to-date account is told to try again later and is held for 48 hours, or until it signs in again.

A download, an Add & Download and their bulk versions treat an Audible title as already downloaded when its book in ABM has files. Before downloading one you already have, ABM asks whether to replace your copy with this one or keep your copy and skip this download. **Replace my copy** downloads it again, and **Keep my copy** skips it. A bulk action says how many of the selected books you already have, lists them, and asks once for all of them: **Replace my copies**, **Keep my copies**, which downloads only the rest, or **Cancel**, which sends nothing. When the page thought a book was missing but the server finds its files on disk, you get the same question. Add & Download still adds the book when you keep your copy.

A replacement swaps the book's whole copy. Once the new file is in place, every old audio file of the book goes to the [recycle bin](/en-ca/settings/media-management/#recycle-bin), or is deleted for good when the bin is off, and the book's file details describe the new copy. An old file that couldn't be moved is listed in the task result. If the recycle bin is on but can't be used, the download stops before anything is placed. If ABM can't read its [Media Management settings](/en-ca/settings/media-management/#gotchas), it stops before anything is downloaded. A download you didn't ask to replace, for a book that has files by the time it starts, stops before it downloads anything. One that finds files landed while it downloaded, from a scan or another import, replaces them only if the new file ranks higher on the book's quality profile, the book is below its cutoff and the profile allows upgrades. Otherwise nothing is placed, and the download says why, with the quality it downloaded and the quality on disk.

A bulk add stopped from [Tasks](/en-ca/system/tasks/) keeps the books it already added but queues no downloads, not even for those.

The **Audible Library** page lists everything synced. Filter it to All, Not in Library, Downloaded (the book in ABM has files), Wanted or Downloadable Only, or build a custom filter (see [Custom filters](/en-ca/using/library/#custom-filters)).

## Mirror Audible library to ABM

Mirror makes your ABM library follow your Audible library.

- It is on by default.
- It adds your purchases and your free titles. Podcasts are left out.
- Each sync handles at most 25 titles.
- Turning it on asks you to confirm and shows how many titles the next sync will add and download.
- Plus Catalogue titles, rentals and other loans are left out, and nothing is queued while the library's disk is low on space.
- A title whose download keeps failing waits longer between tries: 1 hour, then 6, then 24.
- It also downloads titles you want that have no files yet.
- Titles removed from Audible stay in ABM.
- Books you have unmonitored in ABM, and books on the [Import List Exclusions](/en-ca/settings/import-lists/#exclusions), are left out. The sync's message says how many it left out. You can still download any of them yourself. Downloading one on its own takes an excluded book off the list, and downloading several at once leaves it there. A failed download isn't retried once its book is on the list.
- An account Audible is throttling is skipped for 48 hours, or until it signs in again. An account on the old device registration is skipped until it signs in again.

## Settings

Schedules, download behaviour and diagnostics are on [Audible settings](/en-ca/settings/audible/).
