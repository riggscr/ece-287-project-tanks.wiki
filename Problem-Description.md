The goal of this project is to design and implement a hardware clone of the classic Atari game *Combat* on the DE1-SoC FPGA board.

### Core Objectives
- **FPGA Game Implementation:** Recreate the classic tank battle gameplay of Atari's *Combat* directly on the DE1-SoC FPGA, including tank movement, arena barriers, and firing mechanics.
- **VGA Video Output:** Output the game visuals to an external monitor via the DE1-SoC board's VGA interface.
- **PS/2 Keyboard Controls:** Interface a PS/2 keyboard with the FPGA to control the tanks, making tank movement and gameplay easier and more intuitive than using the onboard switches and buttons.

### Desired Gameplay & Visual Features
Beyond the core hardware requirements, we set out to include several gameplay, aesthetic, and quality-of-life features inspired by—and improving upon—the original Atari *Combat*:

- **Tank-Style Controls:** Mirroring *Combat*'s control scheme, each player uses one key to drive forward and dedicated left/right keys to rotate their tank counter-clockwise and clockwise, along with a fire key.
- **8-Directional Movement & Firing:** Rather than limiting gameplay to 4 cardinal directions, we wanted full 8-directional movement and aiming so players can drive and fire along 45° diagonal angles.
- **Visual Flag Scoring System & Gold Victory Flag:** Instead of a plain numerical score counter, we designed a flag-based HUD to track each player's points in a more fun and visually appealing way, culminating in a **gold flag** awarded to the match winner so both players can immediately see who won.
- **Anti-Spawn-Camping Position Resets:** After a player is hit, both tanks reset to their original starting positions on opposite sides of the arena, preventing spawn camping—a flaw we noticed in the original *Combat*.
- **Classic Hit-Spin Feedback:** Just like in Atari's *Combat*, a tank spins rapidly when struck by a projectile to provide clear, unmistakable hit feedback before the next round begins.
- **Desert Theme, High-Contrast Border & On-Screen Title:** We aimed for a sand-colored background to evoke a desert battlefield, framed by a bold arena border that stands out clearly, along with an on-screen game title inspired by classic Atari titles that displayed their name directly during gameplay.