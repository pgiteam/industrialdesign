# Four everyday products

An interactive page showing four everyday products as live 3D models, with the design thinking behind each one.

**View it:** https://pgiteam.github.io/industrialdesign/

## The products

| Product | Design idea | Try it |
|---|---|---|
| Desk organizer | One sweeping edge joins a tall cup and a low tray, so the shape shows where things go | Drop in pencils and clips, change the size |
| Boxed tote | Two corner cuts give the bag a floor without adding a pattern piece | Fold it from flat pattern to finished bag, change the fabric |
| Water bottle | The narrow waist is the handle | Change the grip and height, lift the cap, watch the capacity |
| Motion night light | It lights only when the room is dark and someone moves | Set the room light, walk past |

## How it works

- Every model is drawn in code from its dimensions in millimeters. No 3D files are loaded.
- Moving a slider rebuilds the shape, so the proportions can be tested live.
- The tote folds along the same lines as its sewing pattern: panels cut 380 x 450 mm, with a 50 mm square removed from each lower corner.
- The night light follows the same rules as an Arduino version with a motion sensor, a light sensor and an LED.

## Built with

HTML, CSS, JavaScript and [Three.js](https://threejs.org/) 0.180, all in `index.html`. Three.js and the Figtree font load from the web, so the page needs an internet connection.

## Change it

Open `index.html` in a text editor. Each product has its own numbered section in the script:

- **Starting sizes:** look for `size` or `state` near the top of a section.
- **Colors:** search for `matte(` in the script, or `--bg` in the styles.
- **Night light timing:** `DARK_BELOW`, `HOLD_MS` and `FADE_MS`.

## Status

These are design concepts. They show form and behavior, and haven't been tested as finished products.

## Copyright

© 2026 Rachael O. Afolabi. All rights reserved.
