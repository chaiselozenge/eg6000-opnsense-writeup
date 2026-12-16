# 15. Coffee Lake CPUs with CoffeeTime

The stock EG 6000 BIOS only runs 6th and 7th gen CPUs. After patching it with CoffeeTime 0.99, the second EG 6000 boots an 8th gen Core i3-8100 and runs it stably. ECC still works, and the original Xeon E3-1240 v6 runs the same as before.

CoffeeTime is a community tool that adds Coffee Lake support to 100-series and C230-series boards. It updates the Management Engine firmware and CPU microcode, and applies a few BIOS patches. This build followed the [oldrigrevive.com LGA1151 Coffee Mod guide](https://oldrigrevive.com/lga-1151/coffee-mod-guide/). The guide is written for consumer boards, so this page covers what's different on the EG 6000.

> **Warning:** This rewrites the whole flash chip, including the flash descriptor and the Management Engine. Use the programmer route only, never AMI's flash tool. Keep the original full-chip read. With it and the programmer, you can always go back to stock.

## Prerequisites

- **The programmer setup from [section 4](04-bios-console-redirection.md#prerequisites):** a Raspberry Pi Pico running pico-serprog, six jumper wires, and a flashrom host. Connect it to the `SPIROM1` header, as in [section 4](04-bios-console-redirection.md#spirom1-header). The board stays in the chassis.
- **BIOS console redirection already on.** The EG 6000 has no video output, so without it, a failed boot shows nothing at all. See [section 4](04-bios-console-redirection.md).
- **A Windows PC or virtual machine for CoffeeTime 0.99.** The guide suggests a spare PC or a VM, because antivirus software often flags the program. That didn't happen here.
- **A B0 stepping Coffee Lake CPU,** CPUID `906EB`, 65 W or less. See [Which CPUs](#which-cpus).
- **A Phillips screwdriver and fresh thermal paste** for the CPU swap.

## Which CPUs

Buy only B0 stepping parts, CPUID `906EB`. They work with this microcode set and need no pinmod. B0 parts include the i3-8100 SR3N5, i3-8100T SR3Y8, i3-9100 SRCZV and i3-9100T SRCZX. Check the S-spec on the CPU's lid against the guide's revision table before buying, because some models ship in more than one stepping. The i3-9100F, for example, exists as both B0 and U0.

U0, P0 and R0 parts, which include the 6-core and 8-core chips and every Xeon E-2100 listed in the guide, need more microcode in the build and might need a pinmod. Lanner isn't in the guide's pinmod table. None of them is tested here.

Stay at 65 W or less. The heatsink is passive.

## Build and flash the image

1. Read the whole 16 MB chip twice through `SPIROM1`, and check the reads, as in [section 4](04-bios-console-redirection.md#programmer-route-patch-the-setting), steps 1 to 5. Keep the first read. It's the undo image and the base for the build.
2. Open the read in CoffeeTime 0.99 and choose these settings:

   | Tab | Setting |
   |---|---|
   | ME | 11.8.77.3664 Corporate, disabled with the HAP option. A router doesn't use AMT. |
   | VBIOS and GOP | VBIOS 1062, GOP 9.0.1107. These don't matter, since the box has no video. |
   | Patches | PCIe, SKU hack, Sync cores, and Init 8+ CPUs. None of the ASUS or Gigabyte fixes. |
   | Microcode | `906EA`, `906EB`, `906E9` and `506E3`, all revision `EA`. Keep `906E9` and `506E3`, so Kaby Lake and Skylake CPUs still boot. |
   | Personal data | Nothing to transfer. The NICs keep their MAC addresses in a separate chip. |
   | Extra | RAM 2133. |

   Save the result as `coffee.bin`.

3. Repair the flash descriptor.

   > **Warning:** Don't flash CoffeeTime's output as it is. On this BIOS, CoffeeTime writes a microcode table over the first 80 bytes of the image. That wipes the descriptor signature at `0x10` and the region table, so the board might not start. Claude, Anthropic's AI assistant, found this by comparing CoffeeTime's output with the original read before the first flash.

   Copy the first 80 bytes back from the original read:
   ```sh
   dd if=read1.bin of=coffee.bin bs=80 count=1 conv=notrunc
   ```
   Check the signature:
   ```sh
   hexdump -C -n 32 coffee.bin
   ```
   Bytes `0x10`–`0x13` must read `5a a5 f0 0f`. Leave the rest of the descriptor alone. CoffeeTime's intended changes at `0x102` and `0x307` stay in place.

4. Write the image:

   > **Warning:** This step overwrites the whole chip. Make sure the original read is verified and stored safely first.

   ```sh
   flashrom -p serprog:dev=/dev/cuaU0:115200,spispeed=4M -c "W25Q128.V" -w coffee.bin
   ```
   flashrom verifies the chip after writing.

5. Leave the CMOS battery out for a few minutes, as the guide asks after a flash. Then refit it and boot with the current CPU before swapping anything.

6. In Setup, under Power & Performance, turn **SpeedStep**, **Turbo Mode**, **C states** and **C1E** back on. After the flash, Setup comes up with all four disabled. See [section 5](05-bios-settings.md) for the other settings.

7. Shut down, fit the Coffee Lake CPU with fresh paste, and boot.

To undo the mod, write the original read back in the same way.

## Results

**i3-8100, SR3N5, B0 stepping:**

- It POSTs, shows Setup on the console, and boots OPNsense.
- ECC works, and the RAM runs at 2133 MT/s.
- A 1-hour 4-thread AES load held 66–67 °C on the passive heatsink, with no machine check errors.
- Intel Speed Shift scales it from 997 to 3,600 MHz.
- The HPE 562T in the vertical slot trains at x4, 8 GT/s.

**Xeon E3-1240 v6 on the CoffeeTime BIOS:** the same as on the stock BIOS. Turbo reaches 3,896 MHz, and AES throughput is the same 17.1 GB/s.

**C-states:** with `hw.acpi.cpu.cx_lowest=Cmax`, both CPUs reach C8 on the CoffeeTime BIOS. The stock BIOS stopped at C3. That saves no measurable power.

## Power draw

Measured at the wall with the same Tapo P115 plug for both CPUs, on the CoffeeTime BIOS. The setup matches [section 1](01-hardware.md#power-draw): one 4 GB ECC stick, the 562T, no front module, a 128 GB SSD, and turbo on for the Xeon.

| State | E3-1240 v6 | i3-8100 |
|---|---|---|
| Idle (no load) | 21.2 W | 21.7 W |
| Idle (no load), with `hw.acpi.cpu.cx_lowest=Cmax` | 20.4 W | 20.4 W |
| Full AES-256-GCM load, all threads | About 74 W | About 60 W |
| AES-256-GCM throughput | 17.1 GB/s | 15.2 GB/s |

CoffeeTime itself changes nothing measurable: the Xeon draws the same on both BIOSes. The i3-8100 saves about 14 W at full load, and nothing at idle (no load).

**Inferred, pending a full test:** a lower-power CPU likely saves close to nothing in daily router use. The first EG 6000, the main router with an E3-1240 v5, averages about 29–30 W at the wall, running a live 1 GbE WAN connection with normal household traffic. Its peaks reach about 38–41 W, last about a minute, and recur every 1.5 to 2 hours. So with an internet connection the router spends nearly all its time at light load, close to idle (no load), where the i3-8100 and the Xeon draw the same.
