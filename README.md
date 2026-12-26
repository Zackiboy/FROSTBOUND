# FROSTBOUND

**A stylised 3D winter business simulator with an angled, isometric camera.**

Start with a tiny riverside food business in a frozen wilderness. Catch fish, prepare food, serve customers, earn money, and reinvest in upgrades and automation.

> **Project status:** Early playable prototype. The Frozen River is the only fully playable region at the moment.

## The gameplay

Your first business is beside a frozen river. Build up your operation one order at a time:

1. **Fish** — Walk to the fishing dock and catch a fish.
2. **Cook** — Take the raw fish to the cooker.
3. **Prepare** — Use the cutter to turn the cooked fish into a portion.
4. **Sell** — Bring the prepared food to the serving counter to complete an order and earn **$25**.
5. **Upgrade** — Spend your earnings on faster equipment and automation.

### Upgrades and automation

The prototype includes these purchase options:

| Upgrade | Cost | What it does |
| --- | ---: | --- |
| Better fishing rod | $35 | Speeds up fishing and unlocks a second rod at the pier. |
| Faster cooker | $45 | Reduces the time needed to cook fish. |
| Faster cutter | $55 | Reduces the time needed to prepare fish. |
| Cooker worker | $90 | Automatically processes raw fish when you are not doing another task. |
| Cutter worker | $110 | Automatically processes cooked fish when you are not doing another task. |
| Conveyor belt | $140 | Automatically sells prepared portions. |

Worker characters now appear beside their stations when hired. Their processing is automated, with simple idle movement.

## Controls

| Key | Action |
| --- | --- |
| **W A S D** | Move around the world relative to the angled camera |
| **Shift** | Run |
| **E** | Interact with a nearby station |

The game uses a fixed angled/isometric camera. Walk close to the fishing pier, cooker, cutter, serving counter, or region gate to see the upgrades attached to that location. The starter area begins with exactly one fishing rod. Buying the rod upgrade speeds up fishing and unlocks a second rod. Fish swim downstream through the lagoon and loop back to the upstream end. The game currently expects a keyboard; dedicated touch controls are not implemented.

## Run the game locally

FROSTBOUND is a static browser game. There is no build step or package installation required.

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Start a local web server:

   ```bash
   python -m http.server 8000
   ```

4. Open [http://localhost:8000](http://localhost:8000) in a modern browser.

You can also use a local development server such as the **Live Server** extension in Visual Studio Code.

**Internet connection required:** Three.js and the fonts are loaded from external CDNs.

## Publish with GitHub Pages

To host the game as a website:

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the **main** branch and the **/(root)** folder.
5. Save and wait for GitHub Pages to publish the site.

Once GitHub Pages is enabled and the deployment succeeds, the site should be available at:

**https://zackiboy.github.io/FROSTBOUND/**

## Current prototype scope

### Implemented

- Stylised snowy environment with a blue animated lagoon, layered pine trees, icy shoreline, broad timber boardwalk, detailed shopfront, and decorated work stations.
- Sculpted fish models, a detailed winter character, customer and hireable worker avatars.
- Station-specific upgrade cards that appear beside the relevant machine when the player walks nearby.
- One fishing rod at the start; a second rod appears only after purchasing the fishing-rod upgrade.
- A school of fish swims downstream through the lake, with tail and fin movement, then loops back upstream.
- Procedural wood and snow textures, warm lanterns, supply crates, barrels, snowdrifts, and animated snowfall.
- Angled isometric camera and camera-relative character movement.
- Fishing, cooking, cutting, and serving interactions.
- Customer character, cash, order counter, and upgrade panel.
- Faster cooking and cutting upgrades.
- Cooker and cutter automation, plus automatic selling with the conveyor belt.
- A Snowy Forest unlock button and basic chapter progression state.

### Not implemented yet

- A fully playable Snowy Forest or other additional regions.
- New products, resources, and business systems for later levels.
- Character selection or character customisation.
- Advanced worker animations and detailed character customisation.
- Saved progress or save/load settings.

- Dedicated mobile or touch controls.

## Technology

- HTML, CSS, and JavaScript
- [Three.js](https://threejs.org/) for 3D graphics
- Three.js loaded as an ES module from jsDelivr

## Repository

[View the FROSTBOUND source code on GitHub](https://github.com/Zackiboy/FROSTBOUND)
