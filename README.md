# Ishant Bhoyar — Portfolio

A Neovim-inspired developer portfolio: an animated code-wall intro, a terminal-style editor for browsing projects, work and themes, a GitHub contribution calendar, 8 colour themes, and keyboard-first navigation. Pure HTML, CSS and ES modules — no build step to run it.

> **Status:** not deployed yet. This is a newer rebuild of my portfolio and is meant to replace
> [ISHANT57/Portfolio](https://github.com/ISHANT57/Portfolio) (React + Vite), which is what currently runs at
> https://ishant-portfolio-sxef.onrender.com. `portfolio.config.json` already uses that domain.

| Intro | Editor |
| :---: | :---: |
| ![Intro with animated code wall](docs/screenshots/intro.webp) | ![Project view in the editor](docs/screenshots/editor.webp) |

![The more/ folder](docs/screenshots/more.webp)

## What is in it

- **13 projects** with screenshots, stacks and links: Alarsio, the Sacred Texts Q&A system, Goqii Transcriber, CampusBrain, CareNexus, CampusAgent, and seven more under `more/`.
- **Work and education** — GoQii Technologies internship and B.Tech Computer Science at Sitare University.
- **GitHub data** — repo count, stars, followers, per-repo stats, the contribution calendar and the code wall come from the GitHub account `ISHANT57`. They are a snapshot baked into the repository by `scripts/build-data.mjs`, not fetched live by the page.
- **Keyboard first** — `j` / `k` to move, `enter` to open, `:theme` to switch colour theme.

## Run it

You need Python 3 for the local server (and Node.js only if you regenerate the data, see below).

```sh
python serve.py            # http://localhost:8767/  (intro)   and   /site/  (editor)
```

It is a static site, so any static host works (GitHub Pages, Render, Vercel, Netlify, Cloudflare Pages) with no build command and the repository root as the publish directory.

## Change the content

Everything personal lives in [`portfolio.config.json`](portfolio.config.json): identity, bio, links, work, projects and screenshots. After editing it, regenerate the baked files:

```sh
node scripts/build-data.mjs                  # offline: uses the existing GitHub snapshot
node scripts/build-data.mjs --fetch-github   # online: refreshes repos, stats and the calendar (needs the `gh` CLI, logged in)
```

Project screenshots go in `site/shots/` and are referenced as `shots/<file>` in the config.

The intro can also show an animated figure built from your own photo or video. `scripts/build-face.py` and `scripts/build-body.py` generate `face.webm`, `face.mp4` and `face-track.json`; they need OpenCV, NumPy and `ffmpeg` (see the header of each script). The generated files are not in the repository, and the intro runs without the figure when they are missing.

## Credits and licence

Based on [pavanjoshi914/dev-portfolio-template](https://github.com/pavanjoshi914/dev-portfolio-template), MIT-licensed. This repository keeps that licence — see [LICENSE](LICENSE).

Changes from the template: Windows-safe path handling in `scripts/build-data.mjs`; the editor header initials, the `work/` stats and the `more/` summary are now computed from the config instead of being fixed to the template author; the `talks/` folder is hidden when there are no talks.
