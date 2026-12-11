# Neo486FPGA R2 design notes

Notes from design discussion on 2026-12-10. These are proposals, not settled decisions.
Part numbers, ratings, pin numbers and prices were written from memory and have **not**
been checked against datasheets or LCSC stock. Verify before committing to the schematic.

## Power rails

Preference: inexpensive regulators, avoiding ADI and TI parts.

Proposed input: 5 V (USB-C with two 5.1 kΩ CC resistors gives up to 3 A; the board needs
roughly 10 W). With 5 V in, the 5 V rail for HDMI and USB is free and all converters can be
small low-voltage parts. A 12 V input would need a fourth converter to make 5 V.

| Rail | Load (rough) | Part | Notes |
|---|---|---|---|
| 3.3 V | 2.5 A worst case (CPU ~1.5 A, plus FPGA I/O, SDRAM, SD, PHY) | MPS MP2143 or Silergy SY8003 | 3 A, 2.5–5.5 V in |
| 1.0 V (VCCINT, VCCBRAM) | under 1 A | Silergy SY8089A | 2 A, SOT-23-5, 0.6 V reference |
| 1.8 V (VCCAUX, VCCADC) | ~150 mA | LDO from 3.3 V: ME6211-1.8 or RT9013-18 | buck not worth it at this current |
| 5 V (HDMI, USB VBUS) | HDMI 55 mA, USB up to 1 A | direct from input | polyfuse or load switch for USB |

- Each buck: 2.2 µH inductor, 22 µF in and out, two feedback resistors.
- Sequencing: 1.0 V, then 1.8 V, then 3.3 V. The SOT-23-5 parts have no power-good pin,
  so stagger with RC delays on the enable pins.
- Add a reset supervisor on 3.3 V feeding PROGRAM_B or an FPGA reset input.
- Option: a separate 3.3 V buck for the CPU, so it can be set to 3.45 V for an AMD 5x86.
- Decoupling for the FPGA rails: follow the capacitor table in Xilinx UG483.

If 12 V input is used instead: Silergy SY8113B (3 A, 4.5–18 V in, SOT-23-6) for both 5 V and
3.3 V, with the same SY8089A and LDO downstream. MPS MP2315 and Diodes AP62300 are
better-documented alternatives.

## CH559 writing the FPGA configuration flash

The CH559 holds the FPGA unconfigured (PROGRAM_B low), which makes the FPGA release the
flash pins, then writes the W25Q128 directly with its SPI master.

| CH559 pin | Connects to | Purpose |
|---|---|---|
| SPI0 SCK (P1.7) | flash CLK, shared with FPGA CCLK | clock |
| SPI0 MOSI (P1.5) | flash DI (FPGA D00) | data in |
| SPI0 MISO (P1.6) | flash DO (FPGA D01) | data out |
| SPI0 SCS (P1.4) or any GPIO | flash CS# (FPGA FCS_B) | chip select |
| any GPIO, open-drain | PROGRAM_B | hold FPGA unconfigured while writing |
| any GPIO, input | DONE | confirm configuration afterwards |

- The MCU's SPI pins must be inputs except while programming, or they fight the FPGA during
  configuration. Check the CH559's reset-state pin modes.
- The extra connection on CCLK is a stub: keep it short, 33 Ω series resistor at the MCU end.
- Keep the JTAG header for first bring-up.
- The CH559 has only ~60 KB of flash, so the ~2.2 MB bitstream has to be streamed:
  - from a USB stick on a host port (button held at power-up; WCH FAT library),
  - over the UART header (about 30 s at 1 Mbaud), or
  - USB device mode to a PC (port 0 only; conflicts with a keyboard on that port).
- Once running, the FPGA can also rewrite its own flash from the SD card. The MCU path is the
  recovery route for a bad bitstream.

## Loading firmware on the CH559

- Factory ROM bootloader; no programmer needed. Download over USB or UART.
- A blank chip enters the bootloader automatically. Afterwards, hold the boot pin at power-up
  (believed to be P4.6 low; confirm). Add a BOOT button and keep that pin otherwise free.
- USB download works on port 0 only, as a device. Type-A host sockets would need an A-to-A
  cable; a dedicated USB-C or micro-B socket on port 0 is cleaner.
- Bootloader UART pins: not verified. Check before routing the header.
- Tools: WCHISPTool (Windows), `wchisp` or `ch55xtool` (Linux). Compiler: SDCC or Keil C51.
- Suggested port use: port 0 on a dedicated socket for programming and the keyboard, port 1
  for the mouse.
