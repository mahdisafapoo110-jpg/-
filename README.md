# ARENA STRIKE

A modular, browser-based single-player tactical FPS built with Three.js and Vite. The industrial district, weapons, lighting, particles, and audio are generated procedurally; no downloaded assets are required.

## Run locally

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
```

Open the local address printed by Vite. Build and verify the production bundle with `npm run build`; preview it with `npm run preview`.

## Publish on GitHub Pages

The workflow in `.github/workflows/deploy.yml` builds and publishes the game whenever changes are pushed to `main`. In the repository's **Settings → Pages**, set the build and deployment source to **GitHub Actions**. The first deployment can also be started manually from the Actions tab.

The build uses relative asset paths, so the generated `index.html` works at the site root or under a project subpath. The `dist` folder contains the deployable site: `index.html` and its `assets` folder. If the repository's default branch is not `main`, update the workflow trigger to match it.

## Controls

- **WASD** move, **mouse** aim, **Shift** sprint, **Space** jump
- **Left mouse** fire (hold for automatic weapons), **R** reload
- **1 / 2** switch the two equipped weapons
- **Esc** releases the pointer and pauses; click Resume to continue

Choose weapons before deployment. Settings (sensitivity, sound volume/effects, quality, render scale, crosshair color, difficulty, score limit, duration and head bob) are saved in local storage. The minimap only reveals the hostile as a short-lived red ping after the AI fires.

## Game systems

The match contains a large procedural urban/industrial arena, collision-aware first-person movement, five distinct weapon configurations, hitscan and moving energy projectiles, independent health and +10-per-hit scoring, AI patrol/search/chase/combat/reload/retreat behavior, difficulty profiles, minimap pings, tactical HUD, round redeployment, pause/restart and timed/score-limit match results. Reaching zero health ends the current round; score persists between redeployments until the score limit or match timer ends the match.

World collision and character movement use lightweight axis-aligned arena colliders, avoiding a native physics dependency and keeping the build browser-only. Models, textures, and sound effects are procedural. The current build is a playable foundation, not a photorealistic asset pack or networked multiplayer game.
