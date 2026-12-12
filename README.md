# Sunflower Point-Lines

A single-file WebGL animation of a sunflower plant, rendered entirely using thousands of tiny points and thin lines against a black background.

Built with native HTML, CSS, JavaScript, and WebGL, without external libraries or a build process.

> **Live Demo:** Enable GitHub Pages (`Settings → Pages → Deploy from branch: main`) to host it at `https://dharaneezh.github.io/Sunflower/`.

## Preview

The following image illustrates the visual output of the project.

![Sunflower preview](preview.png)

## What's in the Scene

- **Three upright sunflowers:** Golden-angle phyllotaxis seed disks (`GOLDEN = π * (3 - √5)`) surrounded by two layers of veined ray petals and overlapping green bracts.
- **One nodding sunflower:** Tilted downward with a curved stem.
- **One closed bud:** A green core wrapped in spiralled bracts with ray tips peeking through.
- **Serrated leaves:** Pinnate-veined green leaves procedurally generated from individual points.
- **Bristly stems:** Ribbed, tapering stems connecting the flowers, bud, and leaves.
- **Connecting lines:** Subtle background threads between nearby surface points.
- **Drifting golden pollen:** Floating pollen motes rising gently around the flower heads.
- **Organic animation & breeze:** Slow breathing-like movement, heliotropic cursor tracking, surface ripples, and toggleable wind gusts.

## Technologies Used

- **HTML5** — Canvas and document structure.
- **CSS3** — Full-screen presentation and minimal auto-fading HUD.
- **JavaScript** — Procedural geometry generation and animation logic.
- **WebGL** — GPU-accelerated point and line rendering.

No external libraries or frameworks are required.

## Run It

Simply open `index.html` in a modern browser with WebGL support, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Controls

| Input          | Effect                                                           |
| -------------- | ---------------------------------------------------------------- |
| Move the mouse | Gently tilts toward the cursor (heliotropism)                   |
| Click & drag   | Smoothly orbits 360° around the plant (touch supported)          |
| Scroll wheel   | Zooms in and out                                                 |
| `1` – `4`      | Switch natural moods (Noon Sun, Golden Hour, Morning Dew, Ring of Fire) |
| `W`            | Toggle wind gust / breeze                                        |
| `R`            | Regrow the plant with a new random seed                          |
| `S`            | Save a PNG snapshot of the current frame                         |
| `Space`        | Pause / resume the animation                                     |

## Tweaking It

All settings and scene-generation logic are contained in `index.html`.

| What                       | Where                                                                      |
| -------------------------- | -------------------------------------------------------------------------- |
| Randomized layout          | `DEFAULT_SEED` at the beginning of the script (or press `R` to regrow)     |
| Flower positions and sizes | `F` array inside `buildScene()`                                            |
| Nodding flower             | `nod` object inside `buildScene()`                                         |
| Bud position and size      | `bud` object inside `buildScene()`                                         |
| Leaf positions and sizes   | `addLeaf()` calls inside `buildScene()`                                    |
| Color moods                | `PALETTES` array (Noon Sun, Golden Hour, Morning Dew, Ring of Fire)        |
| Seed disk phyllotaxis      | `addDisk()`                                                                |
| Ray petal shape            | `petalSurface()` and `rayOpts()`                                           |
| Connecting lines           | Connection-generation section inside `buildScene()`                        |
| Wobble and shimmer         | `flow()` function in the vertex shader                                     |

## Project Structure

```text
.
├── index.html
├── README.md
└── preview.png
```
