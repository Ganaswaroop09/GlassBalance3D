# Glass Balance 3D

A ball-balancing game on a red glass bridge in the sky. You steer a ball along a narrow deck with gaps cut into it, through turns and spirals, to a far platform. Eight courses, longest is 720 m.

Play: <https://glassbalance3d.vercel.app/>

## Controls

| | |
| --- | --- |
| Move | Arrow keys or `W` `A` `S` `D`, or the on-screen pad |
| Look | Drag anywhere on the screen to orbit the camera |
| Turns | Bridges never turn by themselves, hold forward with left or right |
| Panels | `Esc` closes a panel |

Progress (best distance and best score per course) is kept in `localStorage` on the device. Nothing is sent anywhere.

## What is in this repo

The game is a plain static site with no build step. The Android app in this repo is a WebView that loads the same folder from the APK's assets, so the browser and the app always ship the same code.

```
app/src/main/assets/glass_balance_3d/   the game
  index.html                            markup for the HUD and panels
  style.css                             all styling
  game.js                               three.js scene, courses, movement, HUD wiring
  three.min.js                          three.js r132, bundled, no CDN
  fonts/                                Instrument Serif and IBM Plex, self-hosted woff2
app/                                    Android wrapper (Kotlin, Jetpack Compose, WebView)
vercel.json                             serves the game folder as the site
```

## Run it locally

```bash
cd app/src/main/assets/glass_balance_3d
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` from the filesystem works too, except that some browsers refuse to load fonts from `file://`.

## Deploy

`vercel.json` sets `outputDirectory` to the game folder with no install or build command, so a push to `main` is the whole deploy. Nothing needs to be built.

Two rules that will break the deploy if they are changed:

1. **Commits must be authored as `karrigana13@gmail.com`.** Vercel blocks any deployment whose commit email it cannot match to a GitHub account, and reports it as "The deployment was blocked because the commit email could not be matched to a GitHub account."
2. **Do not change `outputDirectory` in `vercel.json`.** The site is the folder inside the Android assets, deliberately, so there is one copy of the game.

## How the UI is built

The HUD is an instrument panel rather than a set of floating glass cards: ink plates with sharp corners, cream type, hairline rules, and a single vermilion accent taken from the bridge itself. Type is Instrument Serif for names and titles, IBM Plex Sans for prose, IBM Plex Mono for every number and label. All three are self-hosted in `fonts/`, so the page has no third-party requests.

`game.js` owns the DOM contract. Every element the HUD needs is addressed by id from `game.js`, so if you restructure `index.html`, keep these ids:

`txt-level`, `txt-level-index`, `txt-level-length`, `txt-level-cps`, `txt-progress-pct`, `bar-progress`, `progress-ticks`, `txt-score`, `txt-best`, `checkpoint-txt`, `banner-container`, `level-list`, and the button and modal ids in `initDOM()`.

Course data, physics, camera and collision all live in `game.js`. The eight courses are the `COURSES` array; each one is a length, a width, a speed, a list of checkpoints, a list of gaps and a `curveAt(s)` function that returns curvature along the bridge.

## Rendering notes

**Shaders run in `highp`.** A course is 720 m long, so the deck's vertices carry world coordinates in the hundreds. `mediump` is 16-bit on most phone GPUs, and at 200 m a 16-bit coordinate only resolves to about 12 cm, which is 4% of the deck's width: the deck's edges tore into teeth and its lighting collapsed far down a course. `pickShaderPrecision()` asks the device for `highp` and falls back to `mediump` only when the device reports nothing better. Do not hard-code `precision: 'mediump'` in the renderer.

**The deck is opaque.** It was 0.92 alpha, which let the bright sky through and turned the red to pink. For the same reason the slab's underside has its own pale glass material: a red, unlit underside drew as a black void under the bridge.

## Credits

three.js r132 (MIT) is bundled in `three.min.js`. Instrument Serif, IBM Plex Sans and IBM Plex Mono are SIL Open Font License 1.1.
