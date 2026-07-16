# KM-7 · Kinetic Mask

**Recovered field unit for form-from-motion illusions.**

Dense noise. A hidden payload scraped as an *exact patch* of that noise. Two independent motion layers. Your visual system does the rest.

**Live demo →** [ademvessell.github.io/kinetic-noise](https://ademvessell.github.io/kinetic-noise/)

![status](https://img.shields.io/badge/optic-armed-8a7340?style=flat-square)
![stack](https://img.shields.io/badge/stack-single%20HTML%20file-c4a35a?style=flat-square)
![deps](https://img.shields.io/badge/deps-none-3a3428?style=flat-square)

## What it is

A browser tool that demonstrates **kinetic camouflage / form-from-motion** (NeoCaptcha-style):

1. Generate a full-field granular noise plate  
2. Cut a mask (text, shapes, or uploaded image)  
3. **Copy the exact noise under that mask** — not fresh random pixels  
4. Animate background and payload on separate tracks  

When the payload moves against a scrambling field, form coheres. Hold transport and it dissolves.

## Run locally

No build. Open the file:

```bash
open index.html
# or
python3 -m http.server 8080
# → http://localhost:8080
```

## Controls (short)

| Bay | Knobs |
|-----|--------|
| **Field noise** | Palette, grain, aperture, entropy seed |
| **Mask payload** | Glyph / shapes / plate image, scale, cohesion, edge bleed |
| **Transport** | Clock rate, drive mult |
| **Payload drift** | Velocity, bearing, track mode |
| **Ground static** | Full scramble, crawl, Brownian, frozen, spark |

**Keys:** `Space` hold/run · `R` scramble field · `C` rescrape patch  

**Export:** WebM / GIF strip · still PNG frame  

## Stack

- One self-contained `index.html`
- HTML5 Canvas, pure JS
- No frameworks, no npm, no CDN runtime (fonts load from Google if online; system mono works offline)

## Provenance

Original build under [Arkhē](https://github.com/AdemVessell) research / creative tools.  
Inspired by form-from-motion demos and motion-based CAPTCHA aesthetics — **inspired-by, not a fork.**

## License

MIT — take it, hide secrets in static, send weird links to friends.
