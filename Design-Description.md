## System Overview
**FPGA Tanks!** is a fully hardware-implemented, two-player tank combat game written in Verilog and deployed on the **Terasic DE1-SoC** FPGA board (`CLOCK_50`, 50 MHz). The top-level module (`vga_driver_to_frame_buf.v`) coordinates five major hardware subsystems through a central Finite State Machine (FSM):

1. **VGA Display & Framebuffer Engine** (`vga_frame_driver.v`, `vga_frame.v`, `vga_driver.v`)
2. **PS/2 Keyboard Input & Scancode Decoder** (`ps2.v`, `SIPO.v`, `latch_D_ck.v`, `verificare.v`)
3. **Tank Movement, Rotation & Sprite Rendering** (`Blue_Tank.v`, `Red_Tank.v`, `btankmap.v`, `rtankmap.v`)
4. **Projectile Physics & Hit Detection** (`bluebullet.v`, `redbullet.v`)
5. **Arena Geometry, HUD & Scoring Logic** (`barriers.v`, `flagmap.v`, `top_wall.v`, `bottom_wall.v`, `left_wall.v`, `right_wall.v`)

An active-low reset on `SW[0]` (debounced via `debounce_switches`) initializes the entire system.

---

## 1. VGA Display & Virtual Framebuffer
The FPGA outputs standard **640 × 480** VGA video (`VGA_R/G/B`, `VGA_HS`, `VGA_VS`, `VGA_CLK`, `VGA_BLANK_N`, `VGA_SYNC_N`). Because on-chip FPGA block RAM cannot store a full 24-bit `640 × 480` framebuffer, the design uses a **160 × 120 virtual resolution** (`19,200` words × 24-bit RGB), where each virtual pixel is scaled up to a **4 × 4 block** of physical VGA pixels (`PIXEL_VIRTUAL_SIZE = 4`).

- **Memory Addressing:** Virtual coordinates `(x, y)` map to framebuffer address `120 * x + y`.
- **Buffered Scanout:** `vga_frame_driver` encapsulates three on-chip RAM blocks (`the_vga_draw_frame` plus ping-pong buffers `vga_memory0` and `vga_memory1`). Game logic writes pixels to `the_vga_draw_frame` while VGA scanout reads cleanly without screen tearing.
- **Color Palette:**
  - Desert arena background: `#F7D88F`
  - Arena border: `#FF781F`
  - Barriers: `#D77643` fill with `#181425` 1-pixel dark outline
  - Blue tank, bullets, and flags: `#4A4AF7`
  - Red tank, bullets, and flags: `#ED0909`
  - Victory gold flag: `#FEAE34`

---

## 2. PS/2 Keyboard Interface & Controls
The `ps2` module receives serial keyboard data over `PS2_CLK` and `PS2_DAT`:
- Synchronizes the asynchronous PS/2 clock and data lines into the 50 MHz FPGA clock domain (`latch_D_ck`).
- Shifts incoming 11-bit PS/2 frames using a Serial-In Parallel-Out shift register (`SIPO`).
- Verifies frame integrity (start/stop bits in `verificare` and odd parity via `xnor`) before asserting `new_code` (`scan_ready`) with the 8-bit `scan_code`.

In `vga_driver_to_frame_buf.v`, a scancode decoder tracks both **make** (press) and **break** (`0xF0` prefix) codes so both players can hold multiple keys simultaneously. Short taps for turning and firing are also latched into pending flags (`*_turn_cw_pending`, `*_turn_ccw_pending`, `*_bullet_pending`) so quick presses are never dropped between game ticks.

| Action | Blue Tank (P1) | PS/2 Scancode | Red Tank (P2) | PS/2 Scancode |
| :--- | :---: | :---: | :---: | :---: |
| Move Forward | `W` | `0x1D` | `I` | `0x43` |
| Rotate Counter-Clockwise | `A` | `0x1C` | `J` | `0x3B` |
| Rotate Clockwise | `D` | `0x23` | `L` | `0x4B` |
| Fire Projectile | `E` | `0x24` | `O` | `0x44` |

Onboard LEDs (`LEDR[9:0]`) expose `scan_code`, `ignore_next`, and `scan_ready` for hardware debugging.

---

## 3. Tank Logic, 8-Way Movement & Sprites
Each player's tank is managed by a dedicated module (`Blue_Tank.v` and `Red_Tank.v`) running a 4-state FSM (`START` → `DONE` → `KEY_SEL` → `MOVE` → `DONE`) triggered every **3 VGA frames** (`TANK_FRAME_DIV = 2`, ~20 steps/sec):

- **Spawn Positions:** Blue spawns on the left at `(5, 60)` facing East (`0`); Red spawns on the right at `(140, 60)` facing West (`4`).
- **8-Way Rotation:** Direction is encoded as `0–7` (E, SE, S, SW, W, NW, N, NE). A rotation cooldown (`key_sel_counter = 4`) paces turning so holding `A`/`D` or `J`/`L` gives smooth, controllable aiming.
- **Collision Checking:** Before committing a forward move to `(next_X, next_Y)`, each tank checks:
  1. Outer arena boundaries (`left_wall`, `right_wall`, `top_wall`, `bottom_wall`)
  2. Tank-vs-tank `9 × 9` bounding-box overlap
  3. All 7 arena barriers via `barriers.v` (`box_size = 8` for a `9 × 9` footprint)
- **Sprite ROMs:** Combinational lookup tables (`btankmap.v` and `rtankmap.v`) output the active pixel mask for each tank orientation (`9 × 7` horizontal, `7 × 9` vertical, and `8 × 8` diagonal).

---

## 4. Projectile Physics & Hit Detection
Each tank can fire one active `1 × 1` virtual-pixel bullet at a time (`bluebullet.v` and `redbullet.v`), stepped every **1 VGA frame** (`BULLET_FRAME_DIV = 0`, ~60 pixels/sec — 3× faster than tank movement):

- **FSM Flow:** `START` → `DONE` → `FIRE` → `TRAVEL` → `DONE`.
- **Barrel-Tip Spawning:** In `FIRE`, the bullet spawns at the exact offset corresponding to the tank's current 8-way heading, provided the spawn point does not immediately intersect a wall or barrier.
- **Collision & Scoring Triggers:** In `TRAVEL`, each bullet checks for collisions against:
  - Arena perimeter walls and the 7 interior barriers (`barriers.v` with `box_size = 0`)
  - Tank `9 × 9` hitboxes (asserting `hit_red` or `hit_blue` on impact)
  - The opposing bullet (with a 2-pixel tolerance so head-on projectiles reliably cancel each other out)

---

## 5. Arena Layout, HUD & Scoring
- **Shared Barrier Geometry (`barriers.v`):** Seven symmetric rectangular obstacles (top/bottom bars, a `30 × 27` center block, and four `11 × 11` corner blocks) are defined in a single combinational module reused by both the renderer and all tank/bullet collision checks, ensuring visuals and hitboxes always match.
- **Top HUD Strip (`y: 0..10`):** Displays a hardcoded pixel-art **`tanks!`** title in the center and 8 flag slots (`6 × 7` sprites from `flagmap.v`) — four on the left for Blue and four on the right for Red.
- **Hit-Spin & Match Reset:**
  - Scoring a hit increments the opponent's score, locks player input, and triggers a **60-frame (~1 second) spin animation** on the destroyed tank.
  - Points `1–3` illuminate team-colored flags; reaching **4 points** awards a **gold victory flag** (`#FEAE34`).
  - After the spin completes, a normal point triggers `SOFT_RST` (clears only the interior playfield, redraws barriers, and resets tank positions while keeping the HUD/scores). Reaching 4 points triggers `game_reset` → `INIT` → `HARD_RST` to start a fresh match.

---

## 6. Main Rendering & Game Loop FSM
Rather than redrawing all 19,200 virtual pixels every frame, the top-level FSM in `vga_driver_to_frame_buf.v` performs **incremental dirty-region rendering** synchronized to VGA `frame_done`:

1. **`HARD_RST`:** Draws the full `160 × 120` screen (orange border, `tanks!` title, barriers, and desert background).
2. **`PATIENCE` → `WAIT_MOVE` → `WAIT_MOVE_1..4`:** Waits for the frame boundary, updates frame dividers (`tank_frame_cnt`, `bullet_frame_cnt`, `spin_frame_cnt`), pulses tank/bullet step enables, and allows entity FSMs to compute updated coordinates.
3. **`BB_CLEANUP` → `RB_CLEANUP`:** Erases previous bullet coordinates back to the desert background color.
4. **`BLUE_DRAW` → `BLUE_CLEANUP` → `RED_DRAW` → `RED_CLEANUP`:** Draws each tank's updated sprite and erases only the trailing edge pixels left behind by movement or rotation.
5. **`BB_DRAW` → `RB_DRAW` → `FLAG_DRAW`:** Draws active bullets and refreshes the 8 HUD score flags, then returns to `PATIENCE`.