# Boot and FPGA update scheme

How the Neo486FPGA R2 board gets from power-on to a running 486, and how the
FPGA image is updated. This is a design plan written on 2026-12-15, before any
board was built; nothing here has been tested on hardware. Reference
designators match schematic commit `52ab49d`.

## Power-on sequence

1. USB-C supplies 5 V. The three converters start in order: 1.0 V (U8),
   1.8 V (U9), 3.3 V (U10). `PGOOD` from U10 goes to the MCU (U7 pin 45).
2. The FPGA (U4, XC7S50) configures itself in Master SPI mode from the
   W25Q128 flash (U5). `PUDC_B` is grounded, so every FPGA I/O is a weak
   pull-up until configuration finishes.
3. During that time the 486 (U1) is idle: R29 pulls `RESET` high (asserted)
   and the CPU clock pin is static. The AMD datasheet gives about 5 mA for the
   CPU with its clock stopped.
4. `DONE` goes high. The FPGA design now owns the CPU clock and reset.
5. The FPGA design starts the CPU clock and releases `RESET` only after the
   MCU firmware has signalled "go" (see below).

## Rule: the CPU does not start until the MCU says so

A running board draws roughly 1.4 A from 5 V (estimate), which is more than a
PC USB port supplies. The MCU is programmed over the same USB-C socket, so the
board must stay in its low-current state while a PC is the power source.

- The FPGA design keeps the CPU clock stopped and `RESET` asserted after
  configuration.
- It starts the CPU only when the MCU firmware performs a deliberate action
  that the CH559 bootloader can never produce, such as a register write over
  the MCU bus (`MCU_P0_0`-`7`, `MCU_A0`-`5`, `MCURD`, `MCUWR`).
- Manual fallback: if button S3 (`BTN1`) is held at power-up, the design does
  not start the CPU regardless of the MCU.

## Flash connections

| Flash pin (U5) | Net | FPGA pin (U4) | MCU pin (U7) |
|---|---|---|---|
| 1 CS# | `FLASH_CSn` | N17 (FCS_B) | 47 (P1.4) |
| 5 DI / IO0 | `FLASH_D0` | M21 (D00) | 48 (P1.5, MOSI) |
| 2 DO / IO1 | `FLASH_D1` | M22 (D01) | 1 (P1.6, MISO) |
| 3 WP# / IO2 | `FLASH_D2` | N21 (D02) | not connected |
| 7 HOLD# / IO3 | `FLASH_D3` | N22 (D03) | not connected |
| 6 CLK | `CCLK` | D9 (CCLK) | 2 (P1.7, SCK) through R47, 33 ohm |

Other configuration signals: `PROGRAM_B` (U4 U11) to MCU pin 21 (P2.0),
`DONE` (U4 U9) to MCU pin 46 (P1.3) and header J8 pin 7, `INIT_B` on header
J9 pin 1. JTAG is on header J8.

## Flash layout (MultiBoot)

The flash holds two FPGA images so that a failed update cannot leave the board
unbootable.

| Region | Contents | Written by |
|---|---|---|
| Start of flash | Golden image. Known good, never overwritten in the field. | MCU or JTAG only |
| Higher address | Update image. The one normally used. | Any update path |
| Remainder | Free (BIOS image, settings, spare). | |

- The golden image's header points the FPGA at the update image first
  (`WBSTAR` / `IPROG`).
- If the update image fails its checksum, or the configuration watchdog times
  out, the FPGA falls back to the golden image by itself.
- Sizes: the flash is 16 MB. An XC7S50 bitstream is about 2.2 MB uncompressed
  (figure from memory; confirm from a real build). Exact addresses are still
  to be chosen.

## Update paths

### 1. Self-update from the running system (normal path)

After configuration the flash data and chip-select pins are ordinary FPGA
pins. `CCLK` is a dedicated pin, so the design drives it through the Xilinx
`STARTUPE2` primitive (`USRCCLKO`). The first few clock pulses after
configuration are swallowed, so send dummy clocks before the first command.

- Expose flash chip-select, clock and data as a small SPI register in the
  emulated chipset.
- A DOS utility on the 486 reads the new bitstream and writes it to the
  update region. The file comes from the SD card (the emulated disk) or from
  the network through the LAN8720 Ethernet port.
- Variant that does not need the 486: a state machine or soft-core in the
  FPGA reads a file from the SD card at power-up and programs the flash.

Only the update region is written this way.

### 2. MCU (recovery path)

The CH559 holds `PROGRAM_B` low so the FPGA releases the flash pins, then
writes the flash with its SPI0 master and checks `DONE` afterwards. The CH559
has about 60 KB of flash, so the bitstream is streamed from a USB stick on the
host port, the UART pads (TP4, TP5) or USB device mode. This path can write
the golden image.

### 3. JTAG (bring-up and last resort)

Header J8. Works with a blank flash and a blank MCU.

## Loading a new image

- Power-cycle the board, or
- the MCU pulses `PROGRAM_B` low, or
- the FPGA design triggers its own reconfiguration with an `IPROG` command
  through the `ICAPE2` primitive.

## MCU rules

- The MCU's flash pins (P1.4-P1.7) must be inputs whenever the MCU is not
  itself programming the flash. They share the lines the FPGA uses to
  configure and to self-update.
- `PROGRAM_B` is driven open-drain (low or released); R16 pulls it up.
- In the CH559 bootloader the MCU cannot hold `PROGRAM_B` low, so a bitstream
  already in flash will load. This is why the "go" rule above lives in the
  FPGA design and not in the MCU.

## MCU firmware loading

- The CH559 factory bootloader uses USB port 0, which is the USB-C socket
  (J11). A blank chip enters the bootloader by itself.
- To force the bootloader later, hold BOOT (S2, P4.6 to ground) while
  powering up. The P4.6-low polarity is from memory and is not stated in the
  CH559 datasheet; confirm against WCH's download notes.
- RST (S1) pulls P5.7 high; reset is active-high with an internal pull-down.

## Open items

- Choose the golden and update image addresses and the watchdog timeout.
- Confirm the uncompressed bitstream size from a real build.
- Confirm the CH559 bootloader entry pin and polarity.
- Confirm that CH559 pins idle as weak pull-ups after reset, so an
  unprogrammed MCU does not disturb FPGA configuration.
- Measure actual board current with the CPU held and with it running.
