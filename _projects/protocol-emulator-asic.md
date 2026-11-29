---
title: "Protocol emulator ASIC"
order: 4
status: complete
when: "November 2026"
repo: "https://github.com/devanandanj/protocol-emulator-asic"
description: "A programmable pin-bit-banging core that speaks UART, SPI, and I²C from firmware. Jane Street 2027 ASIC competition entry, targeting Tiny Tapeout on IHP CMOS5L."
---

## Purpose

- My entry for the [Jane Street Protocol Emulator ASIC Competition](https://blog.janestreet.com/protocol-emulator-asic-competition/). Deadline is 18 January 2027.
- Target : Tiny Tapeout, March 2027 shuttle on IHP CMOS5L.
- This is my first chip. Everything I did before ended at a bitstream. This one ends at GDS, and if it goes through, a real die comes back.

## Tools and technologies

- Verilog RTL
- IHP CMOS5L PDK + IHP 256x16 SRAM macro
- OpenLane through the Tiny Tapeout flow
- C++ cycle accurate model and assembler (my own)
- cocotb + Icarus Verilog for verification

## Why not just three blocks

- The obvious way was to build a UART, an SPI master and an I²C master as three separate blocks. That works, but it only ever speaks those three.
- Instead I made one small core whose only job is to read and write pins on an exact cycle. Same idea as the RP2040 PIO and TI's PRU.
- Load a different program at boot and the same silicon becomes UART, SPI, I²C, PS/2, JTAG, SWD or CAN. Once silicon is made you can't change it, so I wanted it to be able to do more than three things.

## Block diagram

[![PEmu block diagram](/docs/pemu.png)](/docs/pemu.png)

## Design Decisions

- The ISA has 16 opcodes, a 12 bit PC, eight 8 bit registers and two 16 deep FIFOs to the host. Every instruction I added had to pay for its area, so the protocols decided what stayed.
- The host talks to the chip over SPI. That one port loads the program, moves FIFO data and starts/stops the core. The `ui` pins are too few for a parallel bus, and this way all 8 `uio` pins stay free for the protocol.
- Program memory was first a 64 word flip-flop array. Then I saw it was about 70% of the whole design. Switching to the IHP SRAM macro gave 4x the words in less space.
- The catch was the SRAM's read port is registered, so the instruction comes a cycle late. I fetch with `pc_next` instead of `pc`, so the word is ready the cycle it executes. Issue stays single cycle and still matches the model cycle for cycle.
- There is no clock prescaler. Timing is done in firmware with `DELAY`. It costs no hardware and the same program works at any clock.
- Only one program runs at a time. PIO style parallel state machines would double the PC, registers and stall logic, and that didn't fit the tile budget for a first tapeout.

## Result

```console
Hardened to GDS     : 8x4 tiles @ 50 MHz
DRC / LVS / antenna : 0 violations
Protocol programs   : 8 (UART TX/RX, SPI, I²C, PS/2, JTAG, SWD, CAN TX)
```

- The part I enjoyed most wasn't a protocol. A readable cycle counter lets a program time its target to the cycle. `lockprobe.pemu` uses it to crack a lock's secret one byte at a time, just from how long the lock takes to answer. A timing side-channel attack, done by the chip itself, on RTL against a live target.

## Verification

- The testbench only touches the chip through its pins, over the SPI host port. Same as a real host would.
- Every protocol program runs on both the C++ model and the RTL, and `pc`, registers and pins are compared every single cycle. One cycle of drift and it fails.
- Ten random programs go through the same check, so it's not only my hand written code being tested.
- The model and the RTL are both written by me, so they could share the same bug. To catch that, an independent CAN receiver de-stuffs the chip's output and checks the CRC-15.
- Three tests passed the first time I ran them. That should have felt good, but it meant they weren't checking enough. I found the gaps and fixed all three.

## What's next

- Nothing has run on real hardware yet. Gate level sim is only a smoke test, and there is no coverage report.
- Submit by 18 January 2027, then wait for the March 2027 shuttle.
