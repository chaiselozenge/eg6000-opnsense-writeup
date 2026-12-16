# 4. BIOS console redirection: patching the BIOS settings

Nomadix ships the EG 6000 with BIOS console redirection turned off. The front RJ45 port labeled "PMS" is wired to COM1, so it shows OPNsense boot during installation and while running, but never POST or BIOS Setup. It's reported there's no onboard video without Lanner's optional OPMA card, so the BIOS is unreachable.

To regain access, you can change the stored "Console Redirection" setting from off to on. This was tested first on an expendable [Nomadix AG 5900](12-ag5900.md#bios-console-redirection-patch), then the same procedure was done on the EG 6000. Both boards now show POST and Aptio Setup on the RJ45 console at 115200 8N1.

There are two ways to change the setting:

| Route | What it needs | Tested on |
|---|---|---|
| [External programmer](#programmer-route-patch-the-setting) | A Raspberry Pi Pico, a test clip, and access to the chip under the motherboard or using the `SPIROM1` header. A bad write can always be undone. | The AG 5900 and an EG 6000 |
| [AMI's flash tool from Windows PE](#alternative-amis-flash-tool-from-windows-pe) | A Windows PC and a USB stick. The board stays in the chassis. Without a programmer, a bad write might not be recoverable. | EG 6000 |

The programmer route is recommended, as it's cheap insurance for a full recovery.

## Prerequisites

> **Warning:** A wrong write can leave the board unable to start. Keep a copy of the original dump. With that dump and the programmer, you can always write the original back.

- **Programmer, about $25:**
  - A Raspberry Pi Pico (RP2040) with headers. The Pico runs at 3.3 V. The common CH341A programmer drives about 5 V on its data lines, which can damage a 3.3 V chip.
  - A SOIC-8 test clip with a DIP-8 adapter board. You only need it to connect to the chip itself, which is under the board. The `SPIROM1` header on top of the board needs only the jumper wires.
  - 6 female-to-female Dupont jumper wires.
- **Pico firmware:** [pico-serprog](https://github.com/stacksmashing/pico-serprog). Commit `7f4c4b7` was built from source, because the project publishes no release binary.
- **A host computer for flashrom.** This used another OPNsense box running FreeBSD 15.1 with flashrom 1.6.0.
- **Analysis tools:** [UEFIExtract](https://github.com/LongSoft/UEFITool) and [IFRExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS), both built from source.

## What didn't work

These approaches were tried first and didn't work, so you can skip them:

| Approach | Result |
|---|---|
| Clear CMOS with J4 | Nomadix's defaults also have redirection off. |
| UEFI Shell from USB | The firmware won't boot UEFI from USB. Legacy USB boot works, and both FreeDOS and Windows PE ran blind. |
| AMI SCE and SCEWIN from Windows PE | Intel's and SECO's AMISCE builds are locked to their own boards. MSI's SCEWIN 5.05 runs, then stops with `ERROR:4 - Retrieving HII Database / BIOS not compatible`. Nomadix's BIOS doesn't expose its Setup database to AMI's tools. |
| A 2014 AFUWIN from Windows PE | Fails silently. Use the current 5.x AFUWINx64 described below. |
| AFUDOS 5.07.01 on FreeDOS | Stops with `46 - Error: Problem getting flash information`. |
| IPMI and VGA card in the OPMA slot | Untested. Confirmation that this works is welcome. |

## Wiring: Pico to the flash chip

| Pico pin | Signal | Flash chip pin |
|---|---|---|
| 2, GP1 | CS | 1 |
| 3, GND | GND | 4 |
| 4, GP2 | CLK | 6 |
| 5, GP3 | DI / MOSI | 5 |
| 6, GP4 | DO / MISO | 2 |
| 36, 3V3 OUT | VCC | 8 |

Leave chip pins 3 and 7, WP and HOLD, unconnected. The board's own pull-up resistors hold them high in-circuit.

To find the Pico's pins, hold it component side up with the USB connector at the top. Pins 1–20 run down the left side, and pins 21–40 run up the right side.

### SPIROM1 header

The 2x5 `SPIROM1` header on top of the board is Lanner's factory programming port. It reaches the flash chip without a clip and without taking the board out. The EG 6000, AG 5900, M370 and M570 all have it. The pinout comes from Lanner's FW-8759 manual, which uses the same header, and matches the EG 6000, AG 5900 and M370, the three boxes read through it.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | Not connected | 2 | Not connected |
| 3 | CS | 4 | 3.3 V |
| 5 | MISO | 6 | HOLD, leave unconnected |
| 7 | Not connected | 8 | CLK |
| 9 | GND | 10 | MOSI |

| Pico pin | Signal | `SPIROM1` pin |
|---|---|---|
| 2, GP1 | CS | 3 |
| 3, GND | GND | 9 |
| 4, GP2 | CLK | 8 |
| 5, GP3 | MOSI | 10 |
| 6, GP4 | MISO | 5 |
| 36, 3V3 OUT | VCC | 4 |

**Orientation:** the silkscreen marks pin 2 and pin 10 at the ends of one row, and pin 9 at the end of the other. The header doesn't face the same way on every board:

| Box | Seen from the front of the case |
|---|---|
| EG 6000 | Pins 9 and 10 on the right |
| M370 | Pins 9 and 10 on the right |
| M570 | Pins 9 and 10 on the right |
| AG 5900 | Pins 9 and 10 on the **left** |

<a href="../images/m570-spirom1-header.jpg"><img src="../images/m570-spirom1-header.jpg" width="400" alt="The 2x5 SPIROM1 header on the M570, next to the CMOS battery. The silkscreen marks pin 2 at the top left, pin 10 at the top right and pin 9 at the bottom right."></a>

*The M570's `SPIROM1` header, with pins 9 and 10 on the right, as on the EG 6000 and M370. Even pins are on the top row, odd pins on the bottom.*

Optionally, confirm the orientation with a multimeter in continuity mode before wiring. Pin 9 should beep to a screw hole, and pin 4 shouldn't.

<a href="../images/pico-spirom1-wiring.jpg"><img src="../images/pico-spirom1-wiring.jpg" width="800" alt="Wiring diagram. Left: the underside of a Raspberry Pi Pico with the USB port at the top, with pins 2 (GP1, CS, orange), 3 (GND, black), 4 (GP2, CLK, yellow), 5 (GP3, MOSI, blue) and 6 (GP4, MISO, green) marked on the right-hand row and pin 36 (3V3 OUT, red) on the left-hand row. Right: the SPIROM1 header as seen from the front of an EG 6000, M370 or M570, with pins 9 and 10 on the right; pin 3 CS, 4 3.3 V, 5 MISO, 8 CLK, 9 GND and 10 MOSI in the matching colors, and pins 1, 2, 6 and 7 left unconnected."></a>

*Pico to `SPIROM1` wiring. The photo shows the Pico's underside, where the pin names are printed, with the USB port at the top. Each color matches a wire: red 3.3 V, black GND, orange CS, yellow CLK, blue MOSI (Pico out) and green MISO (Pico in). The header is drawn as on the EG 6000, M370 and M570. On the AG 5900, the same pin numbers apply, but pins 9 and 10 are on the left.*

On the EG 6000, AG 5900 and M370, the Pico's 3V3 pin powered the chip with the CMOS battery out, at `spispeed=4M`. If flashrom finds no chip, try `spispeed=1M` first.

## Programmer route: patch the setting

This is the recommended route. It reads the chip, patches the setting in the copy, and writes it back, and the original read is your undo.

1. Load the firmware onto the Pico. Hold BOOTSEL while you plug the Pico into USB, then copy `pico_serprog.uf2` to the `RPI-RP2` drive that appears.
2. Disconnect all power from the target board: pull the power cord and remove the CMOS battery. The Pico powers the chip through VCC.
3. Connect the Pico to the chip. On the EG 6000, the simplest way is the `SPIROM1` header on top of the board, using the [header wiring](#spirom1-header). The other way is a clip on the chip under the motherboard, which means taking the board out. Then plug the Pico into the other host. On FreeBSD, the Pico appears as `/dev/cuaU0`. Install flashrom with `pkg install -y flashrom`.
4. Identify the chip:
   ```sh
   flashrom -p serprog:dev=/dev/cuaU0:115200,spispeed=4M
   ```
   You can ignore the many "requested mapping … is incompatible" lines. flashrom prints them while it skips chips larger than 16 MB.
5. Read the chip twice, and compare the two reads:
   ```sh
   flashrom -p serprog:dev=/dev/cuaU0:115200,spispeed=4M -c "W25Q128.V" -r read1.bin
   flashrom -p serprog:dev=/dev/cuaU0:115200,spispeed=4M -c "W25Q128.V" -r read2.bin
   sha256 read1.bin read2.bin
   ```
   The two hashes must match before proceeding. Bytes `0x10`–`0x13` must be `5a a5 f0 0f`, which is the Intel flash descriptor signature. Store `read1.bin` somewhere safe. It's your undo/uh-oh/fubar image.
6. Find the setting: Use UEFIExtract to map the image and its NVRAM stores. NVRAM is where the BIOS keeps Setup values. Then run IFRExtractor-RS on the Setup module to dump the menu definitions, which give each option's variable and offset. Look for the **Console Redirection** checkbox in the `Setup` variable, GUID `EC87D643-EBA4-4BB5-A1E5-3F3E36B20DA9`.
7. Patch that byte from `00` to `01`, in the live Setup entry and in every StdDefaults Setup copy. To find the live entry, follow the chain of NVRAM entries to the one whose "next" pointer is `0xFFFFFF`. Run UEFIExtract again to confirm the structure hasn't changed.
8. Write the patched image:

   > **Warning:** This step overwrites the BIOS. Make sure you have a verified original dump **before** you run it.

   ```sh
   flashrom -p serprog:dev=/dev/cuaU0:115200,spispeed=4M -c "W25Q128.V" -w patched.bin
   ```
   flashrom rewrites only the blocks that changed, then verifies the whole chip.
9. Refit the CMOS battery, power on, and watch the PMS port at 115200 8N1. POST should appear.

To undo the patch, write the original dump back in the same way.

> **Don't press F3 or choose Restore Defaults in Setup after patching.** Both are likely to load Nomadix's defaults, which would turn redirection off again. The EG 6000's BIOS has no "Save as User Defaults" option.

## Alternative: AMI's flash tool from Windows PE

This route changes the same setting without a programmer and without taking the board out. A Windows PE USB stick boots the box, runs AMI's AFU tool from a script, and powers off. There's no display during any of this, so the stick writes a log that you read on the PC afterwards. The first boot saves a copy of the BIOS. You patch the copy on the PC, and a second boot writes back only the settings area. Use at your own risk. There's no warranty support here. Buy the programmer and cables, stick them in a drawer, and then try this option. 

> **Warning:** This route is tested on one unit, an EG 6000 that was bone stock, with console access locked. Without a programmer, a write that goes wrong might leave the board unable to start. Keep the programmer route in mind as your recovery plan before you start.

> **Warning:** Only ever write back your own unit's patched dump. Never use AFU's `/X` option, which skips the ROM ID check, and never use another unit's dump or another vendor's BIOS file. That includes the modded WatchGuard BIOS and its USB BIOS flasher from the [pfSense on Watchguard M370](https://forum.netgate.com/topic/140213/pfsense-on-watchguard-m370) thread. They're built for the WatchGuard boards, not the Nomadix ones.

### Prerequisites

- **A Windows PC** with the Windows ADK and its Windows PE add-on installed. Run every PC step in the **Deployment and Imaging Tools Environment** window, opened with **Run as administrator**. The `edit` command used below comes with recent Windows builds. A tool like Claude managed this task nicely.
- **AMI's AFU for Windows, version 5.x:** Tested with `AFUWINx64.exe` 5.17.01.0160 with its driver `amigendrv64.sys`, from AMI's `Aptio_V_AMI_Firmware_Update_Utility.zip`, in the `afu\afuwin\64\AfuWin64.zip` archive inside it. Older AFU builds fail on this BIOS. See [What didn't work](#what-didnt-work).
- **A USB stick of 1 to 32 GB** that you're willing to erase. Several of the sticks tried silently corrupted large files, so the steps below add a check for the copy.
- **No bootable disk in the box while the stick runs.** Take any bootable media out for both boots. The EG 6000 tries SATA and mSATA before USB, and you can't pick a boot device without console redirection.
- **Analysis tools** to find the setting in the dump: [UEFIExtract](https://github.com/LongSoft/UEFITool), as in the programmer route. Also [IFRExtractor-RS](https://github.com/LongSoft/IFRExtractor-RS).
- **A hex editor** to change bytes in the dump, such as [HxD](https://mh-nexus.de/en/hxd/).

### Build the stick

1. Create the Windows PE working folder:
   ```
   copype amd64 C:\WinPE_amd64
   ```
   Check that the image exists:
   ```
   dir C:\WinPE_amd64\media\sources\boot.wim
   ```
2. Mount the image so you can change its startup script:
   ```
   dism /Mount-Image /ImageFile:C:\WinPE_amd64\media\sources\boot.wim /Index:1 /MountDir:C:\WinPE_amd64\mount
   ```
3. Open the startup script:
   ```
   edit C:\WinPE_amd64\mount\Windows\System32\startnet.cmd
   ```
   Replace its contents with this block, then save with Ctrl+S and quit with Ctrl+Q. The script finds `run.cmd` on the stick, runs it, logs its output to `peran.txt`, and shuts down:
   ```
   wpeinit
   for %%d in (C D E F G H I J K L) do if exist %%d:\run.cmd set USB=%%d:
   %USB%
   cd \
   call run.cmd > peran.txt 2>&1
   wpeutil shutdown
   ```
   Check the result:
   ```
   type C:\WinPE_amd64\mount\Windows\System32\startnet.cmd
   ```
4. Save the change and unmount the image:
   ```
   dism /Unmount-Image /MountDir:C:\WinPE_amd64\mount /Commit
   ```
   Check that it reports no mounted images. Building the stick while the image is still mounted can produce a stick that doesn't boot.
   ```
   dism /Get-MountedWimInfo
   ```
5. Set the stick's drive letter. Change `E:` to your stick's letter:
   ```
   set USB=E:
   ```
6. Build the stick:

   > **Warning:** This erases the drive at `%USB%`. Check the letter in File Explorer first.

   ```
   MakeWinPEMedia /UFD C:\WinPE_amd64 %USB%
   ```
7. Copy AFU and its driver to the stick. Change the source folder to wherever you extracted `AfuWin64.zip`:
   ```
   mkdir %USB%\afu
   ```
   ```
   copy C:\afu\AfuWin64\AFUWINx64.exe %USB%\afu\
   ```
   ```
   copy C:\afu\AfuWin64\amigendrv64.sys %USB%\afu\
   ```
8. Check the copy. Unplug the stick and plug it back in first, so Windows reads the stick and not its cache. If the drive letter changed, run step 5 again. Expect `FC: no differences encountered`:
   ```
   fc /b C:\WinPE_amd64\media\sources\boot.wim %USB%\sources\boot.wim
   ```
   Any differences mean a bad stick or USB port. Don't use that stick. Really.

### Dump the BIOS

1. Create the dump script:
   ```
   edit %USB%\run.cmd
   ```
   Paste this block, then save and quit:
   ```
   cd \afu
   AFUWINx64.exe \eg.rom /O
   echo exit=%errorlevel%
   dir \eg.rom
   ```
2. On the EG 6000: power off, disconnect any bootable media, plug in the stick, and power on. Wait for the box to power itself off, which will take about 5 minutes. If it doesn't power off after 10 minutes, shut down the 6000 and check the key log for errors on your PC. 
3. Back on the PC, check the log. Expect `exit=0`, and `eg.rom` at 6,291,456 bytes:
    ```
    findstr /i "exit= eg.rom error" %USB%\peran.txt
    ```
4. Copy `eg.rom` off the stick to somewhere safe. It's your undo image. It holds your unit's serial numbers, so keep it private.

### Patch the dump

The goal is to change one byte, the **Console Redirection** setting, from `00` to `01` in every copy of the BIOS settings that the dump holds. The dump holds 3 or 4 copies. Everything else stays as it is.

Steps 2 to 4, finding the setting and its copies, are the fiddly part. A tool like Claude managed this task nicely.

1. Make a working copy. Copy `eg.rom` to `eg-console.rom` in the same folder, and make every change in `eg-console.rom` only. `eg.rom` stays untouched as your undo image.
2. Find the setting's position inside the settings. On the EG 6000 BIOS, ROM ID `NCA-4210B-NM1 Ver.BG0`, it's `0x1080`. For any other BIOS build, find it with IFRExtractor-RS, as in step 6 of the [programmer route](#programmer-route-patch-the-setting).
3. Find each copy of the settings in `eg-console.rom`. Run UEFIExtract on the file and look for the NVRAM entries named `Setup`:
    - **StdDefaults copies:** one in each NVRAM store, the main and the spare.
    - **Live copy:** the one Setup reads and saves. Follow the chain of `Setup` entries in the main store to the last one, whose "next" pointer is `0xFFFFFF`.
4. Open `eg-console.rom` in the hex editor. For each copy, go to the start of that entry's data plus `0x1080`. The byte there should read `00`. Change it to `01`. If it already reads `01`, leave it.
5. Save the file.
6. Confirm that only the bytes you meant to change differ. Run this from the folder that holds both files:
    ```
    fc /b eg.rom eg-console.rom
    ```
    Expect one line per byte you changed, each showing its offset, then `00 01`. Any other line means a stray edit. Start again from step 1.
7. Copy `eg-console.rom` to the root of the stick.

For reference, these were the offsets in `eg.rom` on the EG 6000 tested:

| Offset in `eg.rom` | Entry | Changed |
|---|---|---|
| `0x1138` | Main store, StdDefaults Setup | Yes |
| `0x14A50` | Main store, live Setup, at the end of an 11-entry chain | Yes |
| `0x21138` | Spare store, StdDefaults Setup | Yes |
| `0x3FC9E` | Spare store, Setup | No, it already read `01` |

> **Warning:** Find your own live Setup offset. Don't copy it from this table or from the programmer route's table. Each unit has its own history of saved settings, so the live entry sits somewhere different on every box. On the units tested, the StdDefaults offsets matched and the live entry didn't.

> **Note:** The rest of this section is background, and you don't need it to patch the dump.
>
> - AFU saves only the 6 MB BIOS region, not the whole 16 MB chip. To turn a chip offset from [EG 6000 details](#eg-6000-details) into an offset in `eg.rom`, subtract `0xA00000`.
> - On both units tested, the main store was the active one. Its NVRAM file's state byte, at `eg.rom` offset `0x8F`, read `F0`. The spare store's read `E0`, which marks it as old.

### Write the patched settings

> **Warning:** The next boot writes the BIOS settings area. `/D` only checks the file. `/N` on its own writes just the NVRAM area, where the settings live, and leaves the main BIOS alone. To undo, write `eg.rom` back the same way.

1. Replace the stick's script:
    ```
    edit %USB%\run.cmd
    ```
    Delete the dump script, paste this block, then save and quit. If the check fails, the script stops before writing anything:
    ```
    cd \afu
    AFUWINx64.exe \eg-console.rom /D
    echo verify=%errorlevel%
    if errorlevel 1 goto end
    AFUWINx64.exe \eg-console.rom /N
    echo exit=%errorlevel%
    :end
    ```
    Check that it shows exactly those 7 lines:
    ```
    type %USB%\run.cmd
    ```
2. On the EG 6000 with no bootable media: boot from the stick and wait for it to power itself off. If it's still on after 10 minutes, AFU is probably waiting at a prompt, which comes before any write. Then power it off and read `peran.txt`.
3. Back on the PC, check the log. Expect `verify=0` and `exit=0`:
    ```
    findstr /i "verify= exit= error fail" %USB%\peran.txt
    ```
    The line `ROM File Capsule Header checking ... Fail` is expected, because a plain dump has no signed capsule header. In testing, it didn't stop the write, and every other check passed.
4. Connect to the PMS port at 115200 8N1, and power on. POST should appear. To enter Setup, press Esc during POST. Don't press F3 or choose Restore Defaults unless you really want to reflash again.

## EG 6000 details

**Flash chip:** Winbond W25Q128JVSQ, 16 MB, 3.3 V, 208-mil SOIC-8. It's chip **U12, on the underside of the board**, on the chipset side near R321, R325 and C259. An orange paint dot and a silkscreen triangle mark pin 1.

The 2x5 `SPIROM1` header on top of the board is Lanner's factory programming port. It works on the EG 6000, and the board doesn't need to come out of the chassis. A full 16 MB write through it also worked, with the same wiring and settings as on the M370: the Pico at 4M, the CMOS battery out, and the Pico's 3V3 pin powering the chip. For the pinout and orientation, see [SPIROM1 header](#spirom1-header).

| Item | Value |
|---|---|
| Board | Lanner NCB-4210BE, label dated 2019-02-20 |
| BIOS | AMI Aptio V, core 5.12. Build `FNCA4210B0NM16V111`, dated 02/20/2019. ROM ID `NCA-4210B-NM1 Ver.BG0`. |
| Management Engine firmware | 11.8.50.3425 |
| Flash layout | Descriptor `0x0–0xFFF`, Intel Management Engine `0x1000–0x9FFFFF`, BIOS `0xA00000–0xFFFFFF` |
| NVRAM stores | Main at `0xA00078`, spare at `0xA20078` |
| Setup variable size | `0x10F2` |
| Console Redirection, COM0 | Offset **`0x1080`**. The default and the manufacturing default are both Disabled. |
| Baud rate | Offset `0x1076`. 7 means 115200, which is already the default. |
| Terminal type | Offset `0x1082`. 1 means VT100+. |

On the EG 6000, the patch changed these 4 bytes from `00` to `01`. They are that unit's chip offsets. The live entry's offset differs on every unit, so find your own. None of these NVRAM entries carry a checksum.

| Offset | Entry |
|---|---|
| `0xA01138` | Main store, StdDefaults Setup |
| `0xA1E11C` | Main store, live Setup, at the end of a 25-entry chain |
| `0xA21138` | Spare store, StdDefaults Setup |
| `0xA22BD7` | Spare store, Setup |

The "NVRAM external defaults" files stay untouched. The BIOS uses them only if NVRAM is wiped.

Image hashes aren't listed, because the NVRAM area holds settings for each unit, so the hash differs even on the same BIOS build. Use the board and BIOS rows above to compare builds, and compare your own two reads to check your dump.

## Why only one serial port

Only one port can carry legacy redirection, so redirection stays off on the second port. On some Lanner boxes, the second COM port might be wired to front-panel hardware. Redirection there could garble that hardware, or a front-panel keypress could act as Esc or Del during POST.
