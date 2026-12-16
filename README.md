# OPNsense on a Nomadix EG 6000

The Nomadix EG 6000 is a hospitality gateway that's available on the used market. Inside is a version of the Lanner NCB-4210 board, which is the same general OEM platform used by the WatchGuard Firebox M370, M470, and M570. With an upgrade to a Xeon CPU, added ECC RAM, and a 10 GbE card, the EG 6000 makes a very capable OPNsense box.

This work owes a lot to the [pfSense on Watchguard M370](https://forum.netgate.com/topic/140213/pfsense-on-watchguard-m370) thread on the Netgate forum. The M570's custom BIOS came from there, as did some of the ideas for what this platform can take as expansion.

This repository records the whole build: the hardware inside, the jumpers that matter, how to get the BIOS onto the serial console, and how to get the LCD, the status LED and the fans working under OPNsense.

> Every result here was measured on the units described here unless a page says otherwise.

## Which box to buy

<a href="images/lanner-stack.jpg"><img src="images/lanner-stack.jpg" width="600" alt="Four 1U boxes stacked, top to bottom: WatchGuard Firebox M370, Nomadix EG 6000, WatchGuard Firebox M570 with a front module fitted, and Nomadix AG 5900. Spare front module plates and a Raspberry Pi Pico sit on top."></a>

Top to bottom: the WatchGuard Firebox M370, Nomadix EG 6000, WatchGuard Firebox M570 and Nomadix AG 5900. Click the photo for full size.

In my opinion, these are the picks on this Lanner platform. Prices are what I paid in Q4 2026. Used sellers ask for more and prices vary, but always negotiate.

| Box | What I paid | HW Gen | Best for |
|---|---|---|---|
| Nomadix EG 6000 | About $100 | DDR4 C236 | More than 1 Gb/s, with a standard PCIe NIC |
| WatchGuard Firebox M570 | About $150 | DDR4 C236 | More than 1 Gb/s, with a Lanner front module |
| WatchGuard Firebox M470 | About $100 | DDR4 C236 | The same as the M570. No practical difference so far, so it's the better buy when it costs less. |
| WatchGuard Firebox M370 | About $100 | DDR4 C236 | 1 Gb/s at a low price. It has no expansion. |
| Nomadix AG 5900 | About $50 | DDR3 C226 | The cheapest start at 1 Gb/s, with room to add a front module later |

The EG 6000 and M570 take the same CPUs and RAM for all practical purposes, so buy whichever you can get cheaper, after one question:

- **Want a standard PCIe NIC?** Pick the Nomadix EG 6000. It'll take a standard PCIe card in rear slot, using an extension cable. The M570 has no rear slot, so its only expansion is a Lanner front module.
- **Happy to source a Lanner front module?** Either box works.

A 10 GbE PCIe NIC costs about $100. Lanner front modules typically sell for about $200.

The Nomadix AG 5900 is the budget choice if a 1 Gb/s internet connection is enough today. It has a front bay for a module later, but its case can't mount a standard PCIe card.

## First jobs on a used box

You'll need a Phillips screwdriver, a CR2032 coin cell, compressed air or a soft brush, thermal paste, and isopropyl alcohol with a lint-free cloth.

1. **Check the fans for noise and dust.** Clean them, and replace any that whine. See [section 9](docs/09-fans.md#used-units-clean-the-fans-and-check-for-noisy-ones).
2. **Replace the motherboard battery.** All of these boxes use a CR2032 coin cell. On the Nomadix boards it stands vertically in its holder. On the WatchGuard M370, M470 and M570 it lies flat.
3. **Replace the CPU thermal paste.** On a box this old, the stock paste has likely dried to the consistency of old bubblegum. Remove the heatsink, clean both surfaces with isopropyl alcohol, and apply some paste.

## Final build

| Part | What's fitted |
|---|---|
| Board | Lanner NCB-4210, a Nomadix OEM version of the Lanner NCA-4210 with an Intel C236 chipset |
| BIOS | AMI Aptio V 5.12, build `FNCA4210B0NM16V111` dated 02/20/2019 |
| CPU | Intel Xeon E3-1240 v5, 4 cores and 8 threads, turbo enabled. |
| RAM | 2 × 4 GB DDR4 ECC UDIMM, Transcend TS512MLH72V1H, dual channel at 2133 MT/s, ECC active |
| Boot disk | 256 GB mSATA |
| Add-in NIC | Intel X550-T2 in the back expansion slot using a PCIe extension cable sold as 20 cm |
| Console | The front RJ45 port labeled "PMS", wired to COM1. Under OPNsense it carries the serial console at 115200 8N1. If you perform a BIOS patch, it'll display POST and BIOS Setup.|
| Extras | Front LCD driven by LCDproc, the middle LED used as a WAN up/down light, using the reset switch for other tasks, checking the bypass relay status |

## Contents

1. [Hardware](docs/01-hardware.md): the unit, CPU and RAM tests, and some heat results
2. [Jumpers and headers](docs/02-jumpers-and-headers.md): includes the undocumented J2 lane-split jumper and where the reset pinhole is wired
3. [PCIe slots and NIC numbering](docs/03-pcie-and-nics.md): includes the tested front modules
4. [BIOS console redirection](docs/04-bios-console-redirection.md): patching the BIOS settings with a Raspberry Pi Pico, or with AMI's flash tool from a Windows PE stick
5. [BIOS settings](docs/05-bios-settings.md): what Setup offers, and what was chosen
6. [Installing OPNsense](docs/06-opnsense-install.md): serial install, first boot, settings worth changing
7. [Front LCD](docs/07-lcd.md): includes using the reset switch to wake the backlight
8. [Status LED as a WAN indicator](docs/08-status-led.md)
9. [Fans](docs/09-fans.md)
10. [LAN bypass relays](docs/10-lan-bypass.md)
11. [Intel X550-T2](docs/11-x550.md)
12. [The Nomadix AG 5900](docs/12-ag5900.md)
13. [The WatchGuard Firebox M570](docs/13-m570.md)
14. [The WatchGuard Firebox M370](docs/14-m370.md)
15. [Coffee Lake CPUs with CoffeeTime](docs/15-coffeetime.md): running an i3-8100 on a patched BIOS
16. [coreboot on the AG 5900](docs/16-coreboot-ag5900.md): an open-source BIOS replacement, with turbo
17. [coreboot on the EG 6000](docs/17-coreboot-eg6000.md): the same for the EG 6000, on Intel's FSP
18. [The WatchGuard Firebox M470](docs/18-m470.md)

## Credits and licenses

- **Text and images:** [CC BY 4.0](LICENSE). You're welcome to reuse and adapt them, with credit to this repository.
- **Code:** the small helper programs and scripts the pages use, such as the reset switch readers, are in [eg6000-opnsense](https://github.com/chaiselozenge/eg6000-opnsense) under the BSD 2-Clause license.
- **Not included:** Lanner and Nomadix manuals or BIOS images. They aren't redistributable here, so the pages link to them when available.

Thanks to the people behind these projects:

| Project | What it's used for |
|---|---|
| [pfSense on Watchguard M370](https://forum.netgate.com/topic/140213/pfsense-on-watchguard-m370), Netgate forum | The starting point: the M570's custom BIOS, expansion options, and years of shared findings on this platform |
| [WGXepc](https://github.com/stephenw10/WGXepc) | The status LED and fan control |
| [LCDproc](https://github.com/lcdproc/lcdproc) | The front LCD |
| [pico-serprog](https://github.com/stacksmashing/pico-serprog) | Using a Raspberry Pi Pico as a flash programmer |
| [flashrom](https://www.flashrom.org/) | Reading and writing the BIOS and NIC flash chips |
| [UEFITool](https://github.com/LongSoft/UEFITool) | Finding the Setup settings in the BIOS image |
| [IFRExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS) | Mapping Setup options to their offsets |
| [MCExtractor](https://github.com/platomav/MCExtractor) | Listing the CPU microcode in the BIOS |
| [coreboot](https://www.coreboot.org/) and [SeaBIOS](https://www.seabios.org/) | The open-source BIOS on the AG 5900 and EG 6000 |
| [LGA1151 Coffee Mod guide](https://oldrigrevive.com/lga-1151/coffee-mod-guide/), oldrigrevive.com, and CoffeeTime | Patching the BIOS for Coffee Lake CPUs |
