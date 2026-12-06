# 1. Hardware

## Prerequisites

You only use these when repeating the hardware checks discussed on this page:

- **`dmidecode` on OPNsense,** for the ECC and memory checks. OPNsense doesn't include it, so install it with `pkg install dmidecode`.
- **Root access** on OPNsense, using the console or SSH.
- **For the CPU microcode check:** a Windows PE USB key with a current AMI AFU, and MCExtractor on a PC to read the dump.

## The unit

| Item | Detail |
|---|---|
| Product | Nomadix EG 6000 hospitality gateway. The unit was bought used, without its case lid. I made a replacement lid. It isn't pretty, but it fits tightly, so its airflow should be close to a stock unit's. |
| Board | Lanner NCB-4210BE, a Nomadix OEM board with a label dated 2019-02-20. It's closest to a retail Lanner NCA-4210 with an Intel C236 chipset, so its manual and datasheet mostly apply. The board has an mSATA socket, a spot for a 2.5" drive bay, and an OPMA socket for Lanner's optional IPMI and VGA card. |
| BIOS | AMI Aptio V 5.12, build `FNCA4210B0NM16V111` dated 02/20/2019, ROM ID `NCA-4210B-NM1 Ver.BG0`. The BIOS boots in legacy mode through the Compatibility Support Module (CSM), so `sysctl machdep.bootmethod` returns `BIOS`. The Intel Management Engine firmware is 11.8.50.3425. |
| Chassis | 1U green steel case, in Nomadix's green, with a removable front plate that covers the expansion bay. It takes rack ears, and the unit I have included them. |
| Front panel | From left to right: three LEDs for power, status and disk activity; a 20x2 character LCD with no buttons, labeled "EG6000" above and "Nomadix" below; the reset pinhole; an RJ45 console port labeled "PMS", which is COM1; two USB ports; six 1GBe Ethernet ports labeled WAN and ETH1 to ETH5; two 1GBe SFP ports labeled SFP0 and SFP1; and the cover for the front expansion bay. The PMS port looks identical to the Ethernet ports. See [section 2](02-jumpers-and-headers.md#front-panel). |
| Rear panel | Left to right, as seen from the front of the box: the power supply inlet; the power switch; four fan positions with two fans fitted; and a PCIe expansion slot with a blanking plate. The power switch acts as a power button, so pressing it shuts OPNsense down cleanly instead of cutting the power. |
| Power | FSP220-50LH power supply, 220 W, with an 80 Plus Silver label. |
| As shipped | Intel Core i3-7101E, a Kaby Lake CPU with 2 cores, 4 threads, 3.9 GHz and no turbo, plus one 4 GB Transcend TS512MLH72V1H DDR4 ECC stick, running at 2133 MT/s. ECC is supported. |
| Similar hardware | The WatchGuard Firebox M370, M470, and M570 use a very similar board. The WGXepc tool identifies those Fireboxes by the SMBIOS product name `NCB-4210WG`. See [section 13](13-m570.md) for the M570 and [section 14](14-m370.md) for the M370. |

<a href="../images/eg6000-inside-labeled.jpg"><img src="../images/eg6000-inside-labeled.jpg" width="400" alt="Inside the EG 6000 with the lid off, labeled: IPMI module slot, LAN magnetics, SATA ports, mSATA slot, the non-functional and functional PCIe x8 slots, empty relay footprints, the USB header, the right-angle adapter and the rear PCIe opening."></a>

Inside the second EG 6000. The OEM plastic fan shroud is removed for this photo. The relay footprints next to the SFP ports are empty, and the bypass controller doesn't answer, so this unit has no bypass. The first EG 6000 has the relays fitted, and its bypass controller answers. See [section 10](10-lan-bypass.md). The blue internal USB header is USB 3. Click the photo for full size, or see the [unlabeled photo](../images/eg6000-inside.jpg).

**The internal USB 3 header sits very close to the front module cage.** To use it, I recommend a right-angle adapter cable for a USB 3 header. I found mine on Amazon as "Motherboard header to USB 3.0 dual ports Left angled" and paid about $10. The motherboard header is keyed toward the CPU, so the angled plug routes the cable along the edge of the module cage instead of straight up. This also keeps the USB cables clear of the PCIe extension cable that runs to the rear NIC. Check that the plug turns the cable sideways before you buy. A USB 3.2 stick on the header linked at SuperSpeed 5 Gbps and read 126 MB/s with `dd`, against 35 MB/s for a USB 2 stick.

## Microcode in the stock BIOS

This is reference only, with nothing to do. It shows which CPU families the stock BIOS carries microcode for.

I dumped the BIOS from Windows PE with a current AMI AFU, using `AFUWINx64 /O`. MCExtractor on the 6 MB BIOS region found these entries:

| CPUID | CPU family | Microcode revision | Tested |
|---|---|---|---|
| 906E9 | Kaby Lake: the stock i3-7101E, 7th-gen Core, Xeon E3 v6 | 0x84 | Yes |
| 506E3 | Skylake: 6th-gen Core, Xeon E3 v5 | 0xC2 | Yes |
| 506E8, 906EA, 906EB | Other steppings | present | No |


## CPU tests

I tested these CPUs with no BIOS changes:

| CPU | Result |
|---|---|
| i3-7101E, stock | ECC works. |
| Xeon E3-1240 v5, 80 W | **Kept.** ECC works. With turbo off, a full 8-thread AES load from `openssl speed -multi 8` peaked at 66–74 °C on the stock heatsink. |
| Xeon E3-1240 v6, 72 W | Tested on EG 6000 with its stock BIOS. ECC works, and the BIOS carries microcode revision `0x84` for it. See the turbo results below. |
| i7-7700K, 91 W | Boots, and RAM runs at 2400 MT/s. It reached 97 °C on the stock heatsink and 85 °C with a 1U active cooler, so I didn't keep it. |
| i3-8100, SR3N5, B0 stepping | **Doesn't POST** on the stock BG0 BIOS. It powers on, the LCD flashes, and the box shuts off. It does boot after the BIOS is patched with [CoffeeTime](https://oldrigrevive.com/lga-1151/coffee-mod-guide/) 0.99, a community mod that adds Coffee Lake support. ECC works, and a 5-minute 4-thread AES load peaked at 67 °C on the stock heatsink. The CoffeeTime steps and the remaining tests will get their own section. |

The BIOS ships with turbo disabled. With BIOS access, I enabled turbo. See [section 4](04-bios-console-redirection.md) for how.

Turbo results for the E3-1240 v5:

- The turbo ratios are 39/39/38/37: 3.9 GHz on 1–2 cores and 3.7 GHz on all four.
- The power limits are PL1 80 W and PL2 100 W.
- A 10-minute all-thread load held 3,703–3,704 MHz on all cores, with no throttling.
- The temperature peaked at 71 °C around minute 4, then settled at 67–69 °C.

For the E3-1240 v6, I didn't change the BIOS. It keeps Intel's turbo ratios but sets the turbo disable bit, the same as the M370's BIOS. Clearing that bit from OPNsense turns turbo on until the next reboot. The commands are in the M370 [turbo row](14-m370.md#differences-from-the-eg-6000).

Turbo results for the E3-1240 v6:

- The turbo ratios are 41/40/40/39: 4.1 GHz on 1 core and 3.9 GHz on all four.
- The CPU had fresh Arctic MX-7 thermal paste.
- A 5-minute 8-thread `openssl speed` load ran at 3,895 MHz.
- The hottest core read 66 °C at about 3 minutes. The fans sped up gradually under the load. Within seconds of the load ending, the cores were back to 45–47 °C and the fans slowed down.

## Power draw

I measured the second EG 6000 at the wall with a Tapo P115 smart plug. It had an E3-1240 v6, one 4 GB ECC stick, the HPE 562T X550 card, no front module, a 128 GB SSD, and the stock BIOS with turbo on.

| State | Draw |
|---|---|
| Off, plugged in | 0.4 W |
| Idle | 21.2 W |
| Idle, with `hw.acpi.cpu.cx_lowest=Cmax` | 20.3 W |
| 8-thread `openssl speed` AES-256-GCM load | 72–73 W, steady |

C1E made no measurable difference at idle. See [section 5](05-bios-settings.md).

## RAM

The board has two DDR4 UDIMM slots that take ECC or non-ECC memory. The manual gives a limit of 16 GB per slot, 32 GB in total, at up to 2400 MT/s.

> **Registered memory doesn't work.** These boards take unbuffered DIMMs only, so the registered ECC RDIMMs common in used server listings won't run. I tested an 8 GB DDR4-2400 RDIMM in the M370 and it didn't POST. The speaker beeped steadily and neither power switch responded, so I had to pull the power. With the stock UDIMM back in, it booted right away. [The Netgate M370 thread](https://forum.netgate.com/topic/140213/pfsense-on-watchguard-m370/134) reports the same behavior.

| Configuration | Result |
|---|---|
| 2 × 4 GB ECC, Transcend TS512MLH72V1H | Dual channel at 2133 MT/s, which is the E3-1240 v5's memory limit. `dmidecode -t 16` reports *Single-bit ECC*. |
| 2 × 8 GB non-ECC, a mismatched pair: SK hynix HMA81GU6CJR8N-XN, DDR4-3200, and Micron MTA8ATF1G64AZ-2G6E1, DDR4-2666 | Works at 2133 MT/s with 16 GB. |

- Use `dmidecode -t 16` to check whether ECC is on. With ECC on, its *Error Correction Type* line reads *Single-bit ECC*.
- Use `dmidecode -t 17` to check each stick's size, speed, and part number.

## Storage

The final build boots from a 256 GB mSATA. A reboot takes about one minute, from the shutdown until OPNsense is ready.

The factory boot order is SATA, then mSATA, then USB. Until you have BIOS access, a USB installer boots only if every other disk is removed, or wiped on another computer so it has nothing to boot. See [section 6](06-opnsense-install.md). Once you have BIOS access, use **Boot Override** on the Save & Exit page in Setup instead.
