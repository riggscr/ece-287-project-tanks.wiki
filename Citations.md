## Citations

- **Lab & Hardware Environment:** Developed and tested in Miami University's Department of Electrical and Computer Engineering (ECE) digital systems laboratory environment using Quartus Prime and FPGA hardware.
- **PS/2 Keyboard & Submodules:** Adapted PS/2 keyboard interfacing and supporting modules (`ps2`, `SIPO`, `verificare`, and `latch_D_ck`) from [DinuDiana/PS2-keyboard](https://github.com/DinuDiana/PS2-keyboard) on GitHub.
- **AI Assistance:** Used Google Gemini to help structure project documentation, debug issues, explain Verilog signal/state behavior, and review wiki drafts; all hardware integration and testing were verified by the team.
- **VGA Skeleton Code:** Special thanks to Dr. Peter Jamieson for providing the VGA frame driver skeleton code.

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