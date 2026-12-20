# Stack Tower

A one-tap tower stacking game for phones and desktop, built with plain HTML5 Canvas and JavaScript. No engine, no build step, no image files — every building, tree, cloud and star is drawn in code.

## How to play

- Tap anywhere (or press **Space**) to drop the sliding floor onto the tower.
- Whatever hangs over the edge gets cut off, so the tower narrows.
- Land within a few pixels for a **Perfect!** — three in a row grows the floor back.
- Keep climbing: the sky turns from day to sunset to a starry night.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy to Vercel

1. Push this repository to GitHub.
2. In Vercel, click **Add New → Project** and import the repository.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Click **Deploy**. Every push to `main` redeploys automatically.

## What's inside

| Concept | Where in `index.html` |
| --- | --- |
| Game loop & delta time | `frame()` |
| Placing & cutting blocks | `placeBlock()` |
| Camera follow (smooth lerp) | `update()` → `camY` |
| Seeded random for stable art | `mulberry32()`, `hash()` |
| Parallax skyline & clouds | draw section |
| Sky color by height | `lerpColor()` |
| Sound | `beep()` (Web Audio API) |

## License

MIT
