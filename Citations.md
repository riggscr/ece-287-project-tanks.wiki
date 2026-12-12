## Citations

- **Lab & Hardware Environment:** Developed and tested in Miami University's Department of Electrical and Computer Engineering (ECE) digital systems laboratory environment using Quartus Prime and FPGA hardware.
- **PS/2 Keyboard & Submodules:** Adapted PS/2 keyboard interfacing and supporting modules (`ps2`, `SIPO`, `verificare`, and `latch_D_ck`) from [DinuDiana/PS2-keyboard](https://github.com/DinuDiana/PS2-keyboard) on GitHub.
  - **Source Citation:** Dinu, Diana (`DinuDiana`). *PS2-keyboard: Verilog PS/2 Keyboard Interface for Altera DE1 FPGA*. GitHub, [https://github.com/DinuDiana/PS2-keyboard](https://github.com/DinuDiana/PS2-keyboard).
- **AI Assistance:** Used Google Gemini to help structure project documentation, debug issues, explain Verilog signal/state behavior, and review wiki drafts; all hardware integration and testing were verified by the team.
- **VGA Skeleton Code:** Special thanks to Dr. Peter Jamieson for providing the VGA frame driver skeleton code.

#### Modules from DinuDiana's PS/2 Keyboard Repository (`DinuDiana/PS2-keyboard`)
- `ps2.v` — Top-level PS/2 keyboard receiver module (synchronizes `clock_key` and `data_key`, shifts 11-bit frames, validates odd parity via `xnor`, and outputs `data_out[7:0]` with `new_code`)
- `SIPO.v` — Serial-In Parallel-Out 11-bit shift register (`SIPO`) capturing incoming serial PS/2 bits and bit count
- `latch_D_ck.v` — Clocked D-latch synchronizer (`latch_D_ck`) aligning asynchronous PS/2 clock/data lines and `new_code` to the 50 MHz FPGA clock
- `verificare.v` — PS/2 frame integrity validator (`verificare`) verifying start/stop bits and bit count before asserting `ok`

#### Highlighted PS/2 Integration Code in `vga_driver_to_frame_buf.v`
![Highlighted PS/2 integration code in vga_driver_to_frame_buf.v using DinuDiana's ps2 module](https://github.com/user-attachments/assets/3fe5f9ab-29af-4aa5-a1ad-a5e8b62b7860)

*Highlighted lines show the PS/2 port declarations (lines 19–20), interface wires (`scan_code`, `scan_ready` on lines 406–408), and instantiation of DinuDiana's `ps2` module (`ps2 my_keyboard(...)` on lines 418–419) in `vga_driver_to_frame_buf.v`; unhighlighted lines below show our team's custom make/break scancode decoder.*

#### Highlighted Changes in `ps2.v` (DinuDiana PS/2-Keyboard)
<img width="1327" height="768" alt="image" src="https://github.com/user-attachments/assets/d56b45ca-455e-4b0a-aacb-5746c1b2c25b" />


#### Modules from Dr. Peter Jamieson's VGA Starter Code (`VGA_ON_DE1_SOC_2024`)
- `vga_driver.v` — 640 × 480 VGA timing and sync generator (`VGA_HS`, `VGA_VS`, `VGA_CLK`, `active_pixels`, `frame_done`, `x`, `y`)
- `vga_frame_driver.v` — Virtual framebuffer controller (`160 × 120` scaled 4×4 to `640 × 480`) with double-buffered scanout
- `vga_frame.v` — Quartus Altsyncram IP module for on-chip 24-bit framebuffer memory
- `vga_frame_bb.v` — Synthesis black-box declaration for `vga_frame`
- `vga_frame_inst.v` — Instantiation template for `vga_frame`
- `debounce.v` — Switch debouncing module (`debounce_switches`)
- `vga_driver_to_frame_buf.v` — Top-level starter skeleton (DE1-SoC port declarations, clock/reset/debounce wiring, `vga_frame_driver` instantiation, and VGA/memory resolution parameters), which our team extended with all game, PS/2, sprite, and FSM logic

#### Highlighted Skeleton Code in `vga_driver_to_frame_buf.v`
![Highlighted code in vga_driver_to_frame_buf.v created by Dr. Peter Jamieson](https://github.com/user-attachments/assets/fcf07e3c-997b-4d04-ae44-679d7a7cf648)

*Highlighted lines indicate the starter skeleton code authored by Dr. Peter Jamieson in `vga_driver_to_frame_buf.v` (lines 1–94, 97–98, 323–340, and 352–358); unhighlighted lines show our team's modifications and game logic.*