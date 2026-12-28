# WILDBOUND — Open World Monster Survival Prototype v0.2

Wildbound is an original browser-based 3D survival-adventure prototype. It uses Three.js as a rendering library over WebGL; it does **not** use Unity, Unreal, Godot, CryEngine, or another traditional game engine. Player movement, creature state logic, gathering, crafting, survival, projectile logic, weather, and saving are application code.

## Run

Requires a modern WebGL 2 browser and an internet connection for the Three.js ES module CDN import.

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Controls

- WASD: move
- Mouse: look (click the world to capture pointer)
- Shift: sprint
- Space: jump
- E: gather nearby resource
- F: melee attack
- Q: elemental projectile ability
- 1–6: select fire / water / electric / nature / ice / dark affinity
- V: toggle first-person / third-person camera
- C: craft and place campfire
- B: build a basic shelter
- P: plant a gathered seed
- H: transfer resources to shelter storage
- I: inventory and crafting
- M: frontier map
- Esc: pause / release pointer

On touch devices, basic movement and gather/attack/ability buttons are shown. Desktop is the recommended test platform.

## Implemented in v0.2

- WebGL 3D world with procedural rolling terrain, forest, snowland and desert resource regions, lake, ruins, trees and rocks.
- Third-person and first-person camera toggle; keyboard movement, sprint, jump, mouse look and mobile action controls.
- Dynamic day/night lighting and stars; changing clear/rain/mist weather with rain particles and fog.
- Six original placeholder creature species: fire, water, electric, nature, ice and dark.
- Creature roaming, sleeping, eating, hunting, fleeing, territorial skirmishes, close attacks and elemental ranged attacks.
- Player melee combat and selectable elemental projectile ability.
- Wood, stone, ice and seed gathering; inventory and crafting interface.
- Campfire, basic shelter, storage chest, planting/growing seed plots, food and hunger/health/stamina survival.
- Local browser save/load for player position, vitals, day cycle and inventory.
- Basic generated ambient tone using Web Audio after user interaction.

## Not yet complete — do not mistake this for a finished AAA release

The following original brief requirements still need substantial production work: authored high-detail creature and player models; proper skeletal animation and motion capture; unique per-creature attack animations and ability effects; full terrain texturing and biome transitions; caves with interiors; real swimming and climbing; robust physics and collision; a fully editable building grid and storage UI; mature farming; boss encounters; monster taming/companions; advanced elemental weakness/resistance balancing; dynamic questing and exploration discovery; real environmental audio assets and music; sophisticated water/reflections; true chunk streaming and LOD; settings and graphics presets; automated browser/device testing; and Android packaging. Current models are procedural placeholders and world content is a bounded procedural test world, not a seamless production open world.

## Architecture

- `main.js`: Three.js rendering plus custom gameplay, world placement, AI state logic, combat, survival, crafting, weather and save systems.
- `index.html`: HUD, menus and input controls.
- `style.css`: visual interface styling.

Three.js is not used as a game engine; it supplies scene graph, geometry, materials, camera, lighting and WebGL rendering utilities. No traditional game engine is included.
