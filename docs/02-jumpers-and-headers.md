# 2. Jumpers and headers

The pinouts and the documented jumpers come from the Lanner NCA-4210 manual. Results marked **measured** come from tests on the EG 6000.

## Jumpers

| Jumper | Function | Settings |
|---|---|---|
| J4 | Clear CMOS | 1-2 Normal, the default. 2-3 Clear. |
| J6 | Reset type | 1-2 Hardware reset. 2-3 Software reset, the default. |
| J5 | Power mode | 1-2 ATX, the default. 2-3 AT. |
| J9 | Gen3 bypass flash | 1-2 No flash, the default. 2-3 Flash. Leave it on 1-2. This jumper only puts the bypass controller into firmware-update mode. |
| J3 | CPU PCIe lane split, CPU strap CFG6 | See the matrix below. The manual describes it as "one x8 or two x4" for the front module. |
| **J2** | CPU PCIe lane split, CPU strap CFG5 | **Not in the manual.** J2 is the second lane-split strap. See the matrix below. |

> **J3's pin 1 is the bottom pin.** The arrow at the top of that area of the board marks J1, not J3.

## J2/J3 lane-split matrix (measured)

J2 and J3 set how the CPU's 16 PCIe lanes are split. No BIOS setting is involved, and Setup has no bifurcation option. These results are with the NCS2-ISM802A module in the front bay, which carries two i350 controllers.

| J2 | J3 | CPU lane split | Result |
|---|---|---|---|
| 2-3 | 1-2, the factory setting | 2 × x8 | The module shows only **4 ports**. |
| 2-3 | 2-3 | x8 + x4 + x4 | **The module shows all 8 ports. Use this setting.** |
| 1-2 | 2-3 | Invalid | The module shows 4 ports. |
| 1-2 | 1-2 | x16 to the vertical slot only | The front bay is dead. |

The split only matters for modules with two controllers and no switch, like the ISM802A. A module with one x8 link, such as the IXM407A or the switch-based IXM405, gets its full x8 only with J3 on 1-2. With J3 on 2-3 the IXM405 still shows all 4 ports but links at x4. The IXM407A should behave the same, but I haven't tested it on 2-3. See [section 3](03-pcie-and-nics.md).

## Fan headers: Fan1 to Fan4, 5-pin

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | +12 V |
| 3 | FANIN, the tachometer |
| 4 | Not connected |
| 5 | FANOUT, the PWM control |

The WatchGuard Firebox fans use the same wiring, on pins 1, 2, 3 and 5.

## COM1: the front RJ45 port labeled "PMS"

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Signal | RTS | DTR | TxD | GND | GND | RxD | DSR | CTS |

The PMS port is wired to COM1. Nomadix used it to link to a hotel's property management system (PMS), and it isn't a serial console out of the box:

| Stage | What the PMS port shows |
|---|---|
| Stock BIOS, during POST | Nothing. BIOS console redirection is off. |
| OPNsense, or another OS set to use COM1 as its console | The OS console |
| After the BIOS patch in [section 4](04-bios-console-redirection.md) | POST and BIOS Setup as well |

Connect at 115200 8N1. The pinout matches the common Cisco RJ45 console layout, so a standard RJ45 console cable should work.

## J18: internal COM2, 2x5 header

The manual lists only 8 signals. Their order matches the common DTK pinout, so pin 9 is probably GND. I inferred that and didn't measure it. Pin 10 is the key.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Signal | DCD | DSR | RxD | RTS | TxD | CTS | DTR | RI | GND, inferred |

## SPIROM1: BIOS flash header, 2x5

Lanner's factory programming port for the BIOS flash chip. A Raspberry Pi Pico on this header can read and write the whole chip without taking the board out. For the pinout, wiring and orientation, see [SPIROM1 header in section 4](04-bios-console-redirection.md#spirom1-header).

## Internal USB 3 header

The blue internal USB 3 header sits very close to the front module cage. To use it, I recommend a right-angle adapter cable for a USB 3 header. I found mine on Amazon as "Motherboard header to USB 3.0 dual ports Left angled" and paid about $10. The motherboard header is keyed toward the CPU, so the angled plug routes the cable along the edge of the module cage instead of straight up. This also keeps the USB cables clear of the PCIe extension cable that runs to the rear NIC. Check that the plug turns the cable sideways before you buy. A USB 3.2 stick on the header linked at SuperSpeed 5 Gbps and read 126 MB/s with `dd`, against 35 MB/s for a USB 2 stick.

<a href="../images/eg6000-usb3-knockouts.jpg"><img src="../images/eg6000-usb3-knockouts.jpg" width="400" alt="Inside the EG 6000 near the rear panel. A right-angle plug on the JUSB1 header next to the front module cage feeds two cables that loop over the right-angle adapter to two USB 3 ports mounted in rear knockouts. The middle knockout, shaped for a serial or VGA connector, is still covered."></a>

The right-angle USB 3 cable in the EG 6000, at the rear right as seen from the front, just below the rear PCIe slot. The PCIe card is removed for the photo. The plug on `JUSB1` turns the cable sideways, and its two ports sit in the outer rear knockouts. The middle knockout is still covered. Click the photo for full size.

To bring the J18 serial, VGA1 or USB 3 headers outside the case, use one of the three covered knockouts on the rear panel, see [section 1](01-hardware.md#the-unit).

## VGA1: 2x6 header, pin 8 removed as the key

I didn't test this header, and once the BIOS is on the serial console you don't need it. The board reportedly has no onboard video without Lanner's optional OPMA card, which claims to add IPMI remote management and VGA.

## JTPM1: TPM header, 2x6

`JTPM1` sits just in front of the CPU heatsink, next to the board's model label. Pin 1 is at the bottom left, marked with a triangle. The manual doesn't mention it, and Nomadix shipped the EG 6000 without a module.

Lanner's own **IAC-TPM01** module fits it. Mine came out of a Cisco vEdge 5000, another Lanner-built box. It carries an Infineon SLB9660, a TPM 1.2 on the LPC bus. Line up the module's square pad, pin 1, with the triangle on the board. It's a 2x6 header, not the common 14-pin or 20-pin PC TPM header, so generic TPM modules won't fit.

On the stock BIOS, OPNsense finds it as soon as the driver is loaded:

```
kldload tpm
```

```
dmesg | grep -i tpm
```

`dmesg` shows `tpm0: <Trusted Platform Module> iomem 0xfed40000-0xfed44fff on acpi0` and `tpm: device 0x001a15d1`, which is Infineon's vendor ID with the SLB9660's device ID, and `/dev/tpm` appears. FreeBSD warns that the `tpm` driver is Giant locked and may be removed before FreeBSD 16.0. Nothing in OPNsense uses the TPM, so for a firewall it's a curiosity rather than a feature.

## Front panel

| Control | Behavior |
|---|---|
| Top LED | Power |
| Middle LED | System status. I use it as a WAN light. See [section 8](08-status-led.md). |
| Bottom LED | Disk activity |
| Reset pinhole | With J6 on 2-3, the default, the switch is a plain input. Pressing it does nothing. Software has to read it, and OPNsense doesn't see it. With some code, I use the switch to wake the LCD backlight. See [section 7](07-lcd.md#optional-wake-the-backlight-with-the-reset-switch). |
| Rear power switch | Performs a proper shutdown of OPNsense |
