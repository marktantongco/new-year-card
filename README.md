<div align="center">

<img src="assets/hero.svg" alt="Good, and not enough — a New Year card" width="100%" />

# Good, and not enough

**A New Year card in two registers, built for one person and one morning.**

[![Live — GitHub Pages](https://img.shields.io/badge/Live-GitHub%20Pages-a8802f?style=for-the-badge&logo=githubpages&logoColor=white)](https://marktantongco.github.io/new-year-card/)
[![Deploy — Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://new-year-card-one.vercel.app)
[![No build step](https://img.shields.io/badge/build-none-2f6f4f?style=for-the-badge&logo=html5&logoColor=white)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-c8a86a?style=for-the-badge)](#license)

</div>

---

## Welcome

The year was good. That is the problem and the gift: good is a floor, not a ceiling.

This card takes the honest shape of a move — **see through**, **seek truth**, **break through**, then the fourth beat the other three exist to reach: **say yes**. It is a door you tap, a poem you turn over, and two registers of the same poem so the recipient can pick the voice that lands.

No countdown. No confetti. A quiet Friday, a resignation letter to old habits, a sister who quotes scripture and names the fear out loud, and Jesus underneath all of it — the ground, not the prize.

> **Behold, I make all things new. And he said unto me, Write** — Revelation 21:5, KJV

## The journey

<img src="assets/journey.svg" alt="Journey: see through, seek truth, break through, say yes" width="100%" />

```mermaid
flowchart LR
    A[See through<br/>the warm room] --> B[Seek truth<br/>the letter, the Friday]
    B --> C[Break through<br/>the sister who names it]
    C --> D[Say yes<br/>hands, not crowd]
    D --> E[Beginnings Church<br/>the purpose: commit fully]
```

## What is here

| File | What it is |
|:--|:--|
| `index.html` | The card. A shut door on a warm ground; tap to turn; two register pills; the poem on the back. |
| `text.html` | The January 1st message that primes the card instead of surprising it. |
| `assets/hero.svg` | The banner above. |
| `assets/journey.svg` | The journey diagram. |
| `vercel.json` | Security headers and asset caching for Vercel. |
| `.github/workflows/pages.yml` | GitHub Pages deploy on push to `main`. |

## Run it

No build step, no dependencies, no bundler. Open `index.html` in a browser, or:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

**GitHub Pages** — push to `main`; the workflow in `.github/workflows/pages.yml` publishes the repo root. Enable Pages under *Settings → Pages → Source: GitHub Actions* once.

**Vercel** — import the repo at [vercel.com/new](https://vercel.com/new). Framework preset *Other*, no build command, output directory `.`. `vercel.json` supplies the headers.

## Design notes

- **Two registers, one poem.** Rhymed and free verse are switchable, because a voice that moves one reader can miss another.
- **The door is shut on load.** The card opens on a deliberate tap; the back closes the same way.
- **Portrait, 330 × 548.** Sized to a phone, not a desktop.
- **Palette.** Warm taupe door, cream paper, one gold. Cormorant Garamond for the headline, EB Garamond for the poem, Inter for chrome only.
- **The fold is honest.** The fade marks where the poem continues; the hint says *scroll to read*.

## Send plan

Text on **January 1st**. Card on **January 2nd**. The text is the knock; the card is the door.

## License

MIT.
