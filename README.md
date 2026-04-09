# Design Effects

A browser-based image effects tool. No dependencies, no install — open and use.

**Live:** https://design-effects.vercel.app

---

## Effects

| Effect | Description |
|--------|-------------|
| **Dither** | 6 algorithms (Floyd–Steinberg, Atkinson, Stucki, Bayer 8×8, Halftone, Noise) · 7 palettes |
| **Circular Blur** | Tilt-shift depth-of-field — circle, ellipse, rect focus · vignette |
| _more coming_ | ... |

## Usage

Drop any image → tweak settings → save PNG.

Click **Randomize** for instant random combinations.

For Circular Blur — click anywhere on the result image to reposition the focus point.

---

## Run locally

```bash
# just open in browser
open public/index.html

# or serve with npx
npx serve public -p 3000
```

## Deploy

Hosted on [Vercel](https://vercel.com) — auto-deploys on push to `main`.

---

## Roadmap

- [x] Dither
- [x] Circular Blur
- [ ] Glitch
- [ ] Pixel Sort
- [ ] Chromatic Aberration
- [ ] ASCII Art
- [ ] Halftone (color)
- [ ] Oil Paint
