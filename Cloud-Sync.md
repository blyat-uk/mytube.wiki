Your subscriptions and what you have watched, the same on every computer. **End-to-end encrypted, no account, off until you turn it on.**

> [!TIP]
> New in MyTube 4.0. Settings → **Sync** → **Turn on sync**.

## What syncs

| ✅ Travels between computers | ➖ Stays on each computer |
|---|---|
| Subscriptions and memberships | Settings and downloaded files |
| Watched and hidden videos, and hidden series | Auto-download choices |
| Series you linked by hand | Thumbnails (each computer fetches its own) |
| Videos you added yourself | |

Un-watching, un-hiding and unsubscribing sync too: a change made on one computer is never undone by another that still has the old state.

## Set it up

1. **On your first computer:** Settings → Sync → **Turn on sync**. A small window asks you to confirm you are a person (Cloudflare Turnstile). That is the only check, and only for creating a code. MyTube then shows your **sync code**, `MYT1-…`.
2. **On every other computer:** paste that code under **Have a code from another computer?** and choose **Join**.

Up to **5 computers** can share one code. Joining merges: both libraries combine, and where two computers changed the same thing, the most recent change wins.

## When it syncs

- **Within about a minute** of a change.
- **When you bring MyTube's window to the front**, it picks up what the other computers changed.
- **Sync now** does it immediately and tells you how it went.

A channel subscribed on another computer is checked for videos as soon as it arrives. A computer with its window hidden and nothing new to send sends nothing at all.

## How your library is protected

```mermaid
flowchart LR
    A["Your computer<br/>library → gzip → encrypt"] -- "ciphertext only" --> S[("Sync server<br/>stores blobs it cannot read")]
    S -- "ciphertext only" --> B["Your other computer<br/>decrypt → merge"]
```

- **The sync code is the key.** It holds 128 random bits. MyTube derives two keys from it (HKDF-SHA256): an **encryption key that never leaves your computer**, and an access key that identifies your group to the server.
- **Encrypted before it is sent** with XChaCha20-Poly1305. The server only ever stores data it cannot read.
- **Nothing to identify you.** No account, no email, no password. The server files your group under a SHA-256 hash of the access key, and your computers' names travel only inside the encrypted data.
- **The server logs nothing**, and runs as a small Cloudflare Worker. Its source is in [`sync-server/`](https://github.com/blyat-uk/mytube/tree/main/sync-server).
- **Data expires.** A code that nothing syncs with for **90 days** is deleted from the server, automatically.

> [!WARNING]
> **Anyone with your sync code can read and change your synced library.** Keep it like a password. If it leaks, choose **Reset code…** and enter the new code on your other computers.

## Managing sync

| Button | What it does |
|---|---|
| **Sync now** | Sends this computer's changes and fetches everyone else's, right away. |
| **Reset code…** | Makes a new code. Your other computers stop syncing with this one until you enter the new code on them. Nothing is deleted. |
| **Turn off sync…** | This computer forgets the code. Its library stays exactly as it is, and your other computers keep syncing with each other. |

The **Computers** list shows every computer on the code and when each last synced.

**"Sync code expired"** means nothing synced with that code for 90 days and the server deleted it. Choose **Turn on sync again** for a fresh code. Your library is untouched.

## Good to know

- **Clocks decide close calls.** If two computers change the same video within moments of each other, the one whose clock reads later wins.
- **Downloads never sync.** Each computer downloads for itself. A video watched on one computer shows as watched everywhere, downloaded or not.
- **Want to move everything, including settings?** That is what [Backup & transfer](Backup-and-Transfer) is for.

## Run your own server

The server is a single Cloudflare Worker that fits the free plan. Deploy it with the steps in [`sync-server/README.md`](https://github.com/blyat-uk/mytube/blob/main/sync-server/README.md), then point MyTube at it by adding this to `settings.json` on each computer, with MyTube closed:

```json
"sync_server": "https://sync.example.com"
```

Where `settings.json` lives: [Privacy → Where your data lives](Privacy#where-your-data-lives).
