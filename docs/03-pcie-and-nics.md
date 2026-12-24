# 3. PCIe slots and NIC numbering

## Slot map (measured)

| Slot | Wired to | Notes |
|---|---|---|
| **Vertical x8 motherboard slot**, next to the BIOS battery | CPU root port 0:1:0 | Full x8 at PCIe Gen3. This is the best place for an add-in NIC. Because the slot is vertical, you need a PCIe extension cable. When tested, the ISM802A module using the extension cable shows only 4 ports here because this slot isn't split. |
| **Front expansion bay** | CPU root ports 0:1:1 and 0:1:2 | Fed through the board's PCIe x8 motherboard edge using a right-angle adapter, an RC-87591 or an RC-75842 depending on the unit. With J3 on 1-2, the factory setting, the bay gets one x8 link on 0:1:1. With J3 on 2-3 it gets two x4 links, 0:1:1 and 0:1:2. The ISM802A needs 2-3 to show all 8 ports. The IXM405 and IXM407A want 1-2 for the full x8. See [section 2](02-jumpers-and-headers.md). |
| Horizontal x8-sized slot, behind the front ports | Nothing | **Dead on this unit.** No jumper combination wakes it, and all 20 chipset root ports are enabled in Setup. The lanes, clock or switch probably weren't fitted on the Nomadix board. |
| Platform Controller Hub (PCH) | 8 × x1 links | One link for each onboard i210 port, plus one spare. |

## Front module: Lanner NCS2-ISM802A (tested)

It served for testing only, since this build doesn't need extra 1GBe ports. If you do, here's what to expect.

The ISM802A has 8 × 1 GbE SFP ports on two Intel i350 controllers. It has a standard x8 edge connector. It needs J2 and J3 on 2-3 to show all 8 ports. J3 ships on 1-2, so move it. See [section 2](02-jumpers-and-headers.md).

With the module fitted, Setup shows root port 0:1:1 at **x4 Gen2**. That's the i350's maximum, so the module runs at full speed.

> **Warning:** Fitting the ISM802A to a working OPNsense host breaks its interface assignments. The module always takes `igb0`–`igb7`, and every onboard port number moves up by 8. OPNsense stores assignments by interface name with number, so any WAN and LAN assignments get redirected to the module's ports. Fit the module before you assign interfaces, or be ready to reassign them from the OPNsense console with option 1. Removing the module shifts the numbers back.

## Front module: Lanner NCS2-IXM407A-VV1 (tested)

The IXM407A has 4 × 10 GbE SFP+ ports on one Intel X710 controller.

On the EG 6000 with a RC-75842 adapter, `pciconf -lc ixl0` shows `link x8(x8) speed 8.0(8.0)`, so it runs at the X710's full x8 PCIe 3.0. It uses the `ixl` driver, so its ports are `ixl0`–`ixl3` and the onboard ports keep their `igb0`–`igb7` names.

### Copper 10GBASE-T SFP+ module

**A copper 10GBASE-T SFP+ module runs at full 10 Gb/s in the IXM407A.** The X710 accepted it with no unsupported-module error, and it carried 9.41 Gb/s each way for 10 minutes with no link drops and no lost packets.

The module is an H!Fiber 10Gb copper SFP+, sold for about $30 as compatible with Cisco, Ubiquiti and MikroTik. Its memory reads vendor name "OEM" and part number SFP-10G-T. It reports itself to the X710 as a 10GBASE-SR fiber module with an LC connector. That might be why the X710 accepts it, but this is a guess. Other brands of copper module might be refused.

The test setup:

- The module in the IXM407A's third port, in the M570, under Ubuntu with the `i40e` driver and X710 firmware NVM 6.01.
- A copper cable to the HPE 562T in the second EG 6000, which linked at `10Gbase-T`.
- `iperf3` with 4 TCP streams, 10 minutes in each direction.

| Check | Result |
|---|---|
| Throughput | 9.41 Gb/s each way, for 10 minutes |
| Link | 10 Gb/s, no drops |
| CRC errors | None on either end |
| Packets lost on the link | None of about 48.8 million over 60 s each way, by the port counters on both ends |
| Module temperature, idle with a link | 40.6 to 45.7 °C, average 42.6 °C |
| Module temperature, 10 minutes at full speed | Highest 43.9 °C, leveling off near 41 °C |
| A temperature reading from an unlinked module in the next port | 32.1 °C |

The temperatures come from the module's own sensor. Full-speed traffic didn't heat the module. The case temperature wasn't measured. TCP resent about 0.03 to 0.04 % of segments, but those were duplicates caused by reordering inside the two hosts, not loss on the link.

Not tested yet: the module under OPNsense's `ixl` driver, two copper modules side by side, and copper modules in the IXM405A.

## Front module: Lanner NCS2-IXM405A (tested)

The IXM405 has 4 × 10 GbE SFP+ ports. Unlike the IXM407A, it carries two heatsinks: one over each of its two Intel 82599ES dual-port controllers. A PLX PEX 8724 PCIe Gen3 switch sits between the edge connector and the two controllers, so the module needs only one link from the host and doesn't depend on the lane split.

| J3 | Link | Result |
|---|---|---|
| 1-2, the factory setting | `pci0:0:1:1` at `x8(x8) speed 8.0(8.0)` | All 4 ports. **Use this setting.** |
| 2-3 | `pci0:0:1:2` at `x4(x4) speed 8.0(8.0)`; 0:1:1 has no link | All 4 ports, but the host link tops out around 31 Gbps, less than the four ports can carry. |

It uses the `ix` driver, so its ports are `ix0`–`ix3` and the onboard ports keep their `igb0`–`igb7` names. `pciconf -lv` lists the PLX switch as `pcib` bridges and each controller as "82599ES 10-Gigabit SFI/SFP+ Network Connection". If an X550 is also fitted, both use `ix`, so check the order before assigning interfaces.

To check the link and the port count:

```
pciconf -lc pci0:0:1:1 | grep link
pciconf -l | grep -c ix
```

## NIC numbering under OPNsense

| Hardware | Without the module, as in the final build | With the ISM802A fitted |
|---|---|---|
| ISM802A, first i350 controller, on PCI bus 2 | Not present | `igb0`–`igb3` |
| ISM802A, second i350 controller, on PCI bus 3 | Not present | `igb4`–`igb7` |
| Onboard i210 copper ports | `igb0`–`igb5` | `igb8`–`igb13` |
| Onboard i210-IS SFP ports | `igb6`–`igb7` | `igb14`–`igb15` |
| X550-T2 in the rear slot | `ix0`–`ix1` | `ix0`–`ix1` |

To see which port is which, use OPNsense console option 1. It lists each `igb` port as "I210 (Copper)" or "I210 (Fiber)" before it asks for assignments.

The onboard ports follow their front panel labels, from left to right:

| Label | Port |
|---|---|
| WAN | `igb0` |
| ETH1–ETH5 | `igb1`–`igb5` |
| SFP0, SFP1 | `igb6`, `igb7` |

> **The RJ45 socket labeled "PMS" is the console port, not an Ethernet port.** It sits left of the USB ports and looks identical to the Ethernet ports.

The onboard SFP ports show as "Fiber", and `ifconfig` reports `1000baseSX`, whatever module is fitted. Two copper 1000BASE-T modules linked fine in both SFP ports: a Dell EMC SFP-1G-T and an FS SFP-GB-GE-T. The `igb` driver doesn't pass the module's details through, so `ifconfig -v` shows nothing about the module.

Bypass is disabled on all ports. See [section 10](10-lan-bypass.md).
