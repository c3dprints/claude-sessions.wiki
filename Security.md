# Security

Claude Sessions can type into your Claude sessions, so it is built to be reachable only by you.

## Local only

- The app listens on **127.0.0.1, port 8930**. It is not reachable from other computers.
- Tests use port 8931, so they never touch the real app.

## No other web page can use it

Any web page you visit could try to send requests to `localhost`. The app refuses them:

- **Host check**: requests must name `127.0.0.1:8930` or `localhost:8930`. This stops DNS rebinding tricks.
- **Cross site checks**: API requests marked as coming from another site (`Sec-Fetch-Site`), or with a foreign `Origin`, are refused.
- **Custom header**: every change (POST) must carry the header `X-Claude-Sessions: 1`. A browser only sends that from another site after a CORS preflight, which the app never answers.
- A strict Content Security Policy on every response, and a size limit on request bodies.

So no web page can read or type into a session.

## The session host

Built-in terminals live in a separate background process (see [[How it works]]). The dashboard talks to it over a named pipe on Windows, or a Unix socket with mode 600 on a Mac. The first message on every connection must carry a secret token from the data folder (`host.token`).

## Team keys (Groups)

Each session started in the app gets its own key for the [[Groups]] tools. The app checks every `team_info` and `send_message` call against a secret (`team.key` in the data folder) using an HMAC, so a program can not pretend to be a session. The config files with the keys are only readable by you. The team API is never reachable from a phone.

Messages are typed into a teammate only while it is idle, never into a permission prompt, so one session can not answer a question meant for you.

## Phone access

Phone access is off by default. When you turn it on (see [[Phone access]]):

- A second listener opens on the same port, bound **only** to this computer's Tailscale IPv4 address. It never binds to your home network or `0.0.0.0`. The address is rechecked every 30 seconds.
- It answers only Tailscale addresses (`100.64.0.0/10`) that name the Tailscale IP or MagicDNS name of this computer.
- Until a device is paired, it can load only the pairing page and the app icons.
- Pairing codes have 6 digits, work once, last 5 minutes, and stop after 5 wrong tries. There is also a limit of 10 pairing attempts per minute.
- A paired device gets a cookie (HttpOnly, SameSite=Lax). The app keeps only a SHA-256 hash of each device's token on disk.
- Turning phone access on or off, making codes, removing devices and HTTPS all work **only on the computer**, never from a phone.
- Requests that come in through Tailscale Serve (the HTTPS address) are treated as phone requests, with the same tailnet and pairing rules. They never get the trust a request from the computer itself gets.

## Phone notifications

Only if you turn them on, on a phone (see [[Settings]], Notifications):

- The PC sends each notification to the phone's own push service (Google for Android, Apple for iPhone, Mozilla for Firefox). That is the only thing in the app that leaves your computer besides updates.
- What is sent: "Chat finished" or "Chat needs you" and the chat's name. It is encrypted for that phone (RFC 8291), so the push service carries it but cannot read it.
- The PC sends only to those push services, over HTTPS, and only to subscriptions made by a paired phone. Forgetting a phone deletes its subscription.
- The signing key (VAPID) is made on this computer and kept in push.json in the data folder.

## Updates

- The app installs only release tags named `vX.Y.Z`.
- It refuses to update a folder with local edits, so nothing is lost.
- git never stops to ask for a login.

## What the app writes

- Its own files go in its data folder (see [[How it works]]).
- In `~/.claude` it writes only the `statusLine` setting, and only when you click **Turn on** under [[Context and usage]]. It never replaces a status line you already have.
- Sessions, skills and the wiki are read, never changed.

## Reporting a problem

Please open an issue on the GitHub repo. For a security problem, describe it without posting working attack details in public.
