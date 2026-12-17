# CyberOps: The Hacker Academy — installable web app

A cyber security learning game for kids, beginners and future ethical hackers.
Five tiers: Cadet (kids) → Explorer (beginner) → Recruit → Operator → Elite.

This folder is the installable version (a PWA): it adds an app icon, an
"Install app" button, and full offline play. Fonts are bundled, so nothing
loads from the internet once installed.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole game |
| `manifest.webmanifest` | App name, colours and icons used when installing |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | App icons (home screen, maskable Android icon, iOS, favicon) |
| `fonts/` | Space Grotesk and IBM Plex Mono (SIL Open Font License) |

## Put it online (needed for installing)

Installing only works over **https**, so host the folder. Any static host works.

**GitHub Pages**
1. Create a repository and upload everything in this folder to its root, keeping the `icons/` and `fonts/` folders.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `root` → Save.
3. After a minute the game is live at `https://<your-user>.github.io/<repo>/`.

**Netlify**: drag this folder onto https://app.netlify.com/drop.

## Install on Android

1. Open the game's https link in Chrome.
2. Tap **Install app** in the header, or Chrome menu ⋮ → **Install app** / **Add to Home screen**.
3. CyberOps appears on the home screen, opens full screen, and works offline.

On iPhone: open the link in Safari → Share → **Add to Home Screen**.

## Releasing an update

1. Edit the files.
2. In `sw.js`, change `VERSION` (for example `cyberops-v1` → `cyberops-v2`).
3. Upload. Players get the new version the next time they open the app online.

Player progress is stored on each device and is kept across updates.

## Test locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` straight from disk also works for playing, but offline
caching and installing need it to be served (localhost or https).
