## Inspiration
Our project is inspired by **Combat**, the classic 1977 tank battle game released for the Atari 2600. Our goal was to recreate its two-player tank combat experience directly in hardware on an FPGA.

![Combat on the Atari 2600](https://github.com/user-attachments/assets/1e0f96ff-24a9-4053-8f0e-56cd587b1c39)

*Figure 1: Gameplay screenshot of **Combat** (1977) on the Atari 2600, designed and programmed by Larry Wagner and Joe Decuir (published by Atari, Inc.). Image source: [Wikipedia — Combat (video game)](https://en.wikipedia.org/wiki/Combat_(video_game)).*

While we recognize that the original Atari 2600 *Combat* featured three game modes—tanks, helicopters, and fighter jets—along with a variety of selectable barrier layouts, we chose to focus strictly on the tank combat mode with a single arena layout due to time constraints and our relative inexperience and newness to Verilog hardware design.

## Starter Modules & References
To get our project up and running, we built upon the following open-source and course-provided Verilog modules:

- **Dr. Peter Jamieson's Verilog VGA FPGA Modules (`VGA_ON_DE1_SOC_2024`):** Used as the foundation for driving VGA output and managing the frame buffer on the DE1-SoC board.
  - [Download `VGA_ON_DE1_SOC_2024.zip`](https://github.com/riggscr/ece-287-project-tanks/releases/download/vga-starter-modules/VGA_ON_DE1_SOC_2024.zip)
  - [Dr. Peter Jamieson's Website](https://drpeterjamieson.com/)
- **DinuDiana's Verilog PS/2 Keyboard Module:** Used as our reference and starting point for interfacing a PS/2 keyboard with the Altera/Intel DE1-SoC FPGA.
  - [DinuDiana/PS2-keyboard on GitHub](https://github.com/DinuDiana/PS2-keyboard)

## Hardware & Development Tools
- **DE1-SoC FPGA Board:** Terasic DE1-SoC development board used to synthesize, program, and run the hardware game design.
- **Quartus Lite:** Intel Quartus Prime Lite Edition used for Verilog development, compilation, pin assignment, and FPGA programming.
- **Windows 11:** Host operating system used for our development environment.
- **Antigravity CLI:** Used as an AI-assisted debugger and tedious code helper to troubleshoot Verilog issues and streamline repetitive hardware coding tasks.
- **Verilator:** Used for fast, on-the-fly Verilog testing and Quartus VGA simulation without needing to recompile and flash the DE1-SoC board for every change.
