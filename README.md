# WILDBOUND — Visual Upgrade Prototype v0.3

A browser-based 3D monster-survival prototype. Three.js is used as a rendering library only; player movement, creature behaviour, gathering, crafting, survival and world logic are custom JavaScript.

## What's improved in v0.3

- Procedural ground, bark, foliage and stone texture maps generated at runtime with CanvasTexture.
- Rolling terrain, ridgelines, snowy mountain peaks and more readable forest silhouettes.
- More detailed tree models with trunks, branches and layered foliage.
- Distinct creature silhouettes and elemental anatomy for the six prototype creatures.
- More detailed player adventurer model with hood, tunic, shoulder pieces, boots and cape.
- Mobile virtual joystick, drag-to-look camera and action buttons inspired by modern mobile survival controls.
- Frontier map panel with biome regions, waterway and live player marker.
- Terrain-height-aware player and creature placement.

## Run locally

Serve this folder using a local HTTP server (ES modules do not reliably run from `file://`). For example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a modern browser. An internet connection is currently required to load Three.js from jsDelivr.

## GitHub Pages

Upload `index.html`, `main.js`, `style.css`, and `README.md` directly to the repository root. Do not upload only the ZIP file. In Settings → Pages choose **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Controls

### Desktop
- WASD: move
- Mouse: camera look (click the game to capture pointer)
- Shift: sprint
- Space: jump
- E: gather
- F: melee attack
- Q: elemental skill
- 1–6: choose elemental skill
- V: first-/third-person camera
- I: inventory and crafting
- M: map
- B: build shelter
- P: plant seed
- H: transfer items to storage
- Esc: pause

### Mobile
- Left virtual joystick: movement
- Drag the world view: camera look
- RUN, JUMP, PICK, BAG, ATTACK and SKILL buttons: actions

## Honest status

This is an improved playable prototype, not a finished AAA game. The textures are procedural and the models are custom assembled geometry, not high-detail scanned or professionally sculpted assets. Full skeletal animation, advanced physics, proper swimming/climbing, complete building placement, boss encounters, soundscape, robust chunk streaming and device profiling remain future work. Browser runtime and real-device performance testing are still required.
