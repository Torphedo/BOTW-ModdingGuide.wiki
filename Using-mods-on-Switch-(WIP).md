Requirements:

-Homebrewed Switch

-Physical or Digital copy of BOTW for Switch

-[Python 3.8.10](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe) or [3.7.9](https://www.python.org/ftp/python/3.7.9/python-3.7.9-amd64.exe) (3.9 doesn't work)



-The first step to using BCML for Switch is to dump the romFS of the game, which is where all of BOTW's files are located. Long story short, BCML mods only ship parts of most files, which BCML then uses the romfs to reconstruct. This cuts file size ***tremendously***, and helps mods not break each other. For simplicity, I'm going to assume you already have a homebrewed Switch. If you don't, I recommend [this tutorial](https://switch.homebrew.guide/) or [this tutorial](https://gamebanana.com/tuts/13767).

## Dumping the romFS

-If you haven't already, download [NXDumpTool](https://github.com/DarkMatterCore/nxdumptool/releases/download/v1.1.14/nxdumptool.nro) and place the NRO file in the `switch\` folder on your SD card. Hold R while booting any game to load the homebrew menu, then launch NXDumpTool.

-If your copy is on a cartridge, you can dump it by putting in the cartridge, then selecting `Dump gamecard content` in NXDumpTool. From here, go down to `RomFS options`. Go down to `Use update/DLC`, and select the Update. The largest file in the game is just under 150MB, so it doesn't matter whether you enable FAT32 support or not. In summary, leave both options disabled, use the update, then press `RomFS section data dump`. 

-To dump the DLC with a physical copy of BOTW, go back to the main menu of NXDumpTool. Select `Dump installed SD card / eMMC content`. Because it's a physical copy (the base game isn't on the SD card or NAND), the DLC is considered an "orphan" title. To show these, press Y. The update has already been dumped, so you just need to dump the DLCs. Dump it the same way as the Base game/update (`RomFS options > RomFS section data dump`).

-If you have a digital copy, go into `Dump installed SD card / eMMC content`, then select BotW. Select `RomFS options`, then go down to `Use update/DLC` and select the update. Press `RomFS section data dump`, and wait. When it finishes, do the same thing but select the first DLC. Once that finishes, do the same with the 2nd DLC.