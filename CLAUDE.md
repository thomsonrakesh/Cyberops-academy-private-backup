# CyberOps: The Hacker Academy

Browser game that teaches cyber security, from kids' online safety to real
pentesting basics. Built as an installable web app (PWA). Owner: Tom.

## Layout

- `index.html` – the entire game: HTML, CSS and one JS block (no build step, no dependencies).
- `sw.js` – service worker, cache-first offline support. **Bump `VERSION` on every release.**
- `manifest.webmanifest` – PWA manifest. `icons/` and `fonts/` are bundled (fully offline).

Run locally: `python3 -m http.server 8000` (service worker needs http, not file://).
Hosting target: GitHub Pages from repo root (`thomsonrakesh/Cyberops-academy`).

## Game structure (all in the main `<script>` block of index.html)

- `TIERS` – 5 tiers in order: Cadet (Kids), Explorer (Beginner), Recruit (Easy), Operator (Medium), Elite (Hard). `x` = XP per task, `b` = mission bonus.
- `M` – missions, keyed `k1 k2` (Cadet), `n1 n2` (Explorer), `m1`–`m6` (Recruit→Elite). Each has `tier`, `name`, `dom`, `brief`, optional `learn` (concept cards), optional `fs`/`user`/`home`/`net` (terminal sandbox), and `tasks`.
- `C` – end-of-tier trials `ck cn c1 c2 c3`: timed quiz, `pool` questions + 2 generated (`gen` = generator difficulty 0–4), pass at 70%.
- `NODES` – the unlock chain, in order. A node unlocks when the previous one is done (`unlocked()`); `S.skip` jumps to `m1`.
- `TOOLS` – unlocked by clearing a trial (`need` = trial id). `nmap`, `curl`, `dec` gate terminal commands.
- `G` / `GD` – procedural question generators per difficulty (used by trials and the Endless lab).
- `S` – player state in localStorage key `cyberops-v1` (`xp`, `done`, `tasks`, `hints`, `cur`, `skip`). Keep it backward compatible.

## Task types (`tasks[].t`)

`choice` (o, a), `text` (a = accepted answers, normalised), `flag` (secret code, checked by `flagOk`, prefix optional),
`cmd` (regex `m` matched against terminal input), `login` (SQL injection form), `code` (click vulnerable line, `a` = index),
`pwd` (passphrase meter), `sort` (`labels`, `items: [text, labelIndex]`), `phish` (clickable email; `hd`/`body` segments
`[text]` plain, `[text, null]` normal, `[text, reason]` red flag; `need` = flags required). Every task can have hints `h`.
Choice options are shuffled at load, so always write the correct answer as `a:0`.

## Terminal

Simulated shell per mission (`exec()`): ls cd pwd cat less head tail wc sort uniq grep find echo whoami clear submit,
pipes with `|`, plus tool commands nmap curl decode rot13 hashid. Files live in `m.fs.d` (dirs) and `m.fs.f` (contents).

## Conventions

- Player-facing wording: "secret code" rather than "flag" (codes still look like `FLAG{...}`).
- Cadet/Explorer content is for children: no real brands, no scary content, always "tell a trusted adult".
- Escape anything interpolated into HTML with `esc()`.
- Dark theme only; colours in CSS variables at the top. Fonts: Space Grotesk + IBM Plex Mono.

## Ideas on the roadmap

Android app via Capacitor, teacher dashboard for schools, AI-generated missions/hints via a small backend,
save-code export/import, paid advanced packs and certification prep.
