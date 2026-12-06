# 5. BIOS settings (EG 6000)

This page lists the settings I chose in Setup. I captured the menus over the serial console with PuTTY logging, on BIOS `FNCA4210B0NM16V111`. Nomadix hides some of the pages the Lanner manual lists, so the table shows only what's actually there.

You need console redirection working first. See [section 4](04-bios-console-redirection.md).

To enter Setup, press **Del** or **Esc** during POST, then **Tab**.

> **Don't press F3 or choose Restore Defaults.** Both turn console redirection off again, and this BIOS has no "Save as User Defaults" option.

| Menu > item | Value | Notes |
|---|---|---|
| Main > System Time | **UTC** | OPNsense expects the hardware clock to run on UTC. NTP keeps it correct after that. |
| CPU > Hyper-Threading, Active Cores, VMX | Enabled, All, Enabled | |
| Power & Performance > SpeedStep | Enabled | Needed for CPU frequency scaling. |
| Power & Performance > **Turbo Mode** | **Enabled** | Off from the factory. See the heat results in [section 1](01-hardware.md). |
| Power & Performance > C states | Enabled | C1E is a separate item. I left it off on the first EG 6000, and the second shipped with it on. At idle it made no measurable difference: 21.2 W with C1E on and 21.1 W with it off. |
| Super IO > Serial Ports 1 and 2 | Enabled, at 3F8/IRQ4 and 2F8/IRQ3 | |
| Super IO > **Parallel Port** | **Enabled**, at 378/IRQ5 | **Required for the LCD.** |
| HW Monitor | At idle: system 34–35 °C, CPU 45 °C, fans about 3,400–3,500 RPM | |
| Smart Fan > CPU Smart Fan Mode | Smart Fan Mode | The only other choice is Disabled. |
| Console Redirection, COM1 | Enabled, VT100+, 115200 8N1, no flow control | Set by the flash patch. |
| CSM Support | Enabled | The system boots in legacy mode. |
| CSM > Network OpROM | *Do not launch* | Skips the NICs' boot ROMs, including the X550's. Leave it on Legacy only if you boot from the network. |
| LAN Boot Select > On Board LAN Boot | Disabled | |
| System Agent > VT-d | Enabled | FreeBSD ignores it unless DMAR is turned on, so either value is fine. |
| System Agent > PEG 0:1:0, 0:1:1, 0:1:2 | Root port Enabled, link speed Auto | **There's no bifurcation option.** J2 and J3 are the only way to split the lanes. |
| PCH-IO > Restore On Power Loss | Last Status | Suits a router. |
| PCH-IO > PCI Express Root Ports 1–20 | All Enabled | So the dead horizontal slot is a hardware limit, not a disabled port. |
| PCH-IO > SATA | AHCI | |
| Boot > Quiet Boot | Disabled | Shows POST on the serial console. |
| Boot > Boot mode | LEGACY | |
| Boot order | USB, then hard disk | Hard disk first is safer, with Boot Override for installs. A USB stick left plugged in would otherwise boot first. |
