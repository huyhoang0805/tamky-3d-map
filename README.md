# Tam Kỳ 3D

A 3D map of the whole Tam Kỳ area in Quảng Nam, Vietnam, that runs in the browser: 87,282 buildings, 109,092 trees and 3,480 roads over 15 × 18 km, built from open map data and drawn with three.js. The interface is in Vietnamese.

Open it: https://tamky-3d-map.vercel.app

![Tam Kỳ 3D on the Balanced preset: the city centre, the Bàn Thạch river and place labels](docs/preview.webp)

## What you can do

- Drag to pan, right-drag or two fingers to rotate, scroll or pinch to zoom.
- Fly to the overview or one of 10 places (the city centre, Quảng trường 24/3, Chợ Tam Kỳ, Biển Tam Thanh and others).
- Move the clock from 05:00 to 21:00, or jump to day or night; the sky and the light follow.
- Turn traffic, clouds, store pins and labels on or off.
- Pick a graphics preset (Nhẹ, Cân bằng, Chân thực, Cực đại) or set 11 options yourself, watch frame rate and GPU time live, run a benchmark of the four presets, and read a table of which technique each preset uses.

## How it performs

Measured on the Balanced preset at 1600 × 900 on a laptop with an NVIDIA RTX 3050: 60 fps, 7.8 ms of GPU time per frame, 1.30 million triangles in 145 draw calls; the first frame shows after 1.3 s and the whole city is built after 3.4 s. Numbers will differ on other machines; the graphics panel shows them live.

## How it is built

three.js r186 on WebGL 2, with its own GLSL shaders and post-processing through EffectComposer. The four presets change how the city is drawn, not only its resolution:

| | Nhẹ (light) | Cân bằng (balanced) | Chân thực (realistic) | Cực đại (maximum) |
|---|---|---|---|---|
| Render path | LDR, straight to screen | HDR and post-processing | HDR and post-processing | HDR and post-processing |
| Shading | Stylised | PBR (GGX), textures baked in Blender | PBR (GGX), baked textures | PBR (GGX), baked textures |
| Sun shadows | None | 2K map, PCF 4 | 4K map, PCF 12 | 4K map, PCF 12 |
| Anti-aliasing | None | FXAA | SMAA | MSAA 4× and SMAA |
| Ambient occlusion | None | None | GTAO at half resolution | GTAO |
| Water | Sine ripples | Waves and Fresnel | Waves and Fresnel | Planar mirror |
| Trees | Low-poly | Leaf cards | Leaf cards | Leaf cards |
| Facades | Procedural windows | Normal map | Normal map and parallax occlusion | Normal map and parallax occlusion |
| Resolution, tree density | 75%, 50% | 100%, 75% | 100%, 100% | 150%, 100% |

The data is preprocessed into compact files in `data/`: buildings, trees and roads as packed binary (roads as 16-bit coordinates in half-metre steps, tree positions delta-encoded), land cover and water baked into textures, facades and leaves in texture atlases. The area is split into 8 × 9 chunks of 2 km, described in `data/tk-meta.json`. The binary files are wrapped in base64 JSON because the page was first published on a host that does not serve arbitrary binary files.

## Run it locally

Needs Node 18 or newer; nothing to install.

```
npm start
```

Then open http://localhost:4173/. The page loads its data with `fetch`, so opening `index.html` straight from the disk does not work.

Any static host can serve the folder as it is (Vercel, Netlify, Cloudflare Pages, GitHub Pages): no build step. The live site is deployed on Vercel from the `main` branch, so every push to `main` updates it.

## Repository layout

```
index.html        page, styles and interface markup
app.js            the application, a minified production build (three.js included)
data/             map data, textures and their licence
scripts/serve.mjs dependency-free static server for local preview
docs/preview.webp screenshot used above
docs/og.jpg       1200 × 630 image shown when the link is shared
```

`app.js` is the production build of the December 2026 version. Its readable source is not in this repository yet; it will go into `src/` together with its build script.

## Data and credits

- Map data © OpenStreetMap contributors, Overture Maps Foundation and Protomaps. The derived data in `data/` is available under the Open Database License 1.0; see [data/LICENSE.md](data/LICENSE.md).
- Store pins and their numbers are illustrative, not real stores.
- three.js, MIT licence. Be Vietnam Pro font, SIL Open Font License, loaded from Google Fonts.
