# Posture Plan

A premium, mobile-first **single-page web app** that delivers a 7-day posture-improvement program with embedded exercise videos, a daily checklist, and a built-in interval timer.

> **Live demo:** https://hariviapak.github.io/exercises/

## Features

- **Today** view that auto-detects the current day of the week and shows the matching workout
- **Weekly schedule** — tap any day to view its routine
- **Library** of every exercise filterable by category (Core, Glutes, Upper Back, Stretch, Mobility, Full Routines)
- **Track** tab with a daily checklist (persists per day in `localStorage`) and a pause-able interval timer with vibration feedback when the timer ends
- **Posture Guide** with the wall test, key principles, and an hourly reset routine
- **Lazy-loaded YouTube facades** — videos only load on tap, with progressive thumbnail fallback (`maxresdefault` → `hqdefault` → `mqdefault`) and a "Watch on YouTube" fallback if embedding fails or stalls
- Installable as a **PWA** (Add to Home Screen on iOS / Install on Android)
- Full **dark mode** glass UI, safe-area aware (iPhone notch / Dynamic Island), reduced-motion aware, print-friendly

## Tech

- 100% static — a single `index.html`, a `manifest.webmanifest`, an SVG icon, and a 404 page
- Zero build step, zero dependencies, zero tracking
- Vanilla HTML / CSS / JS

## Deployment (GitHub Pages)

This repo is configured to deploy automatically from the `main` branch via GitHub Pages.

1. Push the repo to GitHub.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / root**.
3. Wait ~30 seconds and visit `https://<username>.github.io/<repo>/`.

Local preview:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Project Structure

```
exercises/
├── index.html              # the entire app (HTML + CSS + JS)
├── manifest.webmanifest    # PWA manifest
├── icon.svg                # app icon
├── 404.html                # branded 404
├── .nojekyll               # disables Jekyll on GitHub Pages
└── README.md
```

## Credits

All exercise videos are embedded from their original creators on YouTube. Sources are credited inline on every exercise card.

## License

MIT
