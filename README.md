# FROSTBOUND

**A stylised 3D winter fishing and food-stall simulator built with Three.js.**

Build 2026.12.26.10 adds a physical cash collection and banking loop, plus purple upgrade squares beside stations.

Walk around a frozen riverside market, catch fish, carry ingredients between machines, cook and prepare meals, and serve a moving queue of customers. Build 2026.12.26.9 adds larger fish and plated meals, plus automatic walk-over collection at all three pickup squares.

> **Project status:** Early playable prototype. Frozen River is the playable region; Snowy Forest is still an unlock placeholder.

## Play

When GitHub Pages is enabled for the `main` branch and `/(root)` folder, the game is available at:

**https://zackiboy.github.io/FROSTBOUND/**

The project is a static browser game. No package installation or build step is needed.

## Gameplay loop

1. **Fish at the pier.** Walk to the fishing spot and press `E`. Your character stands still holding the rod in both hands. Watch the float for a bite; the fish is reeled out of the water and appears in the blue square beside the rod. Walk across the blue square to collect it automatically.
2. **Load the oven.** Walk to the cooker while carrying the fish and press `E`. The oven door opens and the fish is placed inside. A larger oven can hold more fish at once.
3. **Cook the batch.** When the oven is loaded, press `E` at the cooker to operate the lever and ignite the furnace. Bigger cooked fish appear in the orange square beside the oven; walk across it to collect one automatically. Filling an upgraded oven to capacity starts cooking automatically.
4. **Cut the fish.** Carry cooked fish from the orange square to the cutter and press `E` to slice it. Larger plated meals appear in the green square beside the cutter; walk across it to collect one automatically. A wide cutter can process two fish in one batch.
5. **Serve the meal.** Carry the finished plate to the serving counter and press `E`. The plate is placed for the customer and payment appears as a cash bundle on the gold square beside the counter. Walk across the gold square to carry the cash, then return to the serving counter and press `E` to bank it. Banked cash can be spent on upgrades.

You must walk between the pier, oven, cutter, serving counter, and cash square yourself. Movement pauses while fishing or operating a machine. Every fourth order asks for two portions. Purple floor squares mark station upgrades; approach a station to open its upgrade card.

## Upgrades

Upgrade cards appear beside the station they belong to when you walk nearby.

| Upgrade | Cost | Effect |
| --- | ---: | --- |
| Better fishing rod | $35 | Improves fishing and adds a second rod. |
| Faster cooker | $45 | Reduces manual cook time. |
| Cooker worker | $90 | Automatically cooks available raw stock. |
| Wider oven | $160 | Adds a second chamber; holds 2 fish per batch. |
| Large oven expansion | $320 | Adds a third chamber; holds 3 fish per batch. |
| Faster cutter | $55 | Reduces manual preparation time. |
| Cutter worker | $110 | Automatically prepares available cooked stock. |
| Wide cutter | $130 | Adds a second cutting position and processes 2 fish per batch. |
| Conveyor belt | $140 | Automatically delivers eligible completed orders when a customer is waiting. |

Workers operate on timed cycles rather than processing every frame. The conveyor only completes an order when enough prepared portions are available on the serving counter.

## Controls

| Key | Action |
| --- | --- |
| **W A S D** | Move relative to the angled camera |
| **Shift** | Run |
| **E** | Fish, load/cook, cut, serve, or bank carried cash at the serving counter. Food and cash squares collect automatically when you walk over them. |

The game currently expects a keyboard; dedicated touch controls are not implemented.

## Progress saving

Cash, inventory, completed orders, bought machine upgrades, hired workers, the conveyor, and carried/loaded fish are saved in the browser's local storage. Progress is stored on the device and browser where you play; it is not synced across devices.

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

- Angled isometric camera and camera-relative movement.
- Winter riverside environment with layered pine trees, textured boardwalk, lanterns, barrels, crates, rocks, crystals, snowfall, mountains, and aurora ribbons.
- More detailed winter explorer, including a beanie, scarf, backpack, coat details, face, gloves, boots, and animated walking gait.
- Customers and hired workers use the same detailed character model; the customer queue walks and animates.
- Detailed fish models with eyes, fins, gills, scales, and moving tails.
- Fish swim down the lagoon and the starter float bobs while fishing.
- One starter rod; the second rod appears only after the fishing upgrade is purchased.
- Player-held fishing rod, stationary casting, bite animation, visible fish reeling arc, and fish carried in the player's hands.
- Separate oven loading and cooking actions, hinged door, animated lever, fire, glow, and steam.
- Oven expansion with 2-fish and 3-fish batch capacities.
- Cooked fish carried to the cutting board; animated knife and optional dual-position cutter upgrade.
- Finished meals carried to the serving counter and placed for customers.
- Moving customer queue, one- and two-portion orders, stock HUD, and station-specific upgrade cards.
- Timed cooker and cutter worker automation and a conveyor that fulfils eligible orders.
- Local save and restore for cash, stock, orders, upgrades, worker hires, and machine contents.
- Snowy Forest unlock placeholder.

## Planned work

- A fully playable Snowy Forest and more distinct regions.
- New products, resources, machinery, and progression for each region.
- Character selection and customisation.
- More varied customer orders and additional upgrade paths.
- Dedicated mobile controls.

## Technology

- HTML, CSS, and JavaScript
- [Three.js](https://threejs.org/) 0.160.0
- ES modules served from jsDelivr

## Repository

[View the FROSTBOUND source code](https://github.com/Zackiboy/FROSTBOUND)
