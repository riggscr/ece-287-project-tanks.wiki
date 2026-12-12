## Conclusion

This project demonstrates how a real-time, two-player arcade game can be built from the ground up in Verilog on an FPGA, combining PS/2 keyboard input, custom sprite rendering, collision handling, flag-based scoring, and VGA output into a cohesive hardware design.

Working across multiple clock/frame cadences highlighted practical lessons in digital design—particularly using pending input latches so brief key taps are not missed between game updates, pacing tank and bullet motion with frame dividers, and using targeted cleanup states to keep framebuffer updates clean and responsive. While we intentionally scoped out features like bullet ricochet, a starting menu, and multiple arena maps to keep the core gameplay deterministic and reliable, the modular structure provides a clear foundation for adding sound, extra stages, or expanded combat mechanics in the future.

Overall, the project was a great learning experience that strengthened our teamwork across hardware, graphics, and input logic, while helping us express our design ideas in different ways—from Verilog modules and state machines to visual diagrams and live hardware demos.