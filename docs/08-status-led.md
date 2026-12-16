# 8. Status LED as a WAN indicator

The front panel has three LEDs: power at the top, system status in the middle and disk at the bottom. The middle LED serves here as an internet up/down light. It's solid green while the WAN gateway is up, and blinks red about once a second while it's down. On the Nomadix boxes, the EG 6000 and the AG 5900, WGXepc's red shows as amber, so the LED blinks amber there. The WatchGuard Fireboxes show a true red.

## Prerequisites

- **WGXepc**, from the [WGXepc repository](https://github.com/stephenw10/WGXepc). Tested with the prebuilt `WGXepc64` binary at commit `620d7d3`, installed as `/usr/local/sbin/WGXepc` with mode 755.
- **A WAN gateway monitored by OPNsense.** The script reads the gateway status that dpinger already tracks. The gateway here is named `WAN_DHCP`.

## How the LED is driven

The LED is wired to the Nuvoton NCT6776 Super I/O chip at port 0x2e: logical device 7, GPIO7 data register `0xE1`. Bits 2 and 3 set the colour.

| Colour | Register value |
|---|---|
| Green | `0xf7` |
| Red, amber on the Nomadix boxes | `0xfb` |
| Off | `0xf3` |

The LED has no hardware blink. WGXepc agrees: on an M370, `WGXepc -l green_flash` replies `Flashing is not available on the M370/470/570/670`, although its help lists flash modes for older Fireboxes. FreeBSD's `nctgpio` driver doesn't support the NCT6776, so there's no `/dev/gpioc0` to use instead.

The NCT6776 has its own LED blink logic, but it doesn't blink this LED. Tested on an M370: the chip's yellow-LED control register, LDN 0A CR F8, is read-only there, and no setting of the green-LED register, LDN 0A CR F7, made the LED blink, with or without the LED pins switched to their LED function in LDN 07 CR EC. Clearing bit 7 of F7 while bit 6 is set turns the LED off until F7 goes back to its BIOS value, `c0`. A script can still make the LED blink by switching it between a color and `off` in a loop, which is what `wanled.sh` below does.

WGXepc already controls this LED on the WatchGuard M370, M470 and M570, which use the same Lanner board. WGXepc recognises those Fireboxes when `smbios.system.product` is `NCB-4210WG`, so on the EG 6000 it refuses to run.

## How to run WGXepc on the EG 6000

This is how to set the LED by hand, and it's what the boot script below does for you. To have the LED follow the WAN, skip to [Show the WAN state at boot](#show-the-wan-state-at-boot).

Set the SMBIOS product name to the WatchGuard value, run WGXepc, then put the original name back. The change lasts only until the next reboot. On the EG 6000, the original name is literally `Default string`, because Nomadix never filled it in. `dmidecode -s system-product-name` shows it, since `dmidecode` reads the BIOS tables directly and the swap doesn't affect it.

```sh
ORIG=$(kenv smbios.system.product)
kenv smbios.system.product=NCB-4210WG
/usr/local/sbin/WGXepc -l green      # or red, or off
kenv smbios.system.product="$ORIG"
```

## Show the WAN state at boot

This is the task that makes the LED a WAN indicator.


`/root/wanled.sh` checks the WAN gateway status with `configctl` every 15 seconds. While the gateway is Online, it sets the LED to solid green. Otherwise it blinks the LED red at 1 Hz until the next check. That's amber on the EG 6000 and the AG 5900. On a WatchGuard Firebox and on the AG 5900 it runs WGXepc directly. On the EG 6000 it wraps each WGXepc call in the SMBIOS name swap above. It decides by the chipset: the swap runs only on a C236 board whose product name isn't already `NCB-4210WG`. The AG 5900 must not get the swap, because WGXepc would then send it the M370's LED values instead of the M400/M500 ones. Change `GW` if your gateway has another name.

```sh
#!/bin/sh
# wanled.sh: show the WAN gateway state on the front status LED.
# Solid green while the gateway is Online, blinking red (1 Hz) otherwise.
# Works where WGXepc knows the box: M370/470/570/670 and M400/500 Fireboxes,
# the AG 5900 (seen as an M400/500), and the EG 6000 through a SMBIOS name swap.
LED=/usr/local/sbin/WGXepc
GW=WAN_DHCP
CHECK=15          # seconds between gateway checks
LAST=""

# Swap the SMBIOS name only on a C236 board that WGXepc doesn't already know.
# The AG 5900's C226 board is an M400/500 to WGXepc, and the swap would make
# it use the M370 LED values there.
SWAP=no
case "$(pciconf -r pci0:0:31:0 0x0 2>/dev/null)" in
*a1[45]?8086*)
  [ "$(kenv -q smbios.system.product)" = "NCB-4210WG" ] || SWAP=yes
  ;;
esac

led() {
  if [ "$SWAP" = "no" ]; then
    $LED -l $1 >/dev/null
    return
  fi
  ORIG=$(kenv -q smbios.system.product)
  kenv smbios.system.product=NCB-4210WG >/dev/null
  $LED -l $1 >/dev/null
  kenv smbios.system.product="$ORIG" >/dev/null
}

gw_status() {
  configctl interface gateways status | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['$GW']['status_translated'])" 2>/dev/null
}

while true; do
  if [ "$(gw_status)" = "Online" ]; then
    if [ "$LAST" != "green" ]; then
      led green
      LAST=green
    fi
    sleep $CHECK
  else
    LAST=blink
    i=0
    while [ $i -lt $CHECK ]; do
      led red
      sleep 0.5
      led off
      sleep 0.5
      i=$((i + 1))
    done
  fi
done
```

The boot hook `/usr/local/etc/rc.syshook.d/start/99-wanled` starts the script, unless a copy is already running:

```sh
#!/bin/sh
pgrep -f wanled.sh > /dev/null || /root/wanled.sh &
```

Both files need mode 755.

**Stop `wanled.sh` before you run WGXepc by hand**, for example to test fan control with `WGXepc -f`. Both use the same Super I/O ports, and on the EG 6000 `wanled.sh` also swaps the SMBIOS product name, twice a second while the LED blinks, so the two can interfere. Run `pkill -f wanled.sh` to stop it, and `/usr/local/etc/rc.syshook.d/start/99-wanled` to start it again.
