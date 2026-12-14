# Rada Yoh 🇰🇪

> **Kenya, but make it code.** An interactive hacker-style map of Kenya's 47 counties, built from living streams of 0s and 1s.

<!-- Add a screenshot or GIF here: ![Rada Yoh demo](demo.gif) -->

## What is this?

Rada Yoh opens like a hacker terminal that types `Rada yoh`, then assembles a gently curved map of Kenya made entirely of glowing binary. Every county has its own neon color, and the data is real county boundary data, so every digit sits inside the correct county.

It runs in the browser from a single HTML file. There are no libraries, no build step and no installs, just plain JavaScript and the Canvas API.

## Why I built it

- To put **Kenya** at the center of a hacker aesthetic that usually uses the world map or the USA.
- To practise geospatial data (GeoJSON), map projection, particle physics, canvas rendering and sound design in one project.
- To turn data into art: counties become code and borders become light.

## Features

- Terminal intro that types out `Rada yoh` (press any key to skip)
- All 47 counties drawn from real boundaries, each in its own color
- A gently curved surface with a bending coordinate grid
- Cursor physics: code scatters around your mouse and flows back
- Black hole: hold the mouse button to pull the code in, release to blast it outward
- Hover a county to decrypt its name, county code and HQ town
- 📍 Find-me button: shows the visitor's own location and county (runs in their browser only, nothing is stored)
- Pulsing city nodes (including Ruiru) with data packets travelling between them
- County search, sound effects, falling binary rain, CRT scanlines and a live HUD

## Controls

| Action | Result |
|---|---|
| Move mouse | Scatters the code and tilts the map |
| Hold mouse button | Black hole pulls the code in |
| Release mouse button | Blast and screen glitch |
| Hover a county | Highlights it and decrypts its info |
| `/` then type then `Enter` | Search and highlight a county |
| `Space` | Pause or resume the spin |
| `M` | Mute or unmute sound |

## On your phone

It works on mobile. Open the live link and use touch:

| Touch | Result |
|---|---|
| Drag a finger | Scatters the code |
| Press and hold | Black hole pulls the code in |
| Lift your finger after holding | Blast |
| Tap a county | Highlights it and shows its info |
| Buttons (top right) | Pause spin, mute, search a county |

## Run it

1. Download or clone this repo.
2. Open `index.html` in any modern browser.

```bash
git clone https://github.com/bolong-olong/Rada-Yoh.git
cd Rada-Yoh
# then just open index.html
```

## Host it free on GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site goes live at `https://bolong-olong.github.io/Rada-Yoh/`.

## Customize

Near the top of the script in `index.html`:

| Setting | What it does |
|---|---|
| `K` | Strength of the curve. Smaller is flatter and larger is rounder (default `2.2`). |
| `S` | Spacing of the code inside counties. Smaller is denser and slower. |
| `CITY` | List of city nodes. Add your own `[name, longitude, latitude]`. |
| Intro text | Edit the strings in the `intro()` function. |

## How it works

1. County polygons are embedded in the page as simplified GeoJSON.
2. At load, each county is filled with points (and its border traced with more points).
3. Longitude and latitude are wrapped onto a very large sphere so the surface bends slightly.
4. Each point is a glyph with its own position, velocity and spring, which gives the cursor physics.
5. A canvas draws everything about 60 times per second.

## Data credit

County boundaries come from the open [`mikelmaron/kenya-election-data`](https://github.com/mikelmaron/kenya-election-data) repository. Please check that repo's license and terms before reusing the data in other projects. County codes and HQ towns are included from general knowledge, so open an issue if you spot a mistake.

## Roadmap

- [ ] Real county stats (population, area) on hover
- [ ] Screenshot export button
- [ ] Election results mode
- [ ] Three.js version with a true 3D globe

## License

MIT. Add a `LICENSE` file (GitHub can generate one when you create the repo). Replace `[Your Name]` below.

---

Built by [**bolong-olong**](https://github.com/bolong-olong). Rada yoh? Welcome to the matrix, Kenyan edition.
