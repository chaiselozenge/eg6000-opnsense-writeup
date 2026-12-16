# 10. LAN bypass relays

The NCA-4210 has bypass relays on some pairs of onboard copper ports. An engaged relay connects two ports to each other electrically, so traffic passes through even while the box is off. That suits an inline appliance, but it would be a nasty surprise on a router. The EG 6000 BIOS has no bypass menu, so the state was read directly from the bypass controller.

**On the first EG 6000, bypass was disabled in every relay pair and every mode checked, so every network port works independently.** WAN and LAN can go on any ports.

The first EG 6000 has the relays fitted, and they look the same as the AG 5900's. The second EG 6000 has no bypass at all. Its relay footprints are empty and its bypass controller doesn't answer. So not every EG 6000 has bypass, and step 2 below tells you which kind you have.

You can also check by eye. The labeled [AG 5900 photo](12-ag5900.md) shows what fitted relays look like, next to the front ports. The [EG 6000 photo](01-hardware.md) shows the empty relay footprints on the second unit.

## Prerequisites

- **Root shell on OPNsense.** The commands use `kldload`, `smbmsg` and `sh`, which are all in the base system.
- **Nothing to install, and no reboot.** Reading the bypass state only reads values. Mapping the pairs to ports writes one setting and puts it back afterwards.

## Background

- A small microcontroller on the SMBus, the board's low-speed management bus, controls the relays. Lanner calls it "Gen3 bypass". The controller stores its own settings, separately from the BIOS.
- Jumper J9 only puts the controller into firmware-update mode. Leave it on 1-2.
- The protocol comes from Lanner's GPL `bpwd_tst` source code. There's a [mirror on GitHub](https://github.com/duffolonious/bpwd).
- Each query is an SMBus read-word operation. The low byte of the reply is the command with 0x80 added, and the high byte is the value.

These commands only read:

| Command | Meaning |
|---|---|
| `0x01`, `0x02` | Firmware major and minor version |
| `0x03` | Capabilities: supported bypass modes and watchdogs |
| `0x04`, `0x05`, `0x06` | Pairs that support System-Off, Just-On and Run-Time bypass |
| `0x10`, `0x11`, `0x12` | **System-Off, Just-On and Run-Time bypass settings**, one bit per pair |
| `0x20`, `0x30`, `0x40` | Watchdog 1, 2 and 3 status. 0 means stopped. |

> **Never send `0x0A` or `0x0B`.** They load factory defaults and save settings, so they change the controller.

## Read the bypass state

This is a read-only check that the relays are off. It writes nothing to the controller.

Run these three commands as root, one at a time.

1. Load the SMBus drivers:

   ```sh
   kldload ichsmb smb
   ```

   On the EG 6000, `ichsmb` was already loaded, so `kldload` reports that it's already loaded.

2. Find the controller on the bus:

   ```sh
   smbmsg -p
   ```

   If the list includes `0x6e`, that's the bypass controller, at 0x37 in 7-bit form. Go on to step 3.

   If `0x6e` is missing, the board most likely has no bypass fitted, and there's nothing more to check. The second EG 6000 lists only `0x10`, `0x88` and `0xe6`.

3. Read every status command in one pass:

   ```sh
   sh -c 'for c in 0x01 0x02 0x03 0x04 0x05 0x06 0x10 0x11 0x12 0x20 0x30 0x40; do printf "%s: " $c; smbmsg -s 0x6e -c $c -i 2 -w; done'
   ```

   It prints one line per command. Compare the values with the Reply column in the results below. The `sh -c` wrapper is needed because root's default shell on OPNsense is csh.

## EG 6000 results

These are from the first EG 6000.

| Command | Reply | Meaning |
|---|---|---|
| `0x01`, `0x02` | `0x0181`, `0x0682` | Firmware 1.6 |
| `0x03` | `0x3f83` | All three bypass modes and all three watchdogs are supported. |
| `0x04`–`0x06` | `0x0f84`, `0x0f85`, `0x0f86` | 4 pairs support each mode. |
| `0x10`, `0x11`, `0x12` | `0x0090`, `0x0091`, `0x0092` | **Bypass is disabled on all pairs, in every mode.** |
| `0x20`, `0x30`, `0x40` | `0x00a0`, `0x00b0`, `0x00c0` | All watchdogs are stopped. |

The relays never connect ports, whether the box is off, booting or running. Which physical ports make up pairs 1–4 wasn't worked out, because it doesn't matter with bypass off.

The AG 5900 gave exactly the same replies, so bypass is off on all its pairs too.

## AG 5900 pair map

| Pair | Mask | Ports |
|---|---|---|
| 1 | `0x01` | WAN + ETH1, `igb0` + `igb1` |
| 2 | `0x02` | ETH2 + ETH3, `igb2` + `igb3` |
| 3 | `0x04` | ETH4 + ETH5, `igb4` + `igb5` |
| 4 | `0x08` | None. The write doesn't stick: `0x08` reads back as `0x00`, and `0x0f` as `0x07`. |

The controller reports 4 pairs, but only 3 can be set, so the board likely has no relay for pair 4. Each pair was seen to disconnect its two ports. No EG 6000 has been mapped. The first one has the same controller and relays that look the same, so it might use the same layout, but its ports are numbered differently, and it's in use as the main router. The second one has no relays to map.

For example, with pair 3 (ETH4 + ETH5) engaged, traffic passes straight through the relay. So a PC on ETH4 ignores the 5900 and is connected to whatever's on ETH5.

## How to map the pairs to ports

You don't need this to use the box. It's how the [AG 5900 pair map](#ag-5900-pair-map) above was found, and you can use it to map another unit, such as an EG 6000.

The pairs were mapped on the AG 5900, not on the EG 6000, because mapping needs a write to the controller and the 5900 is great for testing. The script below only writes the Run-Time bypass setting, command `0x12`, which is the same write Lanner's own example uses. It never sends the save command `0x0B`, and the script sets `0x12` back to 0 when it ends, even on Ctrl+C.

> **Warning:** Plug in only one Ethernet cable, never the WAN cable, and run the test from the serial console.
>
> An engaged pair wires its two ports straight together and cuts them off from the box:
>
> - Two cables to the same switch make a network loop.
> - The WAN cable and a LAN cable connect your ISP directly to that LAN device, past the firewall.
> - An SSH session drops as soon as its port's pair engages.

1. Start `sh`, because root's csh can't take this here-document:

   ```sh
   sh
   ```

2. Create the script. Over a serial console, paste it in a few short chunks and press Enter after each one:

   ```sh
   cat > /root/bpmap.sh << 'EOF'
   #!/bin/sh
   B="smbmsg -s 0x6e -c 0x12"
   trap '$B -o 1 0x00' EXIT HUP INT TERM
   for i in 0 1 2 3 4 5; do ifconfig igb$i up; done
   st() {
    for i in 0 1 2 3 4 5; do
     printf "igb$i:%s " $(ifconfig igb$i | awk '/status:/{print $2}')
    done; echo
   }
   for m in 0x00 0x01 0x02 0x04 0x08 0x0f; do
    $B -o 1 $m; sleep 6
    printf "RT %s  " $($B -i 2 -w); st
   done
   EOF
   ```

   `wc -l /root/bpmap.sh` should print 13.

3. Plug the cable into one port and run the script:

   ```sh
   sh /root/bpmap.sh
   ```

   Each line shows the engaged pair mask and the link state of every `igb` port. 
   
   The relays click as they switch!
   
   When a pair is engaged, its relays disconnect both of its ports from their NICs, so the cabled port drops to `no` on that pair's line. Move the cable to the next port and run it again.

4. Check that all three settings are back to 0:

   ```sh
   sh -c 'for c in 0x10 0x11 0x12; do printf "%s: " $c; smbmsg -s 0x6e -c $c -i 2 -w; done'
   ```

   Expect `0x0090`, `0x0091` and `0x0092`.
