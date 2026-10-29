# NES Emulator

[![NESEmulator](https://github.com/MWJones96/NESEmulator/actions/workflows/rust_workflow.yml/badge.svg)](https://github.com/MWJones96/NESEmulator/actions/workflows/rust_workflow.yml)

An emulator for the Nintendo Entertainment System (NES), written in Rust. Work in progress.

## Overview

The emulator loads an iNES ROM, runs a cycle-stepped 6502 CPU alongside the PPU (picture processing unit) on a shared clock, and draws each frame in a desktop window using `minifb`. The PPU is clocked every master tick and the CPU every third tick, matching the NES's 3:1 PPU-to-CPU ratio. The main loop runs one frame at a time, paced to roughly 60 frames per second.

The CPU core is checked against the `nestest` ROM's reference log, line by line, and most components are written behind traits so that they can be unit-tested against `mockall` mocks.

## What's implemented

### CPU (Ricoh 2A03 / 6502)

- All 256 opcodes, through a lookup table of mnemonic, addressing mode, cycle count and execute function, including the unofficial ones (`ANC`, `ARR`, `ASR`, `DCP`, `ISC`, `JAM`, `LAS`, `LAX`, `RLA`, `RRA`, `SAX`, `SBX`, `SHA`, `SHS`, `SHX`, `SHY`, `SLO`, `SRE`, `XAA` and the extra `NOP` and `SBC` encodings)
- All 13 addressing modes: implied, accumulator, immediate, zero page, zero page X/Y, absolute, absolute X/Y, indirect, indexed indirect, indirect indexed and relative
- Cycle counts, including extra cycles for page crossings and taken branches
- Reset, NMI and IRQ handling
- A trace format matching the `nestest` log (`PC  opcode operands  mnemonic  A X Y P SP CYC`)
- Binary-mode arithmetic only, since the NES's CPU has no decimal mode

### PPU

- Registers `PPUCTRL`, `PPUMASK`, `PPUSTATUS`, `OAMADDR`, `OAMDATA`, `PPUSCROLL` and `PPUADDR`/`PPUDATA`, with the shared write latch and internal `v`/`t`/fine-X scroll registers
- Background rendering: name table, attribute and pattern fetches into shift registers, scrolling, and palette lookup
- Vertical blank flag and NMI on vblank, with the odd-frame skipped cycle
- Double-buffered 256x240 frames, mapped to RGB through a 64-entry NES palette
- 64-entry OAM (sprite memory), written directly or by OAM DMA through `$4014`
- Horizontal and vertical name table mirroring, taken from the ROM header

### Memory, cartridge and input

- CPU bus: 2 KB of internal RAM with mirroring, PPU registers mirrored through `$2000`-`$3FFF`, controller ports at `$4016`/`$4017`, and cartridge space at `$8000`-`$FFFF`
- OAM DMA, which halts the CPU for 513 or 514 cycles
- iNES header parsing (PRG and CHR bank counts, mapper number, mirroring, battery, trainer and four-screen flags)
- Mapper 0 (NROM), with 16 KB or 32 KB PRG ROM and 8 KB CHR ROM
- Controller 1 read from the keyboard, with the standard serial shift-register protocol

## Tech stack

- Rust, 2021 edition
- [`minifb`](https://crates.io/crates/minifb) for the window, framebuffer and keyboard input
- [`modular-bitfield`](https://crates.io/crates/modular-bitfield) for PPU register bit fields
- [`mockall`](https://crates.io/crates/mockall) for test doubles of the bus, CPU, PPU, cartridge, mapper and controller
- [`rand`](https://crates.io/crates/rand) for the unstable magic constant in the `XAA` instruction
- GitHub Actions for build, test and Clippy checks

## Getting started

### Prerequisites

- A stable Rust toolchain
- On Linux, the X11 or Wayland development libraries that `minifb` needs
- A mapper 0 (NROM) ROM in iNES (`.nes`) format. No game ROMs are included apart from the `nestest` test ROM.

### Build and run

The ROM path is not yet a command-line argument: `main.rs` loads `roms/dk.nes`, relative to the working directory. Place a mapper 0 ROM there (or change the path in `src/main.rs`) and run:

```sh
cargo run --release
```

The window is 512x480 (the 256x240 frame at double size). Press Escape or close the window to quit.

### Controls (controller 1)

| NES button | Key |
| --- | --- |
| D-pad | W, A, S, D |
| B | K |
| A | L |
| Start | I |
| Select | O |

## Project structure

```
src/
├── main.rs            # window, palette, input mapping and frame loop
├── lib.rs             # library crate root
├── cpu.rs             # NESCPU: registers, opcode table, clocking, interrupts
├── cpu/addr/          # one file per addressing mode
├── cpu/ops/           # one file per instruction, plus reset, NMI and IRQ
├── ppu.rs             # NESPPU: register reads and writes, OAM, frame output
├── ppu/registers.rs   # PPU register bit fields and loopy v/t registers
├── ppu/render.rs      # background fetches, shift registers, scanline timing
├── bus.rs             # Bus trait
├── bus/cpu_bus.rs     # CPU memory map, master clock, OAM DMA
├── bus/ppu_bus.rs     # PPU memory map: pattern tables, name tables, palettes
├── cartridge.rs       # Cartridge trait and NESCartridge
├── mapper.rs          # Mapper trait and mapper factory
├── mapper/mapper_0.rs # NROM
├── controller.rs      # standard controller shift register
└── util.rs            # ROM loading and iNES header parsing
tests/
├── romtest.rs         # nestest integration test
├── roms/nestest.nes   # nestest ROM
└── logs/nestest_log.txt  # reference CPU trace
res/icon.ico           # window icon (set on Windows only)
```

## Tests

```sh
cargo test
```

There are unit tests throughout `src/`, covering each instruction, addressing mode, the buses, PPU registers, cartridge, mapper, controller and header parsing. `tests/romtest.rs` runs the `nestest` ROM from its automated-mode entry point and compares the CPU state before every instruction with the reference log.

CI (`.github/workflows/rust_workflow.yml`) runs `cargo build`, `cargo test` and `cargo clippy -- -Dwarnings` on pushes and pull requests to `master`.

## Status and limitations

- Sprites are stored in OAM but not yet drawn; only the background is rendered.
- There is no APU, so no sound; reads from unmapped addresses, including the APU registers, return 0.
- Only mapper 0 is supported; other mappers panic with "Mapper N has not been implemented".
- Four-screen and single-screen mirroring are not handled.
- Only controller 1 is mapped to the keyboard.
- The ROM path is hard-coded in `main.rs`.

## Acknowledgements

- The `nestest` ROM and its reference log, by Kevin Horton, used to validate the CPU.
