# Tower

Your Spotify library as a wall of CD spines.

Every album you've kept a song from gets a case on the shelf. The more of a record
you saved, the thicker its spine — an album you kept nine songs from is visibly
fatter than one you kept a single track from. Spine colours are pulled from the
actual cover art.

It's one HTML file. No build step, no dependencies, no server, no account.
Everything runs in your browser and nothing is sent anywhere except Spotify.

## Why you need your own Spotify client ID

Spotify no longer lets individuals publish public apps. Extended quota access
requires a registered business with at least 250,000 monthly active users, so
there is no version of this that just works when you click a link.

What you get instead is a personal app: yours, tied to your account, usable by up
to five allowlisted people. So everyone who wants to use Tower makes their own
two-minute app registration. The app walks you through it on first run.

Two Spotify requirements worth knowing before you start:

- **The app owner needs Spotify Premium.** Development mode apps stop working if
  the owner's subscription lapses.
- **Five users maximum per app**, each added to the allowlist by hand.

## Setup

### Option A — GitHub Pages (easiest, no terminal)

1. Fork this repo.
2. **Settings → Pages**, set Source to the `main` branch, `/ (root)`, save.
3. Wait a minute, then open `https://YOUR-USERNAME.github.io/tower/`.
4. The app shows you the exact redirect URI to register. Follow its instructions.

### Option B — Run it locally

```
git clone https://github.com/YOUR-USERNAME/tower.git
cd tower
python3 -m http.server 8080 --bind 127.0.0.1
```

Open `http://127.0.0.1:8080/` and follow the on-screen setup.

It has to be served over HTTP. Double-clicking `index.html` gives you a `file://`
address, and Spotify refuses to redirect back to those.

## Registering your Spotify app

The setup screen shows these with your exact redirect URI filled in. For reference:

1. Go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)
   and log in with your normal Spotify account.
2. **Create app.** Name and description can be anything.
3. **Redirect URI**: whatever address you're serving Tower from. It must match
   exactly, trailing slash included. Use `127.0.0.1`, not `localhost` — Spotify
   rejects `localhost`.
4. Tick **Web API**, accept the terms, save.
5. **Settings → User Management** → add your own name and Spotify account email.
   Skip this and you get a 403 that looks like a bug.
6. Copy the **Client ID** into Tower. You do not need the client secret; Tower uses
   PKCE, which is designed for browser apps that can't keep a secret.

## Using it

**Depth** — shelves banded by how many songs you kept from each record. The top
shelf is a list of albums you actually live in, which Spotify won't show you
anywhere.

**Artist** — grouped by first letter, ignoring a leading "The", each artist's
records in release order.

**Released** — by the album's own decade, not when you saved it. Usually the most
surprising view.

**Shade** — grouped and ordered by cover art colour. Reads the covers once, then
remembers them.

**Custom** — drag cases wherever you want; the order is saved in your browser.

**All / 2+ / 4+** filters by how many songs you kept. At "All" there's a long tail
of one-song albums from compilations and radio playlists. 2+ is where the shelf
starts looking like taste.

**Standing / Flat** switches between upright spines and cases lying in a stack.
Standing fits far more on screen; flat is easier to read.

## Notes

The first scan walks every playlist, your liked songs, and your saved albums. With
a few hundred playlists that's a minute or two and a few hundred API requests. The
result is cached, so it only happens again when you press **Rescan**.

Development mode apps have a modest request quota. Rescan repeatedly and you'll hit
it; Spotify asks for a pause, Tower shows the countdown and gives up gracefully
rather than hanging. Waiting is the only fix.

Nothing is stored outside your browser. Tokens, your client ID, cover colours, and
your custom order live in `localStorage` for whatever address you run it from.
Signing out clears the tokens.

## Built against

Spotify Web API as of August 2026, including the February 2026 development mode
changes: the playlist object's `tracks` field is now `items`, and
`GET /playlists/{id}/tracks` is now `GET /playlists/{id}/items`.

## Licence

MIT.
