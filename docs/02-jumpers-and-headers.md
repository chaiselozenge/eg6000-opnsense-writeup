# 2. Jumpers and headers

The pinouts and the documented jumpers come from the Lanner NCA-4210 manual. Results marked **measured** are my own, on the EG 6000.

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

The PMS port is wired to COM1. Nomadix used it to link to a hotel's property management system (PMS), and it isn't a console out of the box:

| Stage | What the PMS port shows |
|---|---|
| Stock BIOS, during POST | Nothing. BIOS console redirection is off. |
| OPNsense, or another OS set to use COM1 as its console | The OS console |
| After the BIOS patch in [section 4](04-bios-console-redirection.md) | POST and BIOS Setup as well |

Connect at 115200 8N1. The pinout matches the common Cisco RJ45 console layout, so a standard RJ45 console cable should work.

Nomadix's own OS used a USB-to-serial dongle on the upper front USB port at 9600 baud. That port works only after the OS starts, and never shows POST.

## J18: internal COM2, 2x5 header

The manual lists only 8 signals. Their order matches the common DTK pinout, so pin 9 is probably GND. I inferred that and didn't measure it. Pin 10 is the key.

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Signal | DCD | DSR | RxD | RTS | TxD | CTS | DTR | RI | GND, inferred |

## VGA1: 2x6 header, pin 8 removed as the key

I didn't test this header, and once the BIOS is on the serial console you don't need it. The board reportedly has no onboard video without Lanner's optional OPMA card, which adds IPMI remote management and VGA.

## Front panel

| Control | Behavior |
|---|---|
| Top LED | Power |
| Middle LED | System status. I use it as a WAN light. See [section 8](08-status-led.md). |
| Bottom LED | Disk activity |
| Reset pinhole | With J6 on 2-3, the default, the switch is a plain input on chipset pad GPP_G10, active low. Software has to read it, and OPNsense doesn't, so a press does nothing. Nomadix's I/O guide says a short press restarts the box and a 10-second hold resets the admin login. It didn't show up on the LCD's parallel port, the NCT6776 Super I/O chip, or as an ACPI interrupt. I use the switch to wake the LCD backlight. See [section 7](07-lcd.md#optional-wake-the-backlight-with-the-reset-switch). |
| Rear power switch | Shows up on the NCT6776 Super I/O, logical device 0A. Register E3 bit 2 pulses, and register E6 bit 4 latches. |
