Welcome to the LSTofBSDonSBC wiki!

Forked from https://github.com/AshyIsMe/openbsd-rpi4 because that's what helped me get my first ARM64s going

So I've got a few Single Board Computers:

|Name|System|Architecture|Processor|Ram|Storage| OS |version|notes
|----|------|------------|---------|---|-------|---:|:------|--------------------------------
|?|Soekris 4400|i386|?|?|?|OpenBSD|?|lost to time and house moves
|lil'red|Soekris 4800|i386|Geode 500 MHz|0.5 GB|Compact Flash<BR>PATA|OpenBSD|6.4|Upgraded to this from an AMD Slot-A Athlon once the DeskStar died after many years service. Tired of bi-annual fan replacements I wanted a no moving parts system<BR>Runs Mailserver, DNS Resolver, internal DNS server, NAT and basic firewalling, NTP
|keyboard|RPI 400|?|?|?|SD Card<BR>USB|OpenBSD|?|Bought To act as a devlopment box for ARM64 stuff<BR>Runs X11/cwm, xkobo, clang<BR>boot process uses UEFI
|lil'grey|RPi 4b|ARM64|?|?|SD Card|OpenBSD|7.0|Bought because I got bitten by the Pi bug
||||||USB|||Runs occasionally
||Argon M2 case||||USB->ArgonSATA|||boot process modified to use UEFI
|tallboy|Rock Pi 4 Plus v172|ARM64|?|?|SD card|None||Bought because I got bitten by the Pi bug
||||||USB|||||Rock Pi Penta-Sata||||4x SATA|None||||||?|?|eIDE|||
||Rock Pi Penta-Sata||||4x SATA
||||||eSATA
|Smallboy|KubeSail PiBox CM Carrier|?|?|?|SD card<BR>USB<BR>2x SATA|none||a Kickstarter thing
|?|Radxa Toybrick Rock 3a V1.31||||eMCC header|none|
|?|Libre Computer Board AM-S905X-CC-V1.0-A||||eMMC header|DBG||includes a debug uart|
|^|||||SD Card|
|lil'risky|StarFive VisionFive 2 V1.2A|RiskV|?|?|eMMC header|BIOS||Yeah, this Pi bug has mutated into a SBC bug
||^||||SD card|
||^||||NVME|
||^||||USB|
|?|Rock64_V30|ARM64|?|2 GB|eMMc Header|none
|^|||||SD Card|||
||||||USB|
|?|Quartz64-356-V2.0||||eMMC header|none||
||||||eIDE
||||||SD card
||Stacky Pi|ARM64|?|?|SD card|
|lil'hive|Turris Mox A|ARM64|?|?|SD Card|GPIO noise
||||||USB|
|bighive|Turris Mox A|ARM64|?|?|SD card|
|fw|?|||||||2 ethernet ports
|more
|to
|come?