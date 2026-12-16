# 17. coreboot on the EG 6000

The EG 6000 runs coreboot with a SeaBIOS payload, in place of its 2019 AMI BIOS. Everything checked works the same as on the stock BIOS, including both front modules, the rear X550, the LCD and the status LED. It uses a new coreboot port for the Lanner NCB-4210 board, on coreboot's Skylake/Kaby Lake code with Intel's FSP. The port was written with Claude, Anthropic's AI assistant. The tested unit is the second EG 6000, the one without LAN bypass relays.

> **Warning:** This replaces the whole BIOS. Keep a verified full-chip read of the stock BIOS and the Pico programmer at hand before the first flash. Without them, a coreboot build that doesn't start can't be undone.

## Prerequisites

- **An EG 6000 with a working Pico setup** on the `SPIROM1` header. See [section 4](04-bios-console-redirection.md#spirom1-header).
- **A verified full-chip read of the stock BIOS,** read twice with matching hashes. It's the undo image, and the source of the descriptor and Management Engine regions that the build reuses.
- **A Linux host to build coreboot.** The build is the same as for the AG 5900, see [section 16](16-coreboot-ag5900.md#build-base).
- **A serial terminal on the PMS port,** at 115200 8N1. The box has no video output.

## Optional prep: flash in place

As on the AG 5900, clearing BIOS Lock in the stock BIOS's Setup variable lets later writes be done from a Linux live USB with `flashrom -p internal`, without opening the box. Once coreboot runs, in-place writes work without this step.

| Item | Value |
|---|---|
| BIOS Lock setting | Setup variable offset `0x960`. Change it from `01` to `00`. |
| Copies to patch | All four Setup entries: StdDefaults and live Setup in the main store, and the same two in the spare store. Find them as in [section 4](04-bios-console-redirection.md#programmer-route-patch-the-setting). |
| Example | On the unit in section 4, the four bytes work out to `0xA00A18`, `0xA1D9FC`, `0xA20A18` and `0xA224B7`. The live entries move on every unit, so find your own. |

After one Pico write of the patched image, this writes the BIOS region from the running system:

```sh
flashrom -p internal --ifd -i bios -w new-bios.bin
```

## What works

Checked under OPNsense and Linux, with a Xeon E3-1240 v6 and one 4 GB Transcend DDR4-2133 ECC UDIMM, part TS512MLH72V1H.

| Feature | Result |
|---|---|
| Network | All 8 onboard ports. Front bay: the IXM405 at x8 Gen3 and the ISM802A, see [section 3](03-pcie-and-nics.md). Vertical slot: the X550-T2 at x4 Gen3, and the ISM802A at x4 Gen2. The same links as on the stock BIOS. |
| CPU | P-states, HWP and turbo |
| Memory | ECC works. coreboot reads the DIMM's SPD itself, see [Memory](#memory). |
| Front panel | LCD with backlight, status LED, power button and reset switch. The LCD's backlight feed and switching measure the same as on the stock BIOS. |
| Console | Serial console on the PMS port |
| Storage and USB | SATA, and the front USB 3 ports at 5 Gbps |
| Fans and watchdog | Both work. The watchdog needs `kldload wbwd` under OPNsense, as on the stock BIOS. |
| LAN bypass | The firmware never writes to the bypass controller. See [Memory](#memory). |

## What doesn't work, or isn't tested

| Item | Status |
|---|---|
| TPM | Not supported. A module on `JTPM1` works on the stock BIOS, see [section 2](02-jumpers-and-headers.md#jtpm1-tpm-header-2x6), but this build doesn't expose it. |
| Setup menu | None. SeaBIOS has no settings menu, so every setting is fixed when the image is built. Changing one means a rebuild and a reflash. |
| ISM802A, 8 ports | Needs J2 and J3 both on 2-3, see [section 2](02-jumpers-and-headers.md#j2j3-lane-split-matrix-measured). With J3 on 1-2, only 4 ports show, the same as on the stock BIOS. |
| DIMM part number on units with relays | Not read. On a unit with LAN bypass relays, address `0x37` answers, so the port skips SPD page 1 and the part number stays blank. Memory init doesn't need it. See [Memory](#memory). |
| Units with LAN bypass relays | Untested. Only the second EG 6000, which has no relays, has run coreboot. |
| Other CPUs | Untested. Only the Xeon E3-1240 v6 was checked, not the stock Core i3-7101E or a Skylake Xeon. |
| More than one DIMM | Untested. Only channel A DIMM 0 was fitted. |
| mSATA slot | Untested |
| Power after outage | Untested. The build is set to return to the previous state. |
| J18 serial port B | Untested. It's set up, but nothing was connected to it. |
| OPMA slot | Untested |

## How the build is set up

The port files and images aren't published. This section gives what a similar port needs, with the values taken from the stock BIOS on this board.

### Build base

| Item | Detail |
|---|---|
| coreboot | Upstream `main` at commit `8c6f33f0419bf166bd49888d1fe9bcd12c63d0cb`, the same as the AG 5900 build |
| New board | `src/mainboard/lanner/ncb4210`, on `soc/intel/skylake` with `SOC_INTEL_KABYLAKE` and the PCH-H |
| FSP | Intel's Kaby Lake FSP 2.0 from coreboot's FSP repository, `CONFIG_FSP_USE_REPO` |
| Local change | `src/southbridge/intel/common/smbus.c`: adds an SMBus receive-byte call, used for the page 1 check in [Memory](#memory) |
| Payload | SeaBIOS, at coreboot's stable pin, with its serial console on `0x3f8` |
| Regions | The descriptor and Management Engine regions from the stock read, written back unchanged. The board has no GbE region. Only the BIOS region, `0xA00000` to the end, is coreboot. |
| Toolchain | As for the AG 5900 |
| Console log level | 4, so the serial port shows only warnings before SeaBIOS |

### Board settings

| Item | Setting |
|---|---|
| CPU PCIe | Root ports 0:1:0, 0:1:1 and 0:1:2 all enabled, so the J2/J3 lane split decides what appears. FSP's PEG ports are forced on and unused lanes stay powered, as on the stock BIOS. |
| PCH PCIe | Root ports 5 to 10 for the six copper i210s, 11 and 12 for the two SFP i210s. ASPM, L1 substates and clock power management are off on every link, as on the stock BIOS. |
| Management Engine | Left in place, with its PCI device hidden, as on the stock BIOS |
| SATA | All ports enabled |
| Graphics | The integrated GPU is off. The box has no display output. |
| GPIO | The full stock pad table, read with `inteltool` under the stock BIOS |
| LPC decodes | `0x0C00`, size `0x100`, for the Super I/O watchdog, GPIO and hardware monitor. `0x0080`, size `0x10`. The parallel port at `0x378` needs its decode set by the board code, because coreboot's common LPC code sets the wrong bit for that address. |
| Power after outage | Returns to the previous state |
| DMI VC1 | Off, as on the stock BIOS |

### Memory

The DIMM's SPD sits on an SMBus segment that's only connected while chipset pin `GPP_G11` is high. The stock BIOS drives it high before memory init and low at runtime, which is why the SPD can't be read from the OS. The port does the same: it raises `GPP_G11`, reads the SPD, then lowers it.

| Item | Detail |
|---|---|
| SPD address | `0x50` for channel A DIMM 0, with `GPP_G11` high. `0x51`–`0x53` are mapped to the other slots. |
| SPD page 1 | DDR4 selects SPD page 1, which holds the part number, by writing to address `0x37`. That's also the LAN bypass controller's address on units with relays. The port first sends an address-only read to `0x37`. Only if nothing answers does it read page 1. Memory init needs only page 0. |

### Super I/O

The NCT6776 at `0x2E` needs these logical devices:

| Device | Setting |
|---|---|
| Parallel port | `0x378`, IRQ 5, DMA 4, for the LCD |
| Serial port A | `0x3F8`, IRQ 4, the PMS port |
| Serial port B | `0x2F8`, IRQ 3, the J18 header |
| Hardware monitor | `0x0C10` and `0x0C20` |
| Watchdog and deep sleep | Listed as off |
| Floppy, keyboard controller and CIR | Off |

> **Pitfall:** coreboot's generic Super I/O code switches on every logical device that the board's devicetree doesn't mention. On this board that enabled the deep sleep logic, which shares pins with the status LED's GPIOs. The LED stayed dark under coreboot until the watchdog and deep sleep devices were listed as off. The same applies to the AG 5900's NCT6776.

The rest of the Super I/O state is copied raw from the stock BIOS, read with `superiotool -deV`. The port writes it early in boot and again once all devices are set up, and logs a warning for any register that doesn't read back as written.

### Fans

Both the system and CPU fans run the stock SMART FAN IV curve: 60, 65, 75 and 85 °C to duty 50, 80, 155 and 220 of 255, with the CPU fan on the CPU's PECI temperature. A build option swaps in a quieter curve of 60, 70, 78 and 85 °C.

## Flash and recover

1. Build the image with the stock read's descriptor and Management Engine regions.
2. Write it with the Pico as in [section 4](04-bios-console-redirection.md#programmer-route-patch-the-setting), or in place with `flashrom -p internal --ifd -i bios -w` if BIOS Lock is cleared.
3. Power off fully, then power on with the serial terminal connected. SeaBIOS boots the disk.

To go back, write the stock read the same way. From coreboot, `flashrom -p internal --ifd -i bios -w` with the stock read also works.
