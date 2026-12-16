# 16. coreboot on the AG 5900

The AG 5900 runs coreboot with a SeaBIOS payload, in place of its 2015 AMI BIOS. Every feature checked works, including turbo, which the stock BIOS never turns on. It uses a new coreboot port for the Lanner MB-7584 board. The port was written with Claude, Anthropic's AI assistant.

> **Warning:** This replaces the whole BIOS. Keep a verified full-chip read of the stock BIOS and the Pico programmer at hand before the first flash. Without them, a coreboot build that doesn't start can't be undone.

## Prerequisites

- **An AG 5900 with a working Pico setup.** See [section 4](04-bios-console-redirection.md#prerequisites). The flash chip and `SPIROM1` header are on top of the board, see [section 12](12-ag5900.md#bios-console-redirection-patch).
- **A verified full-chip read of the stock BIOS,** read twice with matching hashes. It's the undo image, and the source of the descriptor, Management Engine and GbE regions that the build reuses.
- **A Linux host to build coreboot.** This build used Ubuntu 24.04, see [Build base](#build-base).
- **A serial terminal on the front Console port,** at 115200 8N1. coreboot and SeaBIOS log there, and the box has no video output.

## Optional prep: flash in place

Clearing BIOS Lock lets later BIOS writes, such as a new coreboot build or a return to the stock BIOS, be done in place with `flashrom -p internal --ifd -i bios -w <file>` from a Linux live USB, instead of opening the box for the Pico. This was tested with a USB key set up for building and flashing coreboot. Keep the Pico for recovery if a write fails.

The stock BIOS turns on BIOS Lock, so `flashrom -p internal` can't write the BIOS from the running system. Setup hides the option on this board. Clearing it takes one programmer write. After that, `flashrom` can update the BIOS from the running system.

| Item | Value |
|---|---|
| BIOS Lock setting | Setup variable offset `0x87`. Change it from `01` to `00`. |
| Bytes to patch | `0xC0010F` for StdDefaults, and `0xC06267` for the live Setup |

Patch both bytes in a full-chip read, and write it once with the Pico, as in [section 4](04-bios-console-redirection.md#programmer-route-patch-the-setting). `flashrom -p internal` then reports `BIOS Lock Enable: disabled`. It also reports `SPI Configuration is locked down`. That doesn't block a BIOS write.

> **Warning:** The next command overwrites the BIOS region. Keep the original full-chip read and the Pico at hand, so you can recover from a bad write.

```sh
flashrom -p internal --ifd -i bios -w new-bios.bin
```

## What works

Checked under OPNsense after booting coreboot, with the stock CPU and memory: the Core i3-4330 and two 2 GB Transcend DDR3 ECC modules, part TS256MLK72V3U, for 4 GB in all.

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

### Xeon E3-1220 v3

The same coreboot image also runs a Xeon E3-1220 v3, swapped in for the Core i3-4330 with no rebuild. OPNsense sees all 4 cores, CPU frequency scaling works, and `coretemp` reads 27 to 28 °C at idle (no load). The box draws about 28 W at the wall at idle (no load). ECC works with the Xeon too: with the two TS256MLK72V3U modules, `dmidecode -t 16` reports `Single-bit ECC`.

## What doesn't work, or isn't tested

No feature that works on the stock BIOS is known to fail under this build. These are the limits, and what hasn't been checked yet.

| Item | Status |
|---|---|
| Setup menu | None. SeaBIOS has no settings menu, so the fan curve, power-after-outage and other choices are fixed when the image is built. Changing one means a rebuild and a reflash. |
| ISM802A, 8 ports | Needs J1 set to x8 + x4 + x4. With the factory J1, only 4 ports show, the same as on the stock BIOS. |
| Memory form factor in SMBIOS | Cosmetic. `dmidecode -t 17` lists the ECC UDIMMs as `SODIMM`. Size, speed, part number and ECC read correctly. |
| Power after outage | Untested. The build is set to return to the previous state. |
| LAN bypass switching | Untested on purpose. The bypass is never turned on, and only its registers were read. |
| J5 USB 3.0 header | Untested |
| J18 serial port B | Untested. It's set up, but nothing was connected to it. |
| OPMA slot | Untested |

## How the build is set up

The port files and images aren't published. This section gives what a similar port needs, with the values taken from the stock BIOS on this board.

### Build base

| Item | Detail |
|---|---|
| coreboot | Upstream `main` at commit `8c6f33f0419bf166bd49888d1fe9bcd12c63d0cb`, from 2026-12-07, not a tagged release |
| New board | `src/mainboard/lanner/mb7584` |
| Local change 1 | `src/southbridge/intel/lynxpoint/pch_minimal.h`: `DEFAULT_GPIOBASE` from `0x480` to `0x1c00`, see the GPIO base row below |
| Local change 2 | `util/autoport/lynxpoint.go`: fills in zeros for SATA at 0:1f.2 and xHCI at 0:14.0 when they're missing from the logs. The stock BIOS hides both devices, so autoport can't read them. |
| Payload | SeaBIOS, at coreboot's stable pin |
| Microcode | coreboot's `intel-microcode` submodule, commit `d71fe4e` from 2026-11-10 |
| Memory init | Native, with no `mrc.bin` |
| Toolchain | Ubuntu 24.04 packages with `CONFIG_ANY_TOOLCHAIN=y`, not coreboot's own cross-compiler: gcc-14 14.2.0 with gcc-14-multilib, used as `x86_64-linux-gnu-gcc`, binutils 2.42 and iasl 20230628 |
| Regions | `ifdtool -x` on the stock full-chip read gives the descriptor, Management Engine and GbE region files. The build writes them back unchanged, and only the BIOS region is coreboot. |

### Board settings

| Item | Setting |
|---|---|
| Board | New `lanner/mb7584` port, on coreboot's Haswell and Lynx Point code. 16 MB flash, GbE region in the descriptor, NCT6776 Super I/O. |
| Memory init | Native, `CONFIG_USE_NATIVE_RAMINIT`, with `CONFIG_CACHE_MRC_SETTINGS` |
| SPD addresses | `0x50` and `0x52`, one DIMM slot per channel |
| Payload | SeaBIOS stable, with its serial console on `0x3f8` |
| Reused regions | The flash descriptor, Management Engine and GbE regions from the stock read. The Management Engine's PCI device is hidden. |
| Flash lock | None, `CONFIG_BOOTMEDIA_LOCK_NONE`, so the BIOS region can be written from the OS |
| CBFS size | `0x300000` |
| PCIe | Root ports 0:1:0, 0:1:1 and 0:1:2 all enabled, so the J1 lane split decides what appears. PCH root ports 1 to 6 for the six i210s, 7 and 8 off. The PCH's own GbE is off. |
| ASPM | Off on every link, as on the stock BIOS. Lynx Point code turns it on, so the board code clears it after device setup. |
| SATA | Ports 0, 1, 4 and 5, port map `0x33`, matching the board's wiring. See the Storage row in [section 12](12-ag5900.md#differences-from-the-eg-6000). |
| USB | xHCI on, both EHCI controllers on |
| Graphics | The integrated GPU is off. The box has no display output. |
| LPC decodes | `0xA00`, size `0x100`, for the Super I/O watchdog, GPIO and hardware monitor. `0xCA0`, size `0x10`, for the IPMI interface. |
| GPIO base | `0x1C00`, the same as the stock BIOS, through a one-line change to coreboot's Lynx Point code. Without it, WGXepc and the reset switch reader `rstbtn` look in the wrong place. |

### Super I/O

The NCT6776F at `0x2E` needs these logical devices:

| Device | Setting |
|---|---|
| Parallel port | `0x378`, IRQ 5, DMA 4, for the LCD |
| Serial port A | `0x3F8`, IRQ 4, the front Console port |
| Serial port B | `0x2F8`, IRQ 3, the J18 header |
| Keyboard controller | On, as the stock BIOS leaves it |
| Hardware monitor | `0xA30` |
| Floppy and CIR | Off |

The board also needs the LPC bridge to decode the parallel port and serial port B, since coreboot's Lynx Point code only decodes serial port A.

The rest of the Super I/O state is copied raw from the stock BIOS, read with `superiotool -deV` while it ran. This covers the pin multiplexing, the GPIO banks for the status LED, the watchdog base, power-state bits and deep sleep. Software that drives the LED, LCD and bypass then finds the board as it was under the stock BIOS.

### Fans

The CPU fan runs the stock curve: SMART FAN IV on the CPU's PECI temperature, 50, 65, 65 and 75 °C to duty 60, 80, 100 and 200 of 255, full speed above 80 °C. The system and auxiliary fan outputs stay in manual mode at 0, as on the stock BIOS. A build option swaps in a quieter curve of 55, 65, 70 and 75 °C to 40, 60, 90 and 180.

### Other board data

Interrupt routing and the USB 2 port settings were copied from the stock BIOS with coreboot's `autoport` tool. The USB port lengths are estimates.

The images hold the Management Engine and GbE regions read from this board, including its MAC address, so they aren't published. Build your own from your board's stock read.

## Flash and recover

1. Build the image with the stock read's descriptor, Management Engine and GbE regions.
2. Write it with the Pico as in [section 4](04-bios-console-redirection.md#programmer-route-patch-the-setting), steps 1 to 5 and 8.
3. Power on with the serial terminal connected. coreboot prints its start-up log, then SeaBIOS boots the disk.

To go back, write the stock read the same way.
