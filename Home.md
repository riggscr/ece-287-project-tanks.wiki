# FPGA Tanks! — Home

Welcome to the official documentation for the **FPGA Tanks!**! This project is a hardware-accelerated, retro-style 2-player tank combat game implemented in Verilog and deployed on the DE1-SoC development board.

---

## Project Overview
* **Concept:** We created a multiplayer PvP game where each player takes control of either a red or blue tank. Each player receives a flag in their own color when they destroy the opposing tank by shooting them. After a player receives
three flags, they must land one more shot to win a gold flag!
* **Key Features:**
  * Our game runs entirely on the DE1-SoC FPGA board.
  * The games is controlled by a PS/2 keyboard that plugs directly into the DE1-SoC.
  * Custom sprite rendering and tile-based map engine.
  * Collision detection and projectile destruction physics.
---

## Quick Start & Controls
* **HOW TO START:** [Our project's README file contains bootup instructions](../blob/tanks_beta/README.md)
* **Player 1 Controls:**
  * Move: `[W: FORWARD, D: ROTATE CLOCKWISE, A: ROTATE COUNTER-CLOCKWISE]`
  * Fire: `[E]`
* **Player 2 Controls:**
  * Move: `[I: FORWARD, L: ROTATE CLOCKWISE, J: ROTATE COUNTER-CLOCKWISE]`
  * Fire: `[O]`
* **System Controls:**
  * Turn the game on/off: `[SW0]`
---
---

## Wiki Navigation
Use the sidebar or the links below to explore the technical documentation:

1. **[[Problem Description]]** — What we wanted to create
2. **[[Background Info]]** — Inspiration and what we used to get started
3. **[[Design Description]]** — A description of our Verilog modules and how they work together to create our game
4. **[[Results]]** — What we accomplished.
5. **[[Conclusion]]** — What we learned and what we can do to improve our design.
6. **[[Project Images]]** — A video demonstration and other related images.
7. **[[Citations]]** — Sources we used to help us along the way.

---

## Contributors & Acknowledgments
* **[Michael Elsass]** — PS/2 Keyboard control implementation / Game Logic Design
* **[Charlie Riggs]** — Game Sprite Design / Game Logic Desig 
* *Special thanks to [Dr. Peter Jamieson for providing the VGA skeleton and github user DinuDiana for the PS/2 Keyboard Modules].*

