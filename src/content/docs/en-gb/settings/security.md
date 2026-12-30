---
title: Security and sign-in
description: Authentication modes, API keys, trusted proxies, local networks and the content security policy.
---

The **Security** section of **Settings > General** controls who can use ABM and how.

## Authentication

| Setting | Default | Choices |
|---|---|---|
| Authentication | Forms (Login Page) | None, Basic (Browser Popup), Forms (Login Page), External (Reverse Proxy) |
| Authentication Required | Enabled (Always), unless you pick **Skip on local network** in the setup wizard | Enabled (Always), Disabled for Local Addresses, Disabled (Not Recommended) |
| Username, New Password, Confirm New Password | | Leave the password blank to keep the current one. Forms and Basic need a username, and Basic can't use one with a colon. Spaces around the username are dropped. Changing the username, the password or the sign-in method signs out every other session, remembered ones included, and closes open live connections, so a stale tab must reload and sign in again. The tab you saved from stays signed in under Forms |
| Certificate Validation | Enabled | Enabled, Disabled for Local Addresses, Disabled (Not Recommended) |
| Local Networks | empty | Extra CIDR ranges that count as local |
| CORS Allowed Domains | empty | Other origins allowed to call the API from a browser. Needs a restart |

**Certificate Validation**, **Local Networks** and **CORS Allowed Domains** show with **Show Advanced**.

The two modes of **Authentication Required** you will use:

- **Enabled**: everyone signs in, your LAN included.
- **Disabled for Local Addresses** (stored as `local_disabled`): a request from a local address skips sign-in. Loopback, the private ranges, link-local and IPv6 unique-local count as local. **Local Networks** adds more and never replaces them.

When a session skips sign-in (**Authentication** set to **None**, **Authentication Required** set to **Disabled**, or a local address under **Disabled for Local Addresses**), the user menu has no **Logout**, since signing out would only let you straight back in.

These settings, and the local-address bypass, decide who gets the web interface. They never open the API. Every API call needs the API key, signed in or not.

On a fresh install, requests are refused until the account is created in the [setup wizard](/en-gb/getting-started/first-run-setup/). Its Account step preselects **Enabled**, so a new install requires sign-in from every address. An existing install keeps its setting.

## Reverse proxies

:::caution[Not recommended]
I don't recommend putting ABM on the internet, the same advice the Servarr apps give. Reach it from outside through a VPN such as WireGuard or Tailscale. If you proxy it anyway, the guide is here: [Reverse proxy](/en-gb/guides/reverse-proxy/).
:::

Behind a proxy, set `TRUSTED_PROXIES` so ABM knows which forwarding headers to believe. A request that carries forwarding headers from an address not in that list is never local and must sign in. This is on purpose. See [Reverse proxy](/en-gb/guides/reverse-proxy/).

A proxy that sends no forwarding headers looks like a local client, so ABM would let everyone behind it in. ABM catches this two ways:

- When ABM's own page is open at one address in the browser but its request reaches ABM under another, ABM marks the address the request came from as a proxy. That address is remembered across restarts, per address (an IPv6 /64 counts as one), in a short list of recent addresses, and requests from it must sign in from then on.
- A request addressed to a public name or IP makes just that one request sign in. It isn't remembered, so one stray request can't lock out everyone behind a shared Docker address. Names ending `.home`, `.lan`, `.local`, `.internal`, `.localdomain` or `.home.arpa`, and ABM's own addresses, count as local.

**System > Status** shows a Reverse Proxy warning with the fix (for a public name it stays for an hour), and **Settings > General > Security** has a **Detected Reverse Proxies** row where you can clear what was remembered after confirming your password. `/api/health` stays public, so the Docker healthcheck is unaffected. To fix it, add the proxy to `TRUSTED_PROXIES` and make it send `X-Forwarded-For`, or set Authentication Required to Enabled.

An address in `TRUSTED_PROXIES` that sends no `X-Forwarded-For` or `X-Real-IP` is not treated as local. If you put `127.0.0.1` there and also open ABM directly on the host, that direct visit asks you to sign in.

## Password confirmation

Some changes ask for your current password again: saving Security settings, regenerating the API key, downloading, exporting or restoring a backup, and saving a backup export target that is new, now sends backups somewhere else or has its saved host key forgotten. A wrong password counts as a failed sign-in in the security log. If no password is set yet, none is needed.

## API key

The key is shown on this page with no password prompt, because anyone who can open the web interface already gets it for the web app. **Regenerate API Key** still asks for your password. It makes a new key and invalidates the old one immediately, and open pages reconnect with the new key. The key cannot be typed in.

If the stored key cannot be decrypted (the app secret changed), ABM replaces it with a new one at startup. If you put the original `APP_SECRET` back, the original key returns on the next start, and the key you used in between stops working.

Send it as `X-Api-Key` or an `apikey` parameter. Every API call needs it, including from your own network. A key that is not plain ASCII gets a 401. Rejected keys are written to the security log with the caller's address, so fail2ban can act on them. See [API](/en-gb/system/api/).

## Browser writes

Every API call that changes something needs the API key, whatever site or script it comes from. An `Origin` header isn't needed. Signing in and first-run setup work without the key, so a request to them that the browser marks as coming from another site is refused with a 403 and `cross_origin_rejected`. Browsers only mark requests sent over HTTPS or to localhost. The same goes for `/initialize.json`, which gives the web interface its key. The live-update connection turns away other sites' pages too, even with the key. Scripts are not affected.

With **Basic (Browser Popup)** selected, ABM checks the username and password against your account, and a wrong pair is refused. Basic credentials only open the web interface. They never open the API.

Under Basic, the `/login` page has no username or password form. It says "This server signs in through your browser" and has a **Sign in** button that brings the browser prompt back. Live updates connect straight after you sign in. Session cookies are not accepted and `POST /api/auth/login` answers 409, so use the Basic credentials in the browser and the API key for scripts.

## Content security policy

ABM sends a Content-Security-Policy header unless `SECURITY_HEADERS_CSP_ENABLED=false`. It limits the UI to ABM's own scripts and API, and images to ABM or HTTPS. Covers served over plain HTTP are blocked, and ABM cannot be shown in an iframe either way. The API docs pages get their own policy, and load only from ABM itself.

## Failed sign-ins

There is no lockout. Failed attempts are written line by line to the security log for tools like fail2ban. When too many password checks run at once, ABM answers 503 "The server is busy; try again in a moment" instead of a verdict. That is logged as an access denied line, not a failed sign-in, so it never counts against anyone.

## Secrets

Passwords, keys, cookies and feed addresses that ABM stores for indexers, import lists, clients and connections are encrypted with an app secret. Set `APP_SECRET` to keep the key off the config disk. If it isn't set, ABM uses the key in `/config/app_secret` and creates that file on first run. The proxy password and the remote passwords and S3 secret keys of backup export targets are encrypted the same way. If a saved password can't be decrypted (the key changed, or a backup was restored onto another instance), it is never sent, and Test and Export tell you to re-enter it. Tracker passkeys in RSS URLs and the tokens in Telegram, Discord, Slack and Notifiarr URLs are masked in the logs. A failed database call is logged without the SQL and values it would print, and the error lines of a traceback cut any URL back to its server address. A database error while ABM is starting up still prints its SQL to Docker output.
