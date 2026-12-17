# 9. Fans

## Used units: clean the fans and check for noisy ones

**Clean the fans before you rely on the box.** These units come out of service after years of running, and their fans are often dusty or worn. Blow them out with compressed air. Hold each fan's blades still while you do, so the air doesn't spin the fan past its rated speed.

**A high-pitched whine usually means a fan bearing is failing.** The whine has shown up on the AG 5900 and the M570 fans, but not the M370 or the EG 6000. It's likely down to the number of years of active use. Before complaining, find the noisy one by powering the box off, disconnect all but one fan, put the power back on and listen. Repeat for each fan to isolate and hopefully replace the worst ones.

## Replacement fans

**Off-the-shelf PC fans aren't a drop-in replacement.** These boxes use 5-pin fan headers, while typical PC fans use 3-pin or 4-pin connectors. A PC fan needs its wiring changed to match the pinout in [section 2](02-jumpers-and-headers.md): pin 1 GND, pin 2 +12 V, pin 3 tachometer, pin 5 PWM, with pin 4 unused. Also check that a replacement moves as much air as the original, since 1U fans spin much faster than typical case fans.

The stock fan found so far is the SUNON PSD1204PQBX-A, see its [datasheet](https://site.cwc-group.com/specifications/17122-psd1204pqbx-a.pdf).

The Delta FFB0412UHN-C has worked well as a replacement. Its [datasheet](https://pdf.datasheet.live/129932b4/deltaww.com/FFB0412UHN-C.pdf) rates it at 12 V, 0.65 A and 7.8 W, moving about 27.1 cubic feet per minute, or CFM, at 18,500 RPM. The fan's own label says 0.81 A, which might be its maximum current rather than its rated current, or this Dell variant might differ from the datasheet. It's a 40 mm fan, the same size as the stock fan. Compared with the SUNON, it moves 3.65 CFM more at 500 RPM less, it's 1.4 A-weighted decibels, or dBA, quieter, and it draws 1.2 W less. Fan control on the M370, M470 and M570 works well with it. It's easy to find as new old stock and as a used Dell workstation part. Like any PWM fan in these boxes, it needs its PWM wire moved from pin 4 to pin 5.

<a href="../images/fan-connector-delta-vs-lanner-labeled.jpg"><img src="../images/fan-connector-delta-vs-lanner-labeled.jpg" width="400" alt="Two fan connectors side by side. Top: the Delta 4-pin PWM plug with black, red, blue and yellow wires, labeled pin 4 PWM, move to 5; pin 3 tach; pin 2 +12 V; pin 1 GND. Bottom: the stock Lanner 5-pin plug with blue, empty, yellow, red and black positions, labeled pin 5 PWM, pin 4 unused, pin 3 tach, pin 2 +12 V, pin 1 GND."></a>

The Delta's 4-pin plug, top, next to the stock Lanner 5-pin plug, bottom. The wire colors don't match between the two, so go by pin position, not color. On this Delta, the black wire is PWM, and it moves from pin 4 to pin 5. The other three wires stay where they are, and the BIOS reads the fan's RPM. Click the photo for full size, or see the [unlabeled photo](../images/fan-connector-delta-vs-lanner.jpg).

## EG 6000

The EG 6000's two fans run at about 3,400–3,500 RPM under the BIOS's Smart Fan curve, and they're quiet out of the box. Nothing was changed, and the heat results in [section 1](01-hardware.md) use the stock fans.

### WGXepc fan control

This is optional. Use it to try a different fan floor. The change lasts until the next reboot, and to keep it, see [Keep a fan setting after a reboot](#keep-a-fan-setting-after-a-reboot).

`WGXepc -f` works on the EG 6000. WGXepc only recognises the board when its SMBIOS product name is the WatchGuard value. If you swap the name, set the fan speed first, then swap the name back. The EG 6000's own name is `Default string`.

> **`WGXepc -f <value>` writes to the fan controller.** To undo it, run `WGXepc -f 32`, or reboot.

Run these as root under `sh`:

1. If the status LED script is running, stop it, because it swaps the name too:
   `pkill -f wanled.sh`
2. Borrow the WatchGuard name:
   `kenv smbios.system.product=NCB-4210WG`
   Check: `/usr/local/sbin/WGXepc -f` prints "Found Firebox M370/470/570/670".
3. Read or set the fan floor with one of these commands:

   | Command | Result |
   |---|---|
   | `WGXepc -f` | Reads the fan settings without changing them. Stock: `Current fanspeed is 32, minimum fanspeed is 32`. |
   | `WGXepc -f 60` | Sets the curve's first temperature point to 30 °C, and the fan duty at that point to `60`. A read-back shows `Current fanspeed is 60, minimum fanspeed is 60`, and the fans get clearly louder. |
   | `WGXepc -f 20` | Lowers the floor. The fans turn very slowly but don't stop. Under a 3-minute load on all 8 threads, with turbo on and the lid fitted, the fans ramped up as the CPU warmed and the CPU peaked at 66 °C. |
   | `WGXepc -f 32` | Puts the stock value back. |

4. Put the product name back, and restart the status LED script:
   `kenv smbios.system.product="Default string"; /usr/local/etc/rc.syshook.d/start/99-wanled`
   The fan setting from step 3 stays in place until the next reboot. Only the name changes back, so the LED script can run again.

The values are hexadecimal duty cycles out of 0xff: `20` is about 12.5 %, `32` is about 20 %, and `60` is about 38 %. Only the floor changes. The BIOS fan curve still speeds the fans up as the CPU heats.

### Keep a fan setting after a reboot

**If you're happy with the stock `32`, skip this section.** The BIOS sets `32` at every boot.

To keep a different floor, add a boot hook. OPNsense runs the hooks in `/usr/local/etc/rc.syshook.d/start/` at every boot, in named order, so this one as number `97`, should finish its name swap before the LED hook, number `99`, starts.

Create `/usr/local/etc/rc.syshook.d/start/97-fanfloor` with mode 755:

```sh
#!/bin/sh
# Set the EG 6000's fan floor at boot. Change FLOOR to the hex value you want.
FLOOR=20
ORIG=$(kenv -q smbios.system.product)
kenv smbios.system.product=NCB-4210WG > /dev/null
# Only write if WGXepc sees the M370/470/570 board. WGXepc detects an M400/500, such as the AG 5900, before it checks the name, so those boxes skip this.
if /usr/local/sbin/WGXepc -f | grep -q "M370"; then
    /usr/local/sbin/WGXepc -f "$FLOOR" > /dev/null
fi
kenv smbios.system.product="$ORIG" > /dev/null
```

To check it, reboot, then run steps 1–3 above with `WGXepc -f`. The minimum should read your `FLOOR` value. To remove the setting, delete the file and reboot.

The EG 6000 keeps the stock value, because it's already quiet, so this exact hook hasn't run on it. The M570 uses the same approach, but its hook is a single line `/root/WGXepc -f 1e` because `WGXepc` recognizes the M570 without needing a name swap.

### Room for more fans

**The two fitted fans do all the CPU and RAM cooling.** A pair of air guides in the case routes air across the RAM and the CPU heatsink to the two middle fan positions.

The case has two more fan positions, one on each side of the middle pair, and the board has two free fan headers out of four. See [section 2](02-jumpers-and-headers.md) for the 5-pin pinout. A fan in an outer position sits outside the air guides, so it wouldn't cool the CPU or RAM. In theory, it could pull air from the front expansion bay and the area around the rear PCIe slot instead, which might help a hot add-in card such as the X550. This is untested.
