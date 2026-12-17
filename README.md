# Duck's Pond Escape

A browser-based pixel-art maze game. No build step or external libraries are required.

## Publish with GitHub Pages

1. Open this repository's **Settings** tab.
2. In the left sidebar, select **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then click **Save**.
5. Wait for the Pages deployment to complete. Your game URL will be:

   https://aigamemaker85.github.io/duck-game-AI-/

## Controls

- **W A S D** or arrow keys — move.
- **E** — thrust forward. Breaks a gray stone directly in front of the duck. Three charges per maze; refills on the next maze.
- **P** — pause or resume.
- Touch/click movement buttons are also available.

## Features

- Endless procedurally generated mazes that grow to a maximum size.
- Destructible gray stone blocks and indestructible green hedge walls.
- Duck walking, idle, blinking, and thrust animations.
- Cosmetic rewards for streak milestones, including rewards through Maze 1000.
- Automatic browser save and JSON export/import backups.
- Offline caching after the first successful visit in a browser that supports service workers.

## Progress and privacy

Progress is saved in the browser's local storage on the published site. It is specific to that browser and device and is not cloud-synced. Use **Customize → Export backup** to keep a copy. Clearing browser site data can erase autosave.

The game does not send progress to a server. GitHub Pages sites are public, so do not put personal information in this repository.
