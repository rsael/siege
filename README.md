# Ashes of Heaven

Real-time WebGPU medieval siege of ~11,000 soldiers in a single 204 KB HTML file. No pre-renders, no external models, textures, or audio assets.

**Live demo:** [sael.net/siege](https://sael.net/siege)

![Siege towers advancing on the fortified city](screenshots/siege.jpg)

## Specs

- **File:** Single [`index.html`](index.html) (`204 KB` / `208,544 bytes`, zero external assets)
- **Three.js:** `r187` (`0.187.0`)
- **Renderer:** WebGPU (`WebGPURenderer` + TSL, automatic WebGL2 fallback)
- **Pipeline:** MRT per-pixel motion blur, bokeh depth of field, bloom, light shafts, lens flare, 32³ 3D film LUT, FXAA
- **Scene:** ~11,000 soldiers, 9 scrubbable chapters (noon to nightfall), free-roam camera, procedural geometry, textures, fire/smoke sprites, and Web Audio soundscape
- **Made with:** Astra 6.3

## Screenshots

| | |
| --- | --- |
| ![Aerial view of the 11,000-soldier army](screenshots/army.jpg) | ![Flaming trebuchet volley mid-flight](screenshots/fireball.jpg) |
| ![Siege tower drawbridge onto the ramparts](screenshots/drawbridge.jpg) | ![Assault on the breached city gates](screenshots/gates.jpg) |
| ![Close-quarters battle on the burning ramparts at dusk](screenshots/rampart.jpg) | ![Nightfall over the burning city and siege camp](screenshots/nightfall.jpg) |

## Run locally

Open [`index.html`](index.html) in a WebGPU-capable browser, or serve it locally:

```bash
npx serve .
```
