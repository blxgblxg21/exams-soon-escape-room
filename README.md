# EXAMS SOON: Escape Room

3D browser game — 9 stages, escape your teachers!

First-person 3D classroom escape game built with [Babylon.js](https://www.babylonjs.com/). In each stage, collect the required items, avoid the teacher guarding the classroom, open the green door and escape before time runs out. If the teacher catches you, you lose 10 seconds and return to the start of the stage; exam papers cost you 5 seconds.

## Play

- Open `index.html` in a modern browser (or play the GitHub Pages version of this repository, if enabled).
- Original Babylon.js Playground version: https://playground.babylonjs.com/#A4IHQ8#1

## How to play

- **W A S D** (or arrow keys) — move
- **Mouse** — look around (click to lock the pointer, or drag)
- **Shift** — run

Complete each stage's objective, open the green door, and escape!

## The 9 stages

1. Gestion de projet de filière animale — Mme BERBER A 📁 x3 (120s)
2. Connaissances et maîtrises des systèmes d'élevage — M. BERROUAGUIA 🌾 x4 (120s)
3. Amélioration génétique — M. BERROUAGUIA 🧬 x4 (135s)
4. Maîtrise de la qualité des produits d'origine animale — Mme BENKRIZI / Mme MOULAI HACEN 🥛 x5 (135s)
5. Hygiène alimentaire des produits animaux — Mme BOUDEROUA 🧼 x5 (150s)
6. Biologie et physiologie intégrée du muscle — Mme KHAOUCHENE 💪 x5 (150s)
7. Méthodologie de recherche et expérimentation — Mme OULD KADDOUR 📄 x6 (165s)
8. Traçabilité dans les industries d'élevage — M. EL AFFIFI 🏷️ x6 (165s)
9. Mécanisation dans les productions animales et bâtiments d'élevage — M. BARKA ⚙️ x7 (180s)

## System requirements

- **RAM:** 4 GB minimum, 8 GB recommended
- **GPU:** WebGL2-capable graphics card (recommended)
- **Browser:** Chrome (or another modern browser) with hardware acceleration enabled

Graphics quality (High / Medium / Low) can be changed on the game's start screen.

## About the code

`index.html` loads Babylon.js from its official CDN (cdn.babylonjs.com) and runs the exact game code saved in the Babylon.js Playground (the `createScene` function), adapted minimally to run standalone: full-screen canvas, engine, scene, render loop and resize handling.
