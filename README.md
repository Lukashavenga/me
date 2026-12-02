# Lukas Havenga — CV

My CV as a small static website: it opens on an engraved business card that turns over and unfolds into the full CV.

Live at [lukashavenga.github.io/me](https://lukashavenga.github.io/me/) (and on Cloudflare Pages).

## What's in here

| File | What it is |
|---|---|
| `index.html` | The whole site: markup, styles and the card and timeline scripts, no build step |
| `bone.jpg`, `board.jpg`, `cotton.webp` | Seamless paper textures: card stock, green board, cotton paper |
| `portrait.webp` | Portrait used in the CV header |
| `og.jpg`, `favicon.svg` | Link preview image and icon |
| `_headers` | Cache and security headers for Cloudflare Pages |

## Details

- Plain HTML, CSS and a little JavaScript. Fonts come from Google Fonts (Instrument Serif, Cormorant SC, Geist).
- Works on phones and respects reduced-motion settings.
- Add `#cv` to the address to skip the card and open the CV directly.

## Deploying

- **GitHub Pages:** the workflow in `.github/workflows/static.yml` publishes the repo root on every push to `main`.
- **Cloudflare Pages:** connect this repo, production branch `main`, no build command, output directory `/`.
