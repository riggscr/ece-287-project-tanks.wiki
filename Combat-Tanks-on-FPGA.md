# FPGA Tanks! — Home

Welcome to the official documentation for the **FPGA Tanks!**! This project is a hardware-accelerated, retro-style 2-player tank combat game implemented in Verilog and deployed on the DE1-SoC development board.

---

## Project Overview
* **Concept:** We created a multiplayer PvP game where each player takes control of either a red or blue tank. Each player receives a flag in their own color when they destroy the opposing tank by shooting them. After a player receives
three flags, they must land one more shot to win! 
* **Key Features:**
  * Our game runs entirely on the DE1-SoC FPGA board.
  * The games is controlled by a PS/2 keyboard that plugs directly into the DE1-SoC.
  * Custom sprite rendering and tile-based map engine.
  * Collision detection and projectile destruction physics.
---

## Quick Start & Controls
* **Bitstream Flashing:** Brief instructions or a link to the setup guide to load the `.bit` / `.sof` file onto the board.
* **Player 1 Controls:**
  * Move: `[W: FORWARD, D: ROTATE CLOCKWISE, A: ROTATE COUNTER-CLOCKWISE]`
  * Fire: `[E]`
* **Player 2 Controls:**
  * Move: `[I: FORWARD, L: ROTATE CLOCKWISE, J: ROTATE COUNTER-CLOCKWISE]`
  * Fire: `[O]`
* **System Controls:**
  * Reset Game: `[SW0]`
---
---

## Wiki Navigation
Use the sidebar or the links below to explore the technical documentation:

1. **[[Problem Description]]** — Setting up the project in Vivado/Quartus, pin constraints (`.xdc`/`.qsf`), and synthesis.
2. **[[Background Info]]** — Detailed breakdown of top-level modules, clock domains, and data paths.
3. **[[Design Description]]** — VGA/HDMI timing, sprite memory layout (BRAM), and map rendering.
4. **[[Results]]** — State machines, fixed-point movement, and bounding-box collision math.
5. **[[Conclusion]]** — Controller protocols, debouncing logic, and sound synthesis.
6. **[[Project Images]]** — Testbenches, waveform analysis, and hardware debugging tips.
7. **[[Citations]]** — Lessons learned, timing closure notes, and planned features (e.g., AI bots, power-ups).

---

## Contributors & Acknowledgments
* **[Michael Elsass]** — PS/2 Keyboard control implementation / Game Logic Design
* **[Charlie Riggs]** — Game Sprite Design / Game Logic Desig 
* *Special thanks to [Dr. Peter Jameison and ].*
