Welcome to the LSTofBSDonSBC wiki!

Forked from https://github.com/AshyIsMe/openbsd-rpi4 because that's what helped me get my first ARM64s going

So I've got a few Single Board Computers, some of which I've got working:

|hostname|Brand|System|Arch|Processor|Ram|Storage| OS |version|notes
|----|----:|:-----|------------|---------|---|-------|---:|:------|--------------------------------
|?|Soekris|4400|i386|?|?|?|OpenBSD|?|lost to time and house moves
|lil'red|Soekris|4800|i386|Geode 500 MHz|0.5 GB|Compact Flash<BR>PATA|OpenBSD|6.4|Upgraded to this from an AMD Slot-A Athlon once the DeskStar died after many years service. Tired of bi-annual fan replacements I wanted a no moving parts system<BR>Runs Mailserver, DNS Resolver, internal DNS server, NAT and basic firewalling, NTP
|keyboard|Rasberry|Pi 400|?|?|?|SD Card|OpenBSD|?|Bought To act as a devlopment box for ARM64 stuff<BR>Runs X11/cwm, xkobo, clang<BR>boot process uses UEFI
|||||||USB|OpenBSD|?|Bought To act as a devlopment box for ARM64 stuff<BR>Runs X11/cwm, xkobo, clang<BR>boot process uses UEFI
|lil'grey|Raspberry|Pi 4b|ARM64|?|?|SD Card|OpenBSD|7.0|Bought because I got bitten by the Pi bug
|||||||USB|||Runs occasionally
||Argon|M2 case||||USB->ArgonSATA|||boot process modified to use UEFI
|tallboy|Radxa?|Rock Pi 4 Plus v172|ARM64|?|?|SD card|None||Bought because I got bitten by the Pi bug
|||||||USB|||||Rock Pi Penta-Sata||||4x SATA|None||||||?|?|eIDE|||
||Radxa|Rock Pi Penta-Sata||||4x SATA
|||||||eSATA
|Smallboy|KubeSail|PiBox CM Carrier|?|?|?|SD card|none||a Kickstarter thing
|^|^|^||||USB|||
|^|^|^||||2x SATA|||
|?|Radxa|Toybrick Rock 3a V1.31||||eMCC header|none|
|?|Libre Computer|Board AM-S905X-CC-V1.0-A||||eMMC header|DBG||includes a debug uart|
|^|^|^||||SD Card|
|lil'risky|StarFive|VisionFive 2 V1.2A|RiskV|?|?|eMMC header|BIOS||Yeah, this Pi bug has mutated into a SBC bug
||^|||||SD card|
||^|||||NVME|
||^|||||USB|
|?|Pine64|Rock64_V30|ARM64|RK3328 1.5GHz 4x Cortex A53 Mali 450 MP2 GPU|2 GB LPDDR3|* eMMc Header|none
|^||||||* SD Card|||
|||||||USB|
|?|Pine64|Quartz64-356-V2.0|?|?|?|eMMC header|none||
|||||||eIDE
|||||||SD card
|?|SB Components|Stacky Pi|ARM64|?|?|SD card|
|lil'hive|Turris|Mox A|ARM64|Marvell Armada 3720|1GHz|8Mb SPI||pwr||
|||||||SD Card|
|||||||USB|
|bighive|Turris|Mox A|ARM64|Marvell Armada 3720|?|8MB SPI|
|||||||SD Card|
|||||||USB|
|fw|Radxa|Rock Pi E v1.21|ARM54|RK3328|?|eMMC header|||2 ethernet ports|
|||||||SD Card|
|?|Odroid|XU4 Rev 02|?|?|?|eMMC header|none|n/a| NB: 5v input jack

### Compute Modules
|Brand|Name|Arch|Processor|Ram|Storage|Notes
|----:|:---|---:|:--------|---|-------|---------------------------
|Radxa|Rock3 Compute Module D4E32 V131A|ARM64|RK3566|||3 100 pin connectors
|Pine64|SoQuartz-V1.1|ARM64|Rk3566|4G?|eMMC header, SPI pads?
|Big Tree Tech|cb1 V2.2|?|Allwinner H616|?|?|?|
### CM carriers
|Brand|Name|SD card|NVME|SATA|HDMI|USB|Ethernet|PCIe|GPIO|Power|Notes
|----:|:---|-------|----|----|----|---|--------|----|----|-----|---------------------------
|Waveshare|CM4 IO base A|1|2230/42|-|1 + ribbon header|2x2.0 + ribbon header|1|-|40 coloured|USB C|
|Radxa|Rock3 CM IO Board|1|-|2|1|1x 3.0, 2x 2.0, 2x 5 pin header, micro OTG|1|x1 open|40 coloured|12v jack or 4 pin 12v+5v|possibly room for an x4 connector
|Kubesail|PiBox Carrier|1|-|2x 22pin|1|2x 2.0 + 9pin header|1|*|40 unsoldered|USB C| * weird reverse PCIex4 connection from CM to SATA riser
|Raspberry|Pi CM4 IO Board|1|-|2|2|1x 30, 2x 2.0, 2x 5pin header, micro OTG
|Big Tree Tech|PI4B <adpter Version 1.0|1|-|-|-|4x 20|1|-|40 labelled on reverse|USB C, 2 pin power5V header