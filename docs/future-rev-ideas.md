# Future revision ideas

Notes from a discussion on reducing cost in a later board revision. Nothing here
is decided. Prices and stock were not checked, and several facts are from memory
and are marked as such.

## Where R2 stands

- FPGA: XC7S50-1FGGA484C. The XC7S50-2FGGA484I is a drop-in substitute (same
  die, package, pinout and 1.0 V core; faster grade, wider temperature range).
  Set the Vivado part to match the chip fitted.
- The design uses 204 of the 250 user I/O, all at 3.3 V.
- Memory: two W9812G6KH-6 (16 MB each) sharing address and control, about
  57 FPGA pins.

## More memory without a new layout

The W9825G6KH-6 is the 32 MB version of the same SDRAM in the same TSOP-54
footprint. It adds address line A12 on pin 36, and R2 already routes `MA12` to
pin 36 of IC1 and IC2. Fitting two gives 64 MB with one extra row-address bit in
the controller.

If pins are short, a single 512 Mbit 16-bit SDR chip (64 MB) needs about
39 pins and keeps the simple controller.

## Cheaper FPGAs

The constraint is I/O count at 3.3 V (200+), not logic. None of these are pin-
or bitstream-compatible with the Spartan-7, and none are 5 V tolerant.

| Part | Size | Package | Notes |
|---|---|---|---|
| Gowin GW2A-LV18 | 20k LUT4 | PG484, 1.0 mm, ~319 I/O | Best single-chip fit. Free tools, HDMI and DDR3 proven on the Tang Primer 20K. Block RAM about 0.8 Mbit. |
| Gowin GW2A-LV55 | 54k LUT4 | PG484 | Larger sibling. Believed footprint-compatible with the 18; check pinout tables. |
| Lattice ECP5 LFE5U-45F | 44k LUT4 | BG554, 0.8 mm, ~245 I/O | Best open-source toolchain. BG381 (~200 I/O) is too tight. |
| Efinix Trion T35 | 32k LE | F400, ~230 I/O | Free tools. HDMI output is more awkward. |
| Pango PGL50H / PGL50G | ~50k LUT | FBG484 | Closest in size to the XC7S50. Licence request, Chinese documentation, harder to buy. |
| Anlogic EG4 / PH1A | 20k-100k | up to 484 | Cheapest, weakest tools and documentation. |
| Gowin GW1N-4 / GW1N-9 | 4.6k / 8.6k LUT4 | PG256, 1.0 mm, 207 I/O | Internal flash, instant-on. Too small for the whole design; see the two-FPGA split. |

Ruled out: Cologne Chip GateMate (I/O tops out at 2.5 V).

Porting means redoing the PLLs, TMDS serializers, configuration scheme and the
self-update logic in [boot-scheme.md](boot-scheme.md).

## DDR2 / DDR3 instead of SDR SDRAM

Gains:

- Density: 128 MB to 1 GB in one chip for a few dollars.
- Pins: about 47-49 for one 16-bit chip, roughly 10 fewer than now.

Costs:

- A whole FPGA bank moves to 1.8 V (DDR2) or 1.5 / 1.35 V (DDR3). On the
  XC7S50 that leaves 200 I/O at 3.3 V, so R2's pin budget gets worse, not
  better.
- A reference voltage at half the supply; DDR3 also needs another rail. DDR2
  could reuse the existing 1.8 V rail.
- Controller complexity: calibrated capture, and DDR3 does not officially run
  below about 300 MHz.
- Latency: the Xilinx memory controller core costs several 33 MHz bus clocks
  per access, which a 486 with only its internal cache would feel on every
  miss. A custom low-latency controller would likely be needed.
- A 0.8 mm BGA with length-matched byte lanes instead of hand-solderable TSOPs.

Only worth it for well over 64 MB.

## Two-FPGA split

Idea: two cheap 256-ball FPGAs joined by a narrow link instead of one 484-ball
part.

The link's problem is latency, not throughput: a serialized bus cycle costs
roughly 3-4 CPU clocks round trip. So the memory path must not cross it.

- FPGA A: CPU bus (about 100 pins), memory, core chipset. Video too if it needs
  the main memory for its framebuffer.
- FPGA B: Ethernet, SD, MCU bus, audio, disk emulation, and video if it has its
  own framebuffer RAM.
- Link: only slow I/O cycles cross it, so 50-100 MHz source-synchronous, 8-16
  bits wide, is enough. 250 MHz single-ended 3.3 V between low-cost FPGAs is
  marginal; that speed means LVDS pairs with serializers.

Costs: two bitstreams, a two-device JTAG chain, a more complicated update
scheme, harder debugging across the link, and DDR pins that may spill across
two small banks in a 256-ball package.

### Candidate pairing

- GW1N-9 PG256 as FPGA A: CPU bus, SDR SDRAM (two W9825G6KH, 64 MB), core
  chipset, about 160 pins. Instant-on from internal flash, so it can own the
  486 reset.
- A GW2A-18 in a small package (or similar) as FPGA B.

Open questions for this pairing:

- Does the chipset core fit in 8.6k LUT4? Synthesize before committing.
- Gowin's DDR2/DDR3 cores are believed not to support the GW1N family, so
  FPGA A would be SDR SDRAM only (from memory, unverified).
- Can GW1N user logic rewrite its internal flash for self-update (unverified)?
- Where the video framebuffer lives.

## Dual-processor 486

Idea: two 486s on one shared CPU bus, with the FPGA acting as bus arbiter and
as the APIC. Real dual-486 machines were built this way around the Intel
82489DX external APIC. Everything in this section is from memory; check the
pin-level details against the AMD datasheet.

What the 486 provides:

- Bus sharing through `HOLD`/`HLDA` and `BOFF#`, with `BREQ` as the request to
  the arbiter. The arbiter must not switch owners while `LOCK#` is asserted.
- Cache invalidation through `AHOLD` and `EADS#`: when one CPU writes memory,
  the FPGA invalidates that line in the other CPU's internal cache. Both caches
  must stay in write-through mode (the default).
- No on-chip APIC, so the local APICs and the I/O APIC all live in the FPGA.

What the FPGA has to do:

- Per-CPU local APIC at `FEE00000h`, answered according to which CPU owns the
  bus.
- Separate `INTR` and `NMI` per CPU, supplying the vector in that CPU's
  interrupt-acknowledge cycle.
- Second-CPU startup: the 486 has no `INIT` pin, so an INIT message becomes a
  pulse on the second CPU's `RESET`. The BIOS must tell boot CPU from second
  CPU at the reset vector.
- About 12 extra pins for the per-CPU signals: `RESET`, `INTR`, `NMI`, `HOLD`,
  `HLDA`, `BOFF#`, `AHOLD`, `EADS#`, `BREQ`, `FERR#`, `IGNNE#`, `A20M#`.

Catches:

- Scaling: one bus cycle at a time and a small internal cache, so expect
  roughly 1.3-1.5x on two CPUs.
- Software: DOS uses one CPU. Needs an OS that supports the Intel MP
  specification with an 82489DX-style APIC: Windows NT 3.5-4.0, OS/2 SMP, or an
  older Linux kernel (486 support was removed in Linux 6.15).
- BIOS: custom firmware to build the MP table and start the second CPU.
- Board: a second 208-pin QFP doubles bus loading and trace length, and adds
  roughly 0.7 A at 3.3 V.

Alternative: a separate bus per CPU into the FPGA. No handover delay and easier
snoop timing, but about 100 more pins.

## Current leaning

A single GW2A-LV18PG484 (or the LV55 if logic is short) is simpler than two
256-ball parts at a probably similar price. The two-FPGA split makes sense only
if the 256-ball parts are far cheaper, or a separately reprogrammable
peripheral FPGA is wanted for its own sake.
