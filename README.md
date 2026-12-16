# Lukas Havenga — CV

My CV as a small static website: it opens on an engraved business card that flips over and grows into the full CV.

Live at [lukashavenga.github.io/me](https://lukashavenga.github.io/me/).

## What's in here

| File | What it is |
|---|---|
| `index.html` | The whole site: markup, styles and scripts in one file, no build step |
| `bone.jpg`, `board.jpg`, `cotton.webp` | Seamless paper textures: card stock, green board, cotton paper |
| `portrait.webp` | Portrait used in the CV header |
| `engrave.jpg` | Hendrick Goltzius's engraving of the Apollo Belvedere (c. 1592, The Met, public domain), turned into pale line art |
| `engrave-base.jpg` | The foot of the same print: the statue's base and the young man sketching beside it, in pale line |
| `engrave-ink.webp` | The same engraving as black line art, for the cream section near the end |
| `og.jpg`, `favicon.svg` | Link preview image and icon |
| `llms.txt` | The detailed career record behind the CV, written for recruiters and the AI tools they use |
| `_headers` | Cache and security headers for Cloudflare Pages |

## How it behaves

**The card**
- A soft light passes over the card when it first appears. It tilts towards the pointer and turns over on tap.
- Opening it flips the card up to show a special reverse: the Apollo engraving in pale line on the green board. In the same movement the board grows to fill the screen while the engraving swells and fades, and the CV rises in underneath.
- The engraving comes back twice, quietly: the foot of the print along the top of the green hero: the statue's base with its APOLLO PYTHIUS plinth and the young man sketching beside it, and in black line in the corner of the last cream section.

**Hover details**
- The gold foil on the last name sweeps again and a gold rule draws underneath.
- The two testimonials get a highlighter that runs along each line at pen speed. On touch screens it runs once when the quote scrolls into view.
- The role chips and gold buttons fill with gold from left to right, then a glint runs across them.
- The portrait lifts off its frame, and the figures tick up again.
- Bullets and contact links pick up gold.
- A faint lamp follows the pointer over the dark green panels.

**Scrolling**
- Sections rise into view as you scroll. The career timeline draws itself when it arrives, and the project stats count up.
- The sticky bar shows how far you've read and which section you're in.

**Accessibility**
- Works on phones.
- With reduced motion turned on, the colour changes stay but the movement is switched off.

**Shortcut**
- Add `#cv` to the address to skip the card and open the CV directly.

## Details

- The CV stays a one-page summary. The fuller story (every project, team sizes, what launched and what didn't, dated figures with sources) lives in `llms.txt`, which anyone can read, so it is written to the same standard as the CV.

- Plain HTML, CSS and JavaScript. Fonts come from Google Fonts: Instrument Serif, Cormorant SC, Cormorant Garamond, Geist and Geist Mono.
- The figures under "Independent builds" are live numbers from the game's database and API logs, dated in the text. Update them by hand in `index.html`.
- No phone number is published on purpose; contact goes through email or LinkedIn.

## Deploying

- **GitHub Pages:** the workflow in `.github/workflows/static.yml` publishes the repo root on every push to `main`.
- **Cloudflare Pages** (optional, for a custom domain):
  1. Connect this repo with production branch `main`, framework preset None, no build command and output directory `/`.
  2. Add the domain under Custom domains.
  3. Update the address on the card and in the `og:image` tag to the new domain.
