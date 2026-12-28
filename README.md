# Protocol Emulator ASIC

A small reprogrammable pin engine for the Jane Street Protocol Emulator ASIC Competition, fabricated through Tiny Tapeout. The protocol lives in the program, not in the silicon.

Status: planning. Nothing is built yet.

## Goals
- Run UART, SPI and I2C as programs on the same hardware
- Allow new protocols to be loaded after fabrication
- Run two engines in parallel
- Verify the hardware against a Python model using random tests

## Target
| Process | IHP 130 nm CMOS5L |
| Area | 8x4 tiles (about 1.0 mm²) |
| Pins | 8 in, 8 out, 8 bidirectional, clock, reset |
| Deadline | 18 January 2027 |

## Planned architecture (draft)
- Program memory, loaded from outside (size to be decided)
- Simple core, one instruction per clock, no pipeline
- Shift registers
- Pin control and clock divider

## Roadmap
1. Define the instruction set
2. Write the Python model and assembler
3. Build one engine in Verilog and test it
4. Add the second engine
5. Random tests, gate-level simulation, GDS and precheck
6. Finish the write-up

## Team
Solo for now. Collaborators are welcome: open an issue.
