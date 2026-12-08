# 16. coreboot on the AG 5900

The AG 5900 runs coreboot with a SeaBIOS payload, in place of its 2015 AMI BIOS. Every feature I checked works, including turbo, which the stock BIOS never turns on. It uses a new coreboot port for the Lanner MB-7584 board.

> **Warning:** This replaces the whole BIOS. Keep a verified full-chip read of the stock BIOS and the Pico programmer at hand before the first flash. Without them, a coreboot build that doesn't start can't be undone.

## Prerequisites

- **An AG 5900 with a working Pico setup.** See [section 4](04-bios-console-redirection.md#prerequisites). The flash chip and `SPIROM1` header are on top of the board, see [section 12](12-ag5900.md#bios-console-redirection-patch).
- **A verified full-chip read of the stock BIOS,** read twice with matching hashes. It's the undo image, and the source of the descriptor, Management Engine and GbE regions that the build reuses.
- **A Linux host to build coreboot,** with coreboot's own toolchain.
- **A serial terminal on the front Console port,** at 115200 8N1. coreboot and SeaBIOS log there, and the box has no video output.

## What works

Checked after booting coreboot:

| Feature | Result |
|---|---|
| Network | All 14 ports: the six onboard i210s, plus all 8 ports of an ISM802A front module with J1 set to x8 + x4 + x4 |
| CPU | P-states and turbo work. The stock BIOS kept the CPU at its base clock. |
| Memory | ECC works. RAM is set up by coreboot's own native code, with no Intel memory blob. |
| Front panel | LCD, status LED, power button and the reset switch all work |
| Console | Serial console on the front port |
| Storage and USB | SATA, the CompactFlash slot and USB |
| Fans and watchdog | Both work |
| LAN bypass | The bypass controller's registers read the same as on the stock BIOS, see [section 10](10-lan-bypass.md) |

## How the build is set up

| Item | Setting |
|---|---|
| Board | New `lanner/mb7584` port, on coreboot's Haswell and Lynx Point code |
| Memory init | Native, `CONFIG_USE_NATIVE_RAMINIT` |
| Payload | SeaBIOS, with its serial console on `0x3f8` |
| Reused regions | The flash descriptor, Management Engine and GbE regions from the stock read. The Management Engine's PCI device is hidden. |
| PCIe | Root ports 0:1:0, 0:1:1 and 0:1:2 all enabled, so the J1 lane split decides what appears |
| SATA | Ports 0, 1, 4 and 5, matching the board's wiring. See the Storage row in [section 12](12-ag5900.md#differences-from-the-eg-6000). |
| Super I/O | The NCT6776F parallel port at `0x378` for the LCD, and both serial ports |
| GPIO base | `0x1C00`, the same as the stock BIOS, through a one-line change to coreboot's Lynx Point code. Without it, WGXepc and the reset switch reader `rstbtn` look in the wrong place. |

The built images hold the Management Engine and GbE regions read from this board, including its MAC address, so I don't publish them. Build your own from your board's stock read.

## Flash and recover

1. Build the image with the stock read's descriptor, Management Engine and GbE regions.
2. Write it with the Pico as in [section 4](04-bios-console-redirection.md#programmer-route-patch-the-setting), steps 1 to 5 and 8.
3. Power on with the serial terminal connected. coreboot prints its start-up log, then SeaBIOS boots the disk.

To go back, write the stock read the same way.
