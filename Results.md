# Results

## Overview
We successfully synthesized, programmed, and tested our 2-player Verilog tank battle game on the FPGA board with VGA output and PS/2 keyboard input. Players can rotate and drive both tanks in 8 directions, fire projectiles, score points reflected on the top flag HUD, and reset rounds or matches.

## Hardware & Gameplay Demonstration
- **Display Output:** Verified the 160×120 virtual arena (scaled to 640×480 VGA), border, `"tanks!"` title, barriers, 8-directional Blue and Red tank sprites, bullets, and HUD flags.
- **Controls & Scoring:** Verified two-player PS/2 controls (`W/A/D` + `E` for Blue Tank; `I/J/L` + `O` for Red Tank), switch debouncing, hit detection, and round/game resets.
- **Hardware Debugging:** Used `LEDR[7:0]`, `LEDR[8]`, and `LEDR[9]` to confirm PS/2 scan codes, break (`0xF0`) key-release handling, and scan-ready status.

## Synthesis & Performance Notes
- **Compilation:** Completed in Quartus Prime with zero errors and generated the `.sof` programming file.
- **Frame & Movement Cadence:** Tuned tank and bullet update rates using `TANK_FRAME_DIV` and `BULLET_FRAME_DIV` alongside pending input latches so brief key presses still register cleanly.

## Known Limitations
- ## Known Limitations
* **No Bullet Ricochet:** Projectiles do not bounce or reflect off arena walls or barriers; instead, bullets terminate upon striking a boundary, tank, or opposing projectile. We scoped out ricochet physics to keep collision checks and projectile state updates deterministic within frame timing constraints.
* **No Starting Menu:** The game does not include a title or mode-selection menu screen. Once reset is released (`SW[0]`), the arena initializes directly into active gameplay with the `"tanks!"` banner displayed in the top HUD strip.
* **Single Arena Map:** Matches are played on a single fixed arena layout rather than supporting multiple selectable maps or stage layouts. We focused on getting reliable 8-directional movement, sprite cleanup, hit detection, and flag scoring working cleanly on one well-tested arena first.