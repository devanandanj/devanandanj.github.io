---
title: "ITCH 5.0 order book"
order: 5
status: complete
when: "November – December 2026"
repo: "https://github.com/devanandanj/hardware-orderbook"
description: "An order book for one stock, rebuilt in hardware from NASDAQ ITCH 5.0 data. Started on a Virtex-5, ended up on a ZedBoard."
---

## What is an Orderbook?
- It's the live list of every buy and sell order for one instrument, grouped by price. The exchange matches buyers and sellers from it, and it shows how much supply and demand there is at each price.
- Stock and currency traders look at it to see market depth before they place an order.
- On crypto exchanges people watch it for big buy or sell "walls" to guess where the price is going next.

## Purpose

- This is what I built the [low-latency Ethernet](/projects/low-latency-ethernet/) for.
- It's an order book for one stock, entirely in hardware. It takes NASDAQ ITCH 5.0 messages wrapped in MoldUDP64 off 1G Ethernet, rebuilds the book, and sends back the best bid and offer as a 48 byte UDP packet after every book message.
- I started on the Virtex-5 LX110T (XUPV5), the same board as the Ethernet project. It met timing there, and then I moved it to a ZedBoard. More on that below.

## Tools and technologies

- SystemVerilog
- ISE 14.7 with sv2v for the Virtex-5, Vivado and Vitis 2026.1 for the ZedBoard
- Bare-metal C on the Zynq's ARM core
- My C++20 golden model, [Orderbook-cpp](https://github.com/devanandanj/Orderbook-cpp)
- Verilator 5.020, plus UVM on Vivado xsim with the golden model plugged in through DPI-C
- SymbiYosys
- A real NASDAQ sample day (BX, 30 July 2019)

## Book, not matching engine

- At first I thought I was building a matching engine. I wasn't. ITCH is what the exchange sends out after it has already matched, and fills arrive as `E` messages. Matching orders myself would have counted every trade twice.
- So all it does is rebuild the book the way the exchange says it looks.
- One symbol, chosen at build time. Seven message types : `A`, `F`, `E`, `C`, `X`, `D`, `U`.
- The price window is also fixed at build time : 16,384 levels per side, so base price ± $81.92.

## Block diagram

[![hardware-orderbook block diagram](/docs/orderbook-zed.png)](/docs/orderbook-zed.png)

## Design Decisions

- ISE's XST doesn't understand SystemVerilog, and I wasn't going to write Verilog 2001 by hand. The `.sv` files stay the source and sv2v converts them before every ISE build. The formal flow reads them through Yosys, which only supports part of SV, so I lost packed struct casts and 2D packed arrays.
- Orders live in a 3 way set associative hash table in BRAM, with one BRAM per way, so a whole set comes back in one read. Sets that overflow spill into a small CAM made of flip-flops. The golden model places orders in exactly the same slots, so if the hardware has to drop an order, the model drops the same one.
- It doesn't do one message per cycle, and doesn't need to. The shortest book message takes about 21 cycles just to come in on an 8 bit bus, which leaves the FSM time for several memory accesses and it still keeps up.
- Messages hit the book before the frame's CRC has been checked, same as in the Ethernet core. Nothing waits for the CRC verdict and nothing undoes a message, so a bad CRC sets a sticky `book_tainted` bit instead.
- The output is always 48 bytes. Full depth doesn't fit on the wire anyway, and a fixed size means the sender is just a register file and a counter.
- At one point I had two snapshot formats, both written by hand, and they didn't match. Now one YAML file generates the format for Verilog, C++ and Python, and `gen.py` won't accept anything that doesn't add up.

## From Virtex-5 to ZedBoard

- The plan was to load it on the XUPV5 and replay the SPY day over a real cable. ISE met timing, and that build is still in the repo.
- Then I switched to the ZedBoard, because that's the board I can actually use at college. It also meant Vivado instead of ISE, which I wasn't sad about.
- The problem : on the ZedBoard the Ethernet PHY is wired to the ARM side of the Zynq, not the FPGA. My MAC can't reach the cable.
- So I swapped the cable for a file. A Python script turns the feed into raw Ethernet frames. The ARM core DMAs them one frame at a time into a small block that plays each one out as GMII, straight into the same MAC as before. The snapshots come out as GMII and go back through DMA into memory. On the PC the same checker diffs them against the golden model.
- The file was meant to go on the SD card, but on the day I had no card reader. So now the JTAG cable loads the frames straight into the board's DDR, a mailbox word tells the program they're there, and the script reads the snapshots back the same way. No card needed, and the SD path still works.
- The whole Ethernet front end still runs on the FPGA, CRC check included. If I flip a frame's CRC in the file, the `book_tainted` flag still gets set. CI checks that in simulation, and on the board it flagged the book as tainted at the same snapshot (4525) as in simulation.
- What I lost : there's no real cable anymore, so latency is measured inside the FPGA, from the last message byte to the book commit.
- Things that went wrong :
  - Vivado synthesised all the IP blocks in parallel and froze my 16 GB laptop. Running one job at a time with 4 threads keeps it around 4.5 GB.
  - A snapshot takes 114 cycles to send, and one frame can carry dozens of messages. Feeding frames back to back overflowed the output, so now there are 8,000 cycles (64 µs) between frames.
  - I first marked every clock as unrelated to every other clock. That quietly switched off the timing checks the clock converter IPs come with. Now I only exclude my own crossings, one by one, and Vivado times the rest.

## Result

```console
Book update                  : 10 to 19 cycles (80 to 152 ns)
Last message byte to commit  : 10 to 20 cycles (80 to 160 ns), measured
Proven bound (SymbiYosys)    : 25 cycles (200 ns)
Timing, Virtex-5 (ISE)       : worst path 7.458 ns of 8 ns at 125 MHz
Timing, ZedBoard (Vivado)    : 125 MHz with 0.222 ns to spare
Size, Virtex-5               : 5,261 LUTs (7.6%), 65 of 148 BRAMs
Size, ZedBoard               : 9,060 LUTs (17%), 69.5 of 140 BRAMs, including DMA and AXI
SPY day on the ZedBoard      : 260,307 of 260,307 snapshots match golden
Worst case, FPGA vs CPU      : 160 ns vs 25-99 µs
```

- Latency starts at the last byte of the ITCH message. The PHY, the MAC and the headers come before that and aren't counted.
- I ran a full real trading day of SPY, 260,752 messages, through the whole design, first in simulation and then on the ZedBoard. Every snapshot matched the golden model both times, and the latency spread on the board came out identical to simulation, cycle for cycle. The feed only had SPY in it, though, so the symbol filter never saw other stocks.
- The book isn't the bottleneck anymore, the output is. A snapshot takes 114 cycles on the wire, so a link carries about 1.1M a second, while a back to back feed can deliver a message every 32 cycles or so. If the output fills up, the snapshot is dropped and a sticky flag is set, so the input has to be paced.

## Hardware vs software

- I timed the C++ golden model on the same day, on my laptop (Ryzen 7 7435HS, `-O3`), per message, five runs. It produced exactly the same snapshots as the board, so both did the same work.

[![FPGA vs CPU latency by percentile](/docs/orderbook-latency.png)](/docs/orderbook-latency.png)

- On a typical message the CPU wins: 40 ns median against the FPGA's 88 ns. A 4.5 GHz core with the whole book in cache is quick, and I'm not going to pretend otherwise.
- It falls apart in the tail. One message in 10,000 takes the CPU about 5 µs, and the worst one took anywhere from 25 to 99 µs depending on the run. Interrupts, cache misses, the scheduler.
- The FPGA's worst case is 160 ns, every run, the same in simulation and on the board. Each message type takes a fixed number of cycles in the book, and SymbiYosys proves every command finishes within 25 cycles (200 ns).
- Neither number includes the network. Software would still have to get each packet through the kernel's network stack, which is microseconds on its own, while the FPGA's MAC is already in its path. So this comparison is generous to the CPU.

## Verification

- Each block has its own Verilator bench that checks it against the golden model's own code. Then the whole design is tested from GMII frames in to GMII frames out.
- The ZedBoard wrapper has a bench too. The feed file goes in through the same stream the DMA drives, with random stalls on both sides, and the output goes through the same PC checker. CI runs it, plus a run with a broken CRC that has to report `book_tainted`.
- The snapshot bytes are the trace. The golden model writes the same format, so checking is a byte diff.
- The UVM bench compares every memory write, in order, against the golden model through DPI-C. A test fails if the rare cases (CAM spills, drops) never happened during it.
- SymbiYosys proves the book FSM's control properties on a tiny version (2 sets of 1 way, a 1 entry CAM, 16 slots per side). The FSM is the same at any size. It proves every command finishes within the time its own message takes to arrive, and within 25 cycles. I wanted 19, but k-induction couldn't get there without taking forever.
- That the book keeps up with the wire comes from simulation, not from the proof : the slowest command is 19 cycles, the shortest message takes 21 to arrive, and ingress can hold one command while the next comes in.

## What's next
- The ZedBoard build runs on hardware now. The XUPV5 build has met timing but hasn't been on a board yet; that's the one that would take a real cable.
