Guide up-to-date as of: December 31 2021


Requirements:

Homebrewed Switch

Physical or Digital copy of BOTW for Switch



The first step to using BCML for Switch is to dump the romFS of the game, which is where all of BOTW's files are located. Long story short, BCML mods only ship parts of most files, which BCML then uses the romFS to reconstruct. This cuts file size ***tremendously***, and helps mods not break each other. For simplicity, I'm going to assume you already have a homebrewed Switch. If you don't, I recommend [this tutorial](https://switch.homebrew.guide/) or [this tutorial](https://gamebanana.com/tuts/13767).

# Dumping the romFS

Download the latest `Lockpick_RCM.bin` from [GitHub](https://github.com/shchmue/Lockpick_RCM/releases). Either place it on your SD card at `bootloader\payloads` then select it in Hekate's payloads menu, or inject it with a tool like TegraRcmGUI (like you would the Hekate payload). Press `POWER` to select the `Dump from SysNAND` option. Reboot to Hekate, or reboot to RCM and inject Hekate.     

Download [NXDumpTool](https://github.com/DarkMatterCore/nxdumptool/releases/download/v1.1.14/nxdumptool.nro) and place the NRO file in the `switch\` folder on your SD card. Boot Breath of the Wild, then Hold R after you select your profile, which should load the homebrew menu. Select NXDumpTool in the list, and hit A to launch it.

### Dumping a physical copy
Put in the cartridge, then select `Dump gamecard content` in NXDumpTool and go down to `RomFS options`. Go down to `Use update/DLC`, and select the `01007EF00011E800 v786432 (0.0.12.0) (UPD)` option.
Leave the other two options set to `No`, then press `RomFS section data dump`. This takes about an hour on my system, but your speed may vary based on  how fast your micro SD card's is.

Go back to the main menu of NXDumpTool and select `Dump installed SD card / eMMC content`. Because it's a physical copy (the base game isn't on the SD card or console storage), the DLC is considered an "orphan" title. To show these, press Y. The update has already been dumped, so you just need to dump the DLCs. There are 2 DLCs listed, one ending in `F001` and one ending in `F002`. Dump bth, the same way as the Base game/update (`RomFS options > RomFS section data dump`). The first DLC should take about 5 minutes to dump, and the second one will be instant, since it only has 1 text file.

### Dumping a digital copy

Select `Dump installed SD card / eMMC content` in NXDumpTool, then select BotW. Go into `RomFS options`, then go down to `Use update/DLC` and select `01007EF00011E800 v786432 (0.0.12.0) (UPD)`. Press `RomFS section data dump`, and wait about an hour for all the files to be dumped. When it finishes, repeat the same process, but selecting the first DLC. Then, do the same with the 2nd DLC. The first DLC should take about 5 minutes, and the second one will be instant, since it only has 1 text file.

-----


BCML instructions coming soon