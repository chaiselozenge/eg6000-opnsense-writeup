# 6. Installing OPNsense

## Prerequisites

- **OPNsense serial installer image** for amd64, written to a USB key. These pages were tested on OPNsense running FreeBSD 15.1.
- **RJ45 console cable** for the front port labeled "PMS", which is COM1. Set your terminal to 115200 8N1. The serial installer and OPNsense use this port as their console. Without the BIOS patch, the port stays blank until the installer starts. See [section 2](02-jumpers-and-headers.md).
- **Network:** an upstream connection for WAN, and a PC on the LAN side to reach the web interface.
- **BIOS access** is optional, but it makes USB boot much easier. See [section 4](04-bios-console-redirection.md).
- **Root access.** OPNsense's console and SSH log in as root, so the commands on these pages don't need `sudo`.
- **Reboots:** the installer ends in a reboot.

> **Root's shell is csh.** Run `sh` before pasting any sh-style command, such as a `for` loop, `$(…)` or `2>&1`. In csh itself, single-quote any pattern that contains `$`, because csh expands `$` inside double quotes.

## Serial install

This section covers only what's specific to the EG 6000. For the general procedure, see OPNsense's [Initial Installation & Configuration](https://docs.opnsense.org/manual/install.html) guide.

> **Warning:** The installer erases the disk you install to. With several disks fitted, remove the ones you want to keep before you start.

1. Connect your console cable to the PMS port.
2. Boot from the USB key.
   - With BIOS access, use **Boot Override** on the Save & Exit page in Setup.
   - Without BIOS access, the boot order is SATA, then mSATA, then USB. The box boots from any bootable disk before the USB key, so either remove the other disks, or wipe the target disk on another computer first. I wiped the disk on a PC and formatted it with no boot partition, then fitted it. The installer partitions the disk itself.
3. Log in as `installer`, and install to the target disk.
   The installer offers UFS or ZFS. In [the Netgate M370 thread](https://forum.netgate.com/topic/140213/pfsense-on-watchguard-m370/25), a user's UFS install needed several reboots to recover after a power cut, and they reinstalled on ZFS. **TODO:** try a ZFS install on these boxes.
4. Remove the USB key and reboot.

To check the install, run `opnsense-version`. `sysctl machdep.bootmethod` should return `BIOS`, which confirms a legacy boot.

### On a WatchGuard Firebox

The M370 and M570 show POST and Setup on their console port without a BIOS patch, so USB boot is a Setup change. I checked these menus on my M370.

1. Connect your console cable to the port marked with the IOIOI symbol.
2. Press **Del** or **Esc** during POST. Setup asks for a password, which is published in the [pfSense on Watchguard M370](https://forum.netgate.com/topic/140213/pfsense-on-watchguard-m370/138) thread.
3. On the **Boot** page, set **Enable USB Boot** to Enabled. It's Disabled on my M370, and a USB key won't boot until you change it. **Boot Override** on the **Save & Exit** page works too.
4. Install as in steps 3 and 4 above.

## First boot

1. Assign interfaces from the console with option 1. I use `igb0` for WAN and `igb1` for LAN. If you plan to fit a front module whose ports use the `igb` driver, such as the i350-based ISM802A, fit it before this step. Its ports take `igb0` onward and push the onboard ports up. A module that uses a different driver, such as the 10 GbE SFP+ IXM407A on `ixl`, doesn't change the `igb` numbering. See [section 3](03-pcie-and-nics.md).
2. Set the LAN address with option 2. A fresh install uses 192.168.1.1. The official [Initial Installation & Configuration](https://docs.opnsense.org/manual/install.html) guide covers the console menu, interface assignment and the setup wizard in detail.
3. Update to the latest version under **System > Firmware > Updates**, or from the console with option 12.

> **Note:** A full OPNsense reboot takes about 90 seconds, from link down to link up. I measured this with AdGuard Home, Suricata, NUT and the other plugins in my build loaded.

## Settings worth changing

| Where | Setting | Why |
|---|---|---|
| System > Settings > Miscellaneous > Thermal Sensors | **Intel Core** | Loads the `coretemp` driver, so `sysctl dev.cpu.0.temperature` works. Click Save once, even after a config restore. `/boot/loader.conf` won't show a coretemp line, and that's normal. Check with `kldstat \| grep coretemp` after a reboot. |
| Services > Network Time | Enable it, and set servers | The hardware clock is often wrong on used boxes. Check with `ntpq -p`. |
| System > Settings > General | Time zone | The box shows UTC until you set a time zone. |

## Next steps for the EG 6000 hardware

With OPNsense running, these pages get the rest of the box working:

| Page | What it does | Needs |
|---|---|---|
| [BIOS console redirection](04-bios-console-redirection.md) | Shows POST and BIOS Setup on the PMS port | An external flash programmer and the board out of the chassis, or a Windows PE USB stick with AMI's flash tool |
| [BIOS settings](05-bios-settings.md) | Turns on turbo, sets the clock to UTC, and fixes the boot order | BIOS console redirection |
| [Front LCD](07-lcd.md) | Shows system status on the front display, with the backlight kept on | The `os-lcdproc-sdeclcd` plugin and a 4-byte driver patch |
| [Status LED](08-status-led.md) | Turns the middle LED green or red with the WAN gateway state | WGXepc and a small boot script |
| [Fans](09-fans.md) | Explains the stock fan behavior and the two free fan positions | Nothing for the EG 6000 |
| [LAN bypass relays](10-lan-bypass.md) | Confirms the onboard bypass relays are off | Base-system commands only, read-only |
| [Intel X550-T2](11-x550.md) | Adds two 10 GbE ports in the vertical slot | A PCIe extension cable |
