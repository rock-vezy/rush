# RVezy Wreck Rush

A three-level match-3 browser game. Single self-contained `index.html` — no build step, no dependencies. Open it in a browser or play the hosted version.

## Play

- **Local:** open `index.html` in any modern browser.
- **Hosted:** _(GitHub Pages URL goes here once enabled)_

## Levels

1. **Wreck Rush** — Swap adjacent RVs to line up 3+. Every line is an insurance claim; bigger lines pay more. Rack up the most damage in 90 seconds. Earn a **tree** power-up every 5,000 damage (drag it onto the board to knock out a plus of tiles).
2. **Quote Rush** — You're the garage estimator. Match tools/parts; every line item is auto-padded **×3**. Inflate the repair quote as high as you can. Rescue power-up: **red tape** (clears a whole row). *Paperwork* feel — red-pen strikethroughs and shredded paper instead of explosions. Unlocked by reaching $15,000 in Wreck Rush.
3. **The Negotiation** — Haggle the padded quote back **down**. A line clears every connected matching tile with it, and the price drops in ever-smaller bites (diminishing returns). No power-ups. Unlocked by reaching $50,000 in Quote Rush; the starting price carries over from your Quote Rush run.

## How to play

- **Swap:** drag a tile onto an adjacent one, or tap a tile then tap its neighbor.
- Progress and unlocks are saved in your browser (localStorage).

## Tech

Plain HTML5 canvas + vanilla JavaScript in one file. Tiles are drawn as recolorable vector silhouettes, so no image assets are required.
