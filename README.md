# FROSTBOUND

**A stylised 3D winter business simulator built with Three.js.**

The current build adds a visible fishing cast-and-reel sequence, a raw-fish basket, a hinged furnace with animated fire, fish moving through cooking and cutting stations, plated meal outputs, a moving customer queue, saved progress, and richer winter colours.

Start with one fishing rod beside a frozen river. Catch fish, prepare meals, serve a moving line of customers, and reinvest your earnings in equipment and automation.

> **Project status:** Early playable prototype. Frozen River is the only fully playable region; later regions are still planned.

## Play

When GitHub Pages is enabled for the `main` branch and `/(root)` folder, the game is available at:

**https://zackiboy.github.io/FROSTBOUND/**

The project is a static browser game. No package installation or build step is needed.

## Gameplay loop

1. **Fish** at the pier. Press E to cast; watch the bobber dip, then see the fish pulled out and placed in the raw-fish basket. You begin with exactly one starter rod.
2. **Cook** raw fish at the cooking station. Your character loads the fish into the furnace; the door closes, flames ignite, and the fish is cooked.
3. **Prepare** cooked fish at the cutting station. The knife animates as the fish is cut, and a plated meal appears at the counter.
4. **Serve** the customer at the counter to earn `$25` per portion.
5. **Upgrade** your stations, hire workers, and install a conveyor belt.

Customers walk toward the counter in a queue. The order panel shows the next order and your current raw, cooked, and ready stock. Every fourth order asks for two portions.

## Upgrades

Upgrade cards appear beside the station they belong to when you walk nearby.

| Upgrade | Cost | Effect |
| --- | ---: | --- |
| Better fishing rod | $35 | Speeds up fishing and adds a second rod. |
| Faster cooker | $45 | Reduces manual cooking time. |
| Cooker worker | $90 | Automatically cooks one fish at a time. |
| Faster cutter | $55 | Reduces manual preparation time. |
| Cutter worker | $110 | Automatically prepares one portion at a time. |
| Conveyor belt | $140 | Automatically delivers completed orders when a customer is waiting. |

Workers operate on timed cycles rather than processing every frame. The conveyor only completes a real customer order when enough prepared portions are available.

## Controls

| Key | Action |
| --- | --- |
| **W A S D** | Move relative to the angled camera |
| **Shift** | Run |
| **E** | Use a nearby fishing or work station |

The game currently expects a keyboard; dedicated touch controls are not implemented.

## Progress saving

Cash, inventory, completed orders, purchased upgrades, hired workers, and the conveyor purchase are saved in the browser's local storage. Progress is stored on the device and browser where you play; it is not synced across devices.

## Run locally

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Start a local web server:

   ```bash
   python -m http.server 8000
   ```

4. Open [http://localhost:8000](http://localhost:8000) in a modern browser.

An internet connection is required because Three.js and web fonts are loaded from external CDNs.

## Publish with GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the **main** branch and **/(root)** folder.
5. Save and allow GitHub Pages to deploy.

## Current features

- Angled, isometric 3D camera and camera-relative movement.
- Snowy riverside environment with pine trees, lanterns, crates, barrels, snowfall, textured boardwalk, brighter turquoise lagoon, a faceted mountain skyline, and translucent shoreline ice crystals.
- Eight sculpted fish swim downstream, animate their tails and fins, and loop upstream.
- One starter rod; the second rod appears only after the fishing upgrade is purchased.
- Station-specific upgrade cards that appear beside the relevant station.
- Fishing with an animated cast, bobber bite, visible fish reeling arc, and raw fish added to a basket.
- Cooking with a hinged furnace door, visible loading action, flame meshes, orange fire glow, and cooked fish output.
- Cutting with an animated knife and visible plated meal output.
- Serving removes the plated meal from the counter and completes the customer order.
- Moving customers with a visible queue and order requirements.
- Animated cooker steam, lantern flicker, and simple hired-worker arm animations.
- Stock and order HUD.
- Timed cooker and cutter worker automation.
- Animated conveyor belt that automatically fulfils eligible customer orders.
- Local save and restore for cash, stock, orders, and upgrades.
- Snowy Forest unlock placeholder.

## Planned work

- A fully playable Snowy Forest and more distinct regions.
- New products, resources, machinery, and progression for each region.
- Character selection and customisation.
- More detailed worker animations and customer behaviours.
- More varied customer orders and additional upgrade paths.
- Dedicated mobile controls.

## Technology

- HTML, CSS, and JavaScript
- [Three.js](https://threejs.org/) 0.160.0
- ES modules served from jsDelivr

## Repository

[View the FROSTBOUND source code](https://github.com/Zackiboy/FROSTBOUND)
