# Drive Mad Clone

A physics-based driving game inspired by **Drive Mad**. Drive a wobbly little car across
6 obstacle courses — ramps, gaps, rolling boulders, spikes, and spinning blades — and reach
the finish flag without flipping over. The whole game is a single file: `index.html`.

## How to play it (open the file)

1. Get the file `index.html` onto your computer (download it from this repo, or clone the repo).
2. Open it in a web browser:
   - **Double-click** `index.html`, **or**
   - Right-click → **Open With** → Chrome, Edge, Safari, or Firefox.
3. That's it — the game runs entirely in the browser, no install needed.

> **Note:** You need an internet connection the **first time** you open it, because the physics
> engine (Matter.js) is loaded from a CDN (`cdn.jsdelivr.net`). If the page looks blank or the
> car doesn't move, check your connection and reload.

## Controls

| Key | Action |
| --- | --- |
| `→` or `D` | Drive forward (gas) |
| `←` or `A` | Reverse |
| `↑` / `W` and `↓` / `S` | Tilt the car forward / back while airborne (to land on your wheels) |
| `R` | Restart the current level |
| `N` | Next level |
| `P` | Previous level |

On a **phone or tablet**, on-screen `◀` and `▶` buttons appear automatically — tap and hold
to drive each direction.

You can also pick any level from the dropdown in the top-right, and hit **Restart** there.

## Goal

Reach the red **F** (finish) flag. You lose if you:

- **Flip over** and stay upside down,
- **Fall off** the bottom of the world, or
- **Hit a spike**.

Your best completion time for each level is saved in your browser, so you can try to beat it.

## Levels

1. **Warm Up** — gentle ramps to learn the controls.
2. **Bumpy Road** — a wavy stretch with some loose crates.
3. **The Gap** — build speed and jump the gap.
4. **Boulder Trouble** — dodge rolling boulders and a falling crate.
5. **Spike Pit** — clear a pit lined with spikes.
6. **Spinner Alley** — thread between rotating blades.

Have fun, and remember: tilt mid-air to keep your wheels down!
