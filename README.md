Honk and Bonk is ready live now :
tap and have unlimited fun  : https://gigglematch.ai.studio


# Giglematch
A hilarious 2-player local physics brawler where bouncy ducks battle on a tilting pond seesaw with frying pans, rubber chickens, banana peels and more. Knock your rival into the water, dodge the shark, and use special powers to win. Play 2P or vs a bot (Easy/Medium/Hard). Built with React, TypeScript, Vite and HTML5 Canvas.

# 🦆 Honk & Bonk

A hilarious 2-player local physics brawler. Two bouncy ducks battle on a tilting pond seesaw using frying pans, rubber chickens, banana peels and more. Knock your rival into the water to score!

Built with **React 19 + TypeScript + Vite**, rendered on an HTML5 canvas with a custom physics engine and Web Audio sound effects.

## ✨ Features

- **2-player local mode** or **1P vs Bot** (Easy / Medium / Hard)
- **Tilting seesaw platform** that shifts with each duck's weight
- **Weapons:** Frying Pan, Rubber Chicken, Banana Peel, Spring Glove, Air Horn, Pop Toaster
- **Special powers:** Bubble Shield, Rage Fire, Warp Blink, Tidal Wave
- **Hazards:** a shark lurks below the pond
- First to **5 points** wins the match
- Pause, mute, and mobile-friendly layout

## 🎮 Controls

| Action | Player 1 | Player 2 |
| ------ | -------- | -------- |
| Move   | `A` / `D` | `←` / `→` |
| Jump   | `W` | `↑` |
| Bonk   | `S` | `↓` |
| Power  | `Q` | `/` |

Global: `Enter` Start · `P` Pause · `M` Mute

## 🚀 Run Locally

**Prerequisites:** [Node.js](https://nodejs.org/) 18+

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
npm install
npm run dev
```

Then open http://localhost:3000.

## 🛠️ Scripts

| Command | Description |
| ------- | ----------- |
| `npm run dev` | Start the dev server on port 3000 |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Type-check with TypeScript |

## 📁 Project Structure

```
src/
├── App.tsx              # App shell and game loop wiring
├── components/          # Title screen, HUD, status modal
└── game/
    ├── engine.ts        # Physics, collisions, weapons, bot AI
    ├── renderer.ts      # Canvas drawing
    ├── audio.ts         # Sound effects
    ├── constants.ts     # Tuning values, palette, weapon/bot configs
    └── types.ts         # Shared types
```

## 📄 License

MIT: feel free to use, modify and share.
