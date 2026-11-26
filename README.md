# Ishant Bhoyar — Portfolio

A Neovim-inspired developer portfolio: an animated code-wall intro, a terminal-style editor for browsing projects, work and themes, a live GitHub contribution calendar, 8 colour themes, and keyboard-first navigation. Pure HTML, CSS and ES modules — no build step to run it.

| Intro | Editor |
| :---: | :---: |
| ![Intro with animated code wall](docs/screenshots/intro.webp) | ![Project view in the editor](docs/screenshots/editor.webp) |

![The more/ folder](docs/screenshots/more.webp)

## What is in it

- **13 projects** with screenshots, stacks and links: Alarsio, the Sacred Texts Q&A system, Goqii Transcriber, CampusBrain, CareNexus, CampusAgent, and seven more under `more/`.
- **Work and education** — GoQii Technologies internship and B.Tech Computer Science at Sitare University.
- **Live GitHub data** — repo count, stars, followers, per-repo stats, contribution calendar and the code wall are baked in from the GitHub account `ISHANT57`.
- **Keyboard first** — `j` / `k` to move, `enter` to open, `:theme` to switch colour theme.

## Run it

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

## Credits and licence

Based on [pavanjoshi914/dev-portfolio-template](https://github.com/pavanjoshi914/dev-portfolio-template), MIT-licensed. This repository keeps that licence — see [LICENSE](LICENSE).

Changes from the template: Windows-safe path handling in `scripts/build-data.mjs`; the editor header initials, the `work/` stats and the `more/` summary are now computed from the config instead of being fixed to the template author; the `talks/` folder is hidden when there are no talks.
