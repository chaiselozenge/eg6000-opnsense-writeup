# 3. PCIe slots and NIC numbering

## Slot map (measured)

| Slot | Wired to | Notes |
|---|---|---|
| **Vertical x8 motherboard slot**, next to the BIOS battery | CPU root port 0:1:0 | Full x8 at PCIe Gen3. This is the best place for an add-in NIC. Because the slot is vertical, you need a PCIe extension cable. When tested, the ISM802A module using the extension cable shows only 4 ports here because this slot isn't split. |
| **Front expansion bay** | CPU root ports 0:1:1 and 0:1:2 | Fed through the board's PCIe x8 motherboard edge with a right-angle adapter, an RC-87591 or an RC-75842 depending on the unit. An 8-port module needs J2 and J3 on 2-3. See [section 2](02-jumpers-and-headers.md). |
| Horizontal x8-sized slot, behind the front ports | Nothing | **Dead on this unit.** No jumper combination wakes it, and all 20 chipset root ports are enabled in Setup. The lanes, clock or switch probably weren't fitted on the Nomadix board. |
| Platform Controller Hub (PCH) | 8 × x1 links | One link for each onboard i210 port, plus one spare. |

## Front module: Lanner NCS2-ISM802A (tested)

**The ISM802A works in the EG 6000** I used it for testing, and I don't need the extra 1GBe ports. If you do, here's what to expect.

The ISM802A has 8 × 1 GbE SFP ports on two Intel i350 controllers. It has no bypass relays I can find, and it uses a standard x8 edge connector. It needs J2 and J3 on 2-3 (default) to show all 8 ports. See [section 2](02-jumpers-and-headers.md).

With the module fitted, Setup shows root port 0:1:1 at **x4 Gen2**. That's the i350's maximum, so the module runs at full speed.

> **Warning:** Fitting the ISM802A to a working OPNsense host breaks its interface assignments. The module always takes `igb0`–`igb7`, and every onboard port number moves up by 8. OPNsense stores assignments by interface name and number, so any WAN and LAN assignments get redirected to the module's ports. Fit the module before you assign interfaces, or be ready to reassign them from the OPNsense console with option 1. Removing the module shifts the numbers back.

## Front module: Lanner NCS2-IXM407A-VV1

The IXM407A has 4 × 10 GbE SFP+ ports on one Intel X710 controller. It's the module from my M570, see [section 13](13-m570.md), and the AG 5900 detects it at x8 PCIe 3.0 too. See [section 12](12-ag5900.md).

On my second EG 6000, with its RC-75842 adapter, `pciconf -lc ixl0` shows `link x8(x8) speed 8.0(8.0)`, so it runs at the X710's full x8 PCIe 3.0. It uses the `ixl` driver, so its ports are `ixl0`–`ixl3` and the onboard ports keep their `igb0`–`igb7` names. Unlike the ISM802A, fitting it doesn't break interface assignments. I haven't passed traffic through it in the EG 6000 yet.

**TODO:** routing speed test. Route at full speed between two of the module's ports, and record throughput, CPU load and heat.

## NIC numbering under OPNsense

| Hardware | Without the module, as in my final build | With the ISM802A fitted |
|---|---|---|
| ISM802A, first i350 controller, on PCI bus 2 | Not present | `igb0`–`igb3` |
| ISM802A, second i350 controller, on PCI bus 3 | Not present | `igb4`–`igb7` |
| Onboard i210 copper ports | `igb0`–`igb5` | `igb8`–`igb13` |
| Onboard i210-IS SFP ports | `igb6`–`igb7` | `igb14`–`igb15` |
| X550-T2 in the vertical slot | `ix0`–`ix1` | `ix0`–`ix1` |

To see which port is which, use OPNsense console option 1. It lists each `igb` port as "I210 (Copper)" or "I210 (Fiber)" before it asks for assignments.

The onboard ports follow their front panel labels, from left to right:

| Label | Port |
|---|---|
| WAN | `igb0` |
| ETH1–ETH5 | `igb1`–`igb5` |
| SFP0, SFP1 | `igb6`, `igb7` |

> **The RJ45 socket labeled "PMS" is the console port, not an Ethernet port.** It sits left of the USB ports and looks identical to the Ethernet ports.

The onboard SFP ports show as "Fiber", and `ifconfig` reports `1000baseSX`, whatever module is fitted. Two copper 1000BASE-T modules linked fine in both SFP ports: a Dell EMC SFP-1G-T and an FS SFP-GB-GE-T. The `igb` driver doesn't pass the module's details through, so `ifconfig -v` shows nothing about the module.

I use `igb0` for WAN and `igb1` for one LAN port, which are the first two onboard copper ports. Bypass is disabled on those ports. See [section 10](10-lan-bypass.md).

The X550 shows up as `ix`, so it doesn't change the `igb` numbers either way.
