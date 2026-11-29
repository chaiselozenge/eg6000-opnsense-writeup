# 7. Front LCD

The front display is a Lanner 20x2 character LCD on the board's parallel port, at address 0x378 and IRQ 5. The EG 6000's panel has no buttons. Lanner's own `plcm_drv` driver is Linux-only, but LCDproc's `sdeclcd` driver works.

## Prerequisites

- **Parallel Port Enabled in the BIOS**, at 378/IRQ5. It's on by default.
- **OPNsense plugin `os-lcdproc-sdeclcd`.** I tested version 1.1_1, with lcdproc 0.5.9_1, on FreeBSD 15.1.

To check that the port exists, run `dmesg | grep ppc`. It should show `ppc0` at 0x378, IRQ 5.

## Set up the driver

The `sdeclcd` was written for the WatchGuard Fireboxes, which use Lanner boards. It hard-codes this panel's wiring: parallel port 0x378, 20x2 characters, RS on SELECT, E on LINEFEED, and the backlight on STROBE.

1. Install **os-lcdproc-sdeclcd** under **System > Firmware > Plugins**.
2. Reboot, or run `/usr/local/etc/rc.syshook.d/start/50-lcdproc-sdeclcd` to start it now. The same hook starts it at every boot.

Text should appear on the panel with no further setup. The server's configuration is in `/usr/local/etc/LCDd-sdeclcd.conf`.

If `sdeclcd` shows nothing on another Lanner box, try LCDproc's `hd44780` driver with `ConnectionType=lcm162` and `Port=0x378`. It uses the same wiring, but it can't control the backlight.

## Optional: remove the backlight timeout

This step is optional. The LCD works without it. Skip it if a dark backlight 30 seconds after boot is fine for you.

**The backlight goes dark 30 seconds after LCDd starts, and stays dark.** `sdeclcd` has a hard-coded 30-second timeout, `SDEC_BKLT_DFT=30`, which only a keypress resets. The EG 6000 panel has no buttons, so it never comes back on.

The fix is a 4-byte patch to the driver. It changes the timeout from `0x1e`, which is 30, to `0xffffffff`.

1. Check that your driver matches the build this patch was made for. The patch fits the OPNsense lcdproc 0.5.9 package built for FreeBSD 15.1, at offset 5811 (`0x16B3`).
   ```sh
   dd if=/usr/local/lib/lcdproc/sdeclcd.so bs=1 skip=5811 count=4 2>/dev/null | od -An -tx1
   ```
   The output must be `1e 00 00 00`. If it isn't, stop. The patch would corrupt a different build.
2. Back up the driver, then patch it:

   > **Warning:** The second command overwrites the driver in place. Run the backup command first.

   ```sh
   cp /usr/local/lib/lcdproc/sdeclcd.so /root/sdeclcd.so.orig
   printf '\377\377\377\377' | dd of=/usr/local/lib/lcdproc/sdeclcd.so bs=1 seek=5811 conv=notrunc
   ```
3. Reboot, and confirm the backlight stays on after 30 seconds.

The patched lcdproc 0.5.9 file's SHA-256 is `5b00f63d012742b59fbb73b24de89cc25adc6216bb37089e3b6a2a315a1c3212`.

**Redo the patch after any lcdproc update.** Run the byte check in step 1 first every time.

## Optional: wake the backlight using the front reset switch

This step is optional. It turns the front reset switch into a "light the panel for 30 seconds" button, with the stock LCD driver. I tested it on both the EG 6000 and the AG 5900, and it works on either box.

* Each button press restarts LCDd. The panel shows the goodbye and welcome text for a split second, and then the screen cycle starts over from the first screen.
* You'll only see what's displayed with a backlight for 30 seconds after a button press. Keep the total number of screens `WaitTime` under about 25 seconds. See [Fit the screens into 30 seconds](#fit-the-screens-into-30-seconds).

> **Note:** Don't remove the backlight timeout if you use this. With that patch, the light never goes out, so there is nothing to wake.

Prerequisites:

- The reset jumper on software reset. That is J6 on 2-3 on the EG 6000, which is the default, and J3 on 2-3 on the AG 5900. See [section 2](02-jumpers-and-headers.md) and [section 12](12-ag5900.md#reset-switch).
- The `os-lcdproc-sdeclcd` working, with the stock `sdeclcd` driver and its 30-second timeout.
- A small helper that reads the switch's pin. Each one exits with 0 when the pin is low, which means pressed, 1 when it is high, and 2 on an error. FreeBSD has no command that reads these registers, so they have to be compiled programs. The sources and a build script are in [eg6000-opnsense](https://github.com/chaiselozenge/eg6000-opnsense).
  - EG 6000: `/root/sptbtn 0xae 95` reads pad GPP_G10 through `/dev/mem`.
  - AG 5900: `/root/rstbtn` reads GPIO 17 through an I/O port. It takes the GPIO base address and the pin number.
- A root shell. Root's shell is csh, so run `sh` first.

| Box | Chipset | Switch pin | Level |
|---|---|---|---|
| EG 6000 | C236, Sunrise Point | GPP_G10. GPIO community `0xAE`, pad 95 counting from GPP_C0. | 1 at rest, 0 while pressed |
| WatchGuard M370 | C236, Sunrise Point | The same pin as the EG 6000. The M370 has no LCD, but `sptbtn` reads its switch. | 1 at rest, 0 while pressed |
| AG 5900 | C226, Lynx Point | GPIO 17, bit 17 of the register at the GPIO base plus `0x0C` | 1 at rest, 0 while pressed |

The script picks the pin from the chipset's PCI ID, so one disk works in both boxes. On any other chipset it logs a line and exits.

The stock driver lights the panel for 30 seconds after LCDd starts. Its own wake-up only listens to keypad lines on the parallel port, and the switch isn't wired there. So the script restarts LCDd on each press. It waits for the old LCDd to exit before it starts the new one. The plugin's start hook doesn't wait, and a quick restart can leave the panel frozen on the goodbye text with the light on.

`pciconf` ends its output with a space. The script allows for that, but keep it in mind if you change the checks.

1. Save the script as `/root/lcdbutton.sh`:

   ```sh
   #!/bin/sh
   # lcdbutton.sh: use the front reset switch to control the LCD backlight.
   # Needs the reset jumper on software reset.
   #
   # MODE=wake   The default. Each press restarts LCDd and lcdproc through the
   #             plugin's own start hook. The stock sdeclcd driver lights the
   #             backlight for 30 seconds after LCDd starts, so a press lights
   #             the panel for 30 seconds. No driver or config changes.
   # MODE=toggle Each press flips Backlight=on/off in LCDd-sdeclcd.conf, then
   #             restarts LCDd. Only useful with the always-on driver patch.
   #             The setting survives reboots.
   #
   # AG 5900, Lynx Point PCH: switch is GPIO 17, active low, read by /root/rstbtn.
   # EG 6000, Sunrise Point PCH: switch is GPP_G10, community 0xAE pad 95,
   # active low, read by /root/sptbtn.

   CONF=/usr/local/etc/LCDd-sdeclcd.conf
   HOOK=/usr/local/etc/rc.syshook.d/start/50-lcdproc-sdeclcd
   POLL=0.2
   MODE=wake

   ID=$(pciconf -r pci0:0:31:0 0x0 2>/dev/null)
   case "$ID" in
   *8c[0-5]?8086*)
   	BASE=0x$(pciconf -r pci0:0:31:0 0x48 | tr -d " ")
   	READER="/root/rstbtn $BASE 17"
   	;;
   *a1[45]?8086*)
   	READER="/root/sptbtn 0xae 95"
   	;;
   *)
   	logger -t lcdbutton "no known reset switch pin for PCH $ID, exiting"
   	exit 0
   	;;
   esac

   pressed() {
   	$READER
   }

   $READER
   if [ $? -eq 2 ]; then
   	logger -t lcdbutton "cannot read the switch with: $READER, exiting"
   	exit 1
   fi
   if [ ! -f "$CONF" ] || [ ! -x "$HOOK" ]; then
   	logger -t lcdbutton "lcdproc-sdeclcd plugin files missing, exiting"
   	exit 1
   fi
   logger -t lcdbutton "watching the switch with: $READER, mode $MODE"

   # Stop LCDd and lcdproc, wait for LCDd to exit, then start both through the
   # plugin hook. Without the wait, the new LCDd starts while the old one still
   # holds its port and the parallel port, fails, and the panel freezes on the
   # goodbye text.
   restart_lcd() {
   	killall lcdproc >/dev/null 2>&1
   	killall LCDd >/dev/null 2>&1
   	n=0
   	while pgrep -x LCDd >/dev/null && [ "$n" -lt 50 ]; do
   		sleep 0.1
   		n=$((n + 1))
   	done
   	sleep 1
   	"$HOOK"
   }

   wake() {
   	logger -t lcdbutton "backlight wake"
   	restart_lcd
   }

   toggle() {
   	if grep -q '^Backlight=off' "$CONF"; then
   		new=on
   	else
   		new=off
   	fi
   	sed -i '' -e "s/^Backlight=.*/Backlight=$new/" "$CONF"
   	logger -t lcdbutton "backlight $new"
   	restart_lcd
   }

   was=1
   while :; do
   	if pressed; then
   		if [ "$was" -eq 1 ]; then
   			if [ "$MODE" = toggle ]; then
   				toggle
   			else
   				wake
   			fi
   		fi
   		was=0
   	else
   		was=1
   	fi
   	sleep "$POLL"
   done
   ```

2. Make it executable, and test it in the foreground:
   ```sh
   chmod +x /root/lcdbutton.sh
   ```
   ```sh
   sh /root/lcdbutton.sh
   ```
   Press the reset switch once. The panel should restart lit, and go dark 30 seconds later. Press Ctrl+C to stop the test.

3. Save the boot hook as `/usr/local/etc/rc.syshook.d/start/97-lcdbutton`, and make it executable:

   ```sh
   #!/bin/sh
   pgrep -f lcdbutton.sh > /dev/null || daemon -f /root/lcdbutton.sh
   ```
   ```sh
   chmod +x /usr/local/etc/rc.syshook.d/start/97-lcdbutton
   ```

4. Start it now, and check that it runs:
   ```sh
   /usr/local/etc/rc.syshook.d/start/97-lcdbutton
   ```
   ```sh
   pgrep -f lcdbutton.sh
   ```
   This should print a process number. Presses are logged in `/var/log/system/latest.log` under `lcdbutton`.

> **Note:** If you keep the always-on patch, set `MODE=toggle` in the script instead. Each press then flips `Backlight=` between `on` and `off` in `LCDd-sdeclcd.conf` and restarts LCDd, and the setting survives reboots.

### Fit the screens into 30 seconds

LCDd shows each screen for `WaitTime` seconds, set in `/usr/local/etc/LCDd-sdeclcd.conf`. The plugin sets it to 5. The welcome text takes the first couple seconds after a press, so about 25 seconds are left for screens.

- With `WaitTime=5`, that is about 5 screens. My 4 screens, I M U G, fit.
- `ServerScreen=on`, the plugin's default, adds LCDd's own status screen to the cycle, which takes one of those slots. `ServerScreen=off` frees it.
- Put the screen you care about most first, because every press starts the cycle from the top.

## Choose screens

The lcdproc client picks screens by letter: C P G M S L D I U T K N O A B. I use **I M U G**.

**Once `/usr/local/etc/lcdproc.conf` exists, the screens you choose are added to the client's defaults instead of replacing them.** The defaults are CPU, Memory, Load, TimeDate and About. To turn off the ones you don't want, add sections like these to `lcdproc.conf`:

```ini
[CPU]
Active=false

[Load]
Active=false

[TimeDate]
Active=false

[About]
Active=false
```

To show a network interface under a name of your choice on the "I" screen, add an `[Iface]` section to the same `/usr/local/etc/lcdproc.conf`. This is the lcdproc client's file, not the LCDd server's `LCDd-sdeclcd.conf`:

```ini
[Iface]
Interface0=igb0
Alias0=WAN
```
