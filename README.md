# Kinetic Bloom

An interactive 3D generative botanical artwork built with **Three.js** and **MediaPipe HandLandmarker** — grow, bloom, orient, zoom, customize, and record exotic flowers directly with your hands in the browser. Zero build step, zero backend.

## Features

- **6 Procedural Flower Species** (+ **Mixed Exotic Garden** & **Custom Mix** to combine any subset):
  - **Bat Plant** (*Tacca chantrieri*)
  - **Moth Orchid** (*Phalaenopsis*)
  - **Passion Flower** (*Passiflora*)
  - **Bird of Paradise** (*Strelitzia reginae*)
  - **Spider Lily** (*Lycoris radiata*)
  - **Mayflower** (*Epigaea repens*)
- **Per-Flower Bloom Directions**: global presets or **Custom (Per-Flower)** with an interactive 3D corner direction sphere and smoothly bending Cubic Bezier stems.
- **Color Palettes & Interactive Color Wheel**: Botanical Natural, Prism Multi-Color, themed palettes, and a custom **Color Wheel** with harmony modes (Split-Complementary, Complementary, Analogous, Monochrome, Manual 2-Color Contrast) plus per-flower color overrides.
- **Botanically Accurate Foliage**: species-matched leaves, **Custom (Pick Stem Nodes)** 3D click-to-grow leaf placement, and **No Leaves**.
- **Ambient Particles**: Fireflies, Sparkle Dust, Rising Embers, Falling Mist, Orbiting Halo, or **None**, with predefined multi-color flower palettes and a custom color picker.
- **Capture Studio**: hides all UI for clean full-resolution **Photo (PNG)** and **Video (WebM/MP4)** recording with a 3-second countdown, live timer, and instant local download or discard.

## Hand Controls

| Hand Pose | Action |
| :--- | :--- |
| **Index + thumb only** (middle, ring, pinky curled) | **Left hand** = Grow plant · **Right hand** = Bloom flowers |
| **1 open palm — Left only** | 360° Rotate & vertical tilt (hold near left/right edge for continuous spin) |
| **1 open palm — Right only** | Zoom **in** (move up) and **out** (move down) |
| **2 open palms** | Freezes all values |
| **Index finger over menu** | Pinch (or hold 0.85s) to open dropdowns, pick options, or drag sliders |

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `G` | Cycle Hand Mode (**Auto Smart** / **Grow & Bloom** / **Rotate & Zoom**) |
| `A` | Toggle natural **Auto-Rotate** |
| `D` | Toggle **Auto Demo** (when off, manual Grow & Bloom sliders appear) |
| `R` | Generate a new plant shape |
| `H` | Hide / show control panel |

## Run Locally

Webcam hand tracking requires `https://` or `http://localhost`:

```bash
python3 -m http.server 8643
# Open http://localhost:8643 in Chrome, Edge, or Safari and allow camera access
```

## Deploy (Vercel / GitHub Pages / Netlify)

This project is a single static `index.html` with no build step:

- **Vercel**: import this repository → set Framework Preset to **Other** → Deploy.
- **GitHub Pages**: go to **Settings → Pages → Deploy from a branch (`main` / root)**.
- **Netlify / Cloudflare Pages**: connect the repository with an empty build command and publish directory `.`.
