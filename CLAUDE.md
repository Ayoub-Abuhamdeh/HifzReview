# HifzReview (أوعية العلم)

Quran memorization review PWA. Static, no build. Arabic UI default.

## Map
- `index.html` — whole app (HTML+CSS+JS, ~1000 lines, 108 KB). Grep for function/ID, read by range.
- `quran.json` (1.4 MB) — Uthmani text. `extra.json` — page starts + similar verses. Data only; don't Read.
- `sw.js` — service worker. Cache name `V` (e.g. `hifz-v21`): bump it on any shipped change to `index.html`/JSON or users keep old files.
- `siraj/*.webp` — 350 images. Don't open.
- `.github/workflows/pages.yml` — push to `main` deploys GitHub Pages.

## Run
`python -m http.server 5173` → http://localhost:5173

## Token rules
- Reply caveman style by default (skill `caveman`). Code, commands, commits stay normal.
- No preamble, no step recap, no restating the question. Result + any caveat.
- Read only what task needs: `grep -n` / Grep first, then Read with offset+limit. Never Read big data files (denied in `.claude/settings.json`); peek with `head -c 400 FILE`.
- Edit, don't rewrite: smallest Edit that works. Never re-print a whole file.
- Don't re-read a file you just edited or already have in context.
- Batch independent tool calls in one turn.
- Pipe noisy output: `| tail -40`, `| head`, `--quiet`. No full logs.
- Don't explore the repo unprompted; the map above is enough to start.
- Long session → skill `handoff`, then `/clear`.
