# Whateversville

A procedural small-town generator. Every visit (or every seed) charters a brand-new
district of Greater Whateversville, complete with:

- 🗺️ An official (badly surveyed) SVG map — streets, landmarks, a pond, trees, a compass
- 🏛️ A town name, motto, founding year, population, weather, and official town animal
- 👵 Six notable citizens with jobs and quirks, one of whom is Mayor-for-Now
- 📰 The local paper's front page

## Running it

Open `index.html` in a browser. That's it — no build, no dependencies, no network.

## Sharing a town

Every town is derived deterministically from the seed in the URL hash
(`index.html#123456789`), so a link *is* the town. The "Copy link" button
hands you the deed.

## How it works

A tiny seeded PRNG ([mulberry32](https://gist.github.com/tommyettinger/46a874533244883189143505d203312c))
drives everything: mad-libs word banks for names, mottos, quirks, and headlines,
and a placement pass that lays roads, then seats buildings along them, then
scatters trees and a pond into whatever land is left over — with collision
checks so the pond doesn't end up in the middle of Old Turnip Rd.
