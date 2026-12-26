# FROSTBOUND

**A stylised 3D winter fishing and food-stall simulator built with Three.js.**

Build 2026.12.26.11 adds unlimited same-type carrying stacks and automatic cooker/cutter input boxes. Fishing remains manual.

Walk around a frozen riverside market, catch fish, carry ingredients between machines, cook and prepare meals, and serve a moving queue of customers. Build 2026.12.26.9 adds larger fish and plated meals, plus automatic walk-over collection at all three pickup squares.

> **Project status:** Early playable prototype. Frozen River is the playable region; Snowy Forest is still an unlock placeholder.

## Play

When GitHub Pages is enabled for the `main` branch and `/(root)` folder, the game is available at:

**https://zackiboy.github.io/FROSTBOUND/**

The project is a static browser game. No package installation or build step is needed.

## Gameplay loop

1. **Fish at the pier.** Fishing is still manual: walk to the fishing spot and press `E`. Watch the float for a bite. Each catch appears on the blue pickup square beside the rod. You can catch as many as you like before collecting them; walk across the blue square to carry the whole raw-fish stack.
2. **Cook automatically.** Walk the raw-fish stack into the blue input box in front of the cooker. The full stack is dropped into the machine and the oven starts cooking automatically. No `E` press or batch-size limit is needed.
3. **Collect cooked fish.** Cooked fish appear on the orange pickup square beside the oven. Walk across it to carry the whole cooked-fish stack.
4. **Cut automatically.** Walk the cooked-fish stack into the orange input box in front of the cutter. The cutter automatically prepares the whole stack. Finished meals appear on the green pickup square; walk across it to carry the whole meal stack.
5. **Serve meals.** Carry enough finished meals to the serving counter and press `E` to serve the order. The game lets you carry an unlimited stack of the same type at once; the floating label shows how many are in your stack. Every fourth order asks for two meals.
6. **Collect payment.** Customer payments build up as one cash stack on the gold square beside the counter. Walk across it to carry all waiting cash, then press `E` at the serving counter to bank it. Cash stacks have no carrying limit.

Use the purple floor squares to find upgrades. You still have to fish at the pier yourself; the cooker and cutter only process fish after you put the matching stack into their front input boxes.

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
| **E** | Fish at the pier, serve a meal, or bank carried cash at the serving counter. Pickup squares collect automatically, and machine input boxes automatically accept matching fish stacks. |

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
