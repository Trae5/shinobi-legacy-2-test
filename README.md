# Shinobi Legacy 2 — Test Build

**Role:** Testing, staging, and experimental repository.  
**Status:** TEST / NOT THE MAIN LIVE REPOSITORY · default branch: `main`

Use this repository to validate changes, diagnose bugs, and test experiments before they are promoted to the main game. Treat builds and features here as potentially unstable.

## Current documented slice
The existing project notes describe a Three.js character/camera slice:
- Three.js r160 vendored in `/lib` (no CDN dependency).
- WASD movement, drag orbit, scroll zoom.
- Camera presets 1/2/3: follow, shoulder, cinematic.
- Archive build referenced at `/classic`.

These details may lag behind the actual test build; update this section when the test project's scope changes.

## Promotion workflow
1. Make/test changes here first.
2. Record the tested change and build/version.
3. Verify compatibility and stability.
4. Promote only approved changes to [shinobi-legacy-2](https://github.com/Trae5/shinobi-legacy-2).

**Do not treat this repository as the live/main project.**

Related: [Main Remastered repo](https://github.com/Trae5/shinobi-legacy-2)

Studio Ashfall · Shinobi Saga