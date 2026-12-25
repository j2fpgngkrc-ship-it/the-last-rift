# THE LAST RIFT — Chapter 1: Dead City

A browser-based, low-poly 3D first-person survival-horror prototype built with Three.js.

## Run
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`
4. Visit http://localhost:8000

A local server is recommended because browsers restrict JavaScript modules opened through `file://`. On iPhone, upload the extracted project to an HTTPS static host (for example, a GitHub Pages site) or use a compatible online editor; then open the hosted URL in Safari. The touch controls appear automatically on touch devices.
Internet access is required on first load for the Three.js module loaded from jsDelivr.

## Controls
- WASD: move
- Mouse: look (click the game to capture the pointer)
- E: interact, collect, read, install relay fuses, activate relay
- Left mouse: fire pulse weapon
- Shift: sprint
- F: flashlight
- 1: use medkit
- Esc: pause

## Current playable scope
- First-person movement and mouse look
- City plaza, ruined buildings, underground corridors and lab
- Fog, lighting, low-poly props, floating pickups and environmental notes
- Health, stamina, pulse cells, scrap, medkits and relay fuses
- Three-node relay puzzle
- Stalker enemy and Warden boss encounter
- Checkpoint save/continue via browser localStorage
- Pause and chapter-ending screens

## Known prototype limitations
- This is a compact vertical-slice prototype, not a finished commercial game.
- Geometry is procedural and intentionally simple; there are no imported character animations or authored texture maps.
- Audio is limited to synthesized interaction/combat cues; there is no finished soundtrack or voice acting.
- Save data is local to the browser profile and device.
- Collision is simple axis-aligned blocking; enemy navigation is direct pursuit rather than navmesh pathfinding.
- The boss weak point is represented by the glowing chest core; the prototype currently accepts hits on the boss body as well.
- The underground gate and relay progression are gameplay triggers, not a full cinematic sequence.

## Continue development
Recommended next step: migrate the prototype into Godot 4 or a modular Three.js project with separate scene, player controller, enemy AI, inventory, quest, audio and save modules. Replace procedural geometry with optimized authored low-poly assets, add navmesh navigation, proper weapon feedback, accessibility settings, automated browser tests and a content pipeline.
