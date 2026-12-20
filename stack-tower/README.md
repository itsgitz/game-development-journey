# Stack Tower

A one-tap tower stacking game for phones and desktop, built with plain HTML5 Canvas and JavaScript. No engine, no build step, no image files — every building, tree, cloud and star is drawn in code.

## How to play

- From the menu, pick a **Level** (each with its own **Goal**) or **Endless**.
- Tap anywhere (or press **Space**) to drop the sliding floor onto the tower.
- Whatever hangs over the edge gets cut off, so the tower narrows.
- Land within a few pixels for a **Perfect!** — three in a row grows the floor back.
- Keep climbing: the sky turns from day to sunset to a starry night.

## Deploy

Static files, no build step.

### Vercel
1. In Vercel, choose **Add New → Project** and import `itsgitz/game-development-journey`.
2. Set **Root Directory** to `stack-tower`.
3. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
4. Deploy. No `vercel.json` is needed.

Pushes to `master` deploy to production. Each pull request gets a preview URL.

### Run locally
Just open `index.html` in a browser, or serve the folder:

```sh
npx serve stack-tower
# or
python3 -m http.server -d stack-tower
```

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
