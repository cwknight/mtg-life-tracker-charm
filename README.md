# MTG Life Tracker for Muse Charm

A Magic: The Gathering life tracker built for the Muse Charm's round 480×480 screen.

Two players, life totals starting at 20 (with a 20/40 starting-life toggle), big molded tap targets for ±1 and ±5, and poison counters for both players. The whole layout is shaped to the Charm's round glass — the header is a single continuous bar that wraps the camera cutout, and the outermost life buttons are organic kidney shapes that follow the curve of the screen rather than plain rectangles parked inside it.

## What it is

- A single self-contained HTML file (`index.html`) that runs as a Muse Space on the Muse Charm at 480×480.
- Two-player life tracking: tap ±1 / ±5 zones to adjust each total.
- Poison counters (− / count / +) along each player's panel edge.
- Reset control in the header bar.
- Light and dark grimoire themes (parchment & gold leaf / deep charcoal & gold leaf).

## Install / use

1. Add `index.html` as a Space in Muse and open it on your Charm — or ask your Muse to build/install it for you from this repo.
2. Tap START, pick 20 or 40 starting life, and tap the shaped zones to change totals. Poison counters sit at the bottom edge of each panel.

No build step, no dependencies, no network calls beyond a Google Fonts stylesheet.

## Author

Chris Knight ([@cwknight on Threads](https://www.threads.com/@cwknight))
