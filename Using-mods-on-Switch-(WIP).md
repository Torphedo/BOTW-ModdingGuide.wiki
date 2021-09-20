Requirements:

-Homebrewed Switch

-Physical or Digital copy of BOTW for Switch

-[Python 3.8.10](https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe) or [3.7.9](https://www.python.org/ftp/python/3.7.9/python-3.7.9-amd64.exe) (3.9 doesn't work)



-The first step to using BCML for Switch is to dump the romFS of the game. If you're not familiar, the romFS is the unpacked file structure of the game, which is roughly equivalent to the `content\` folder on the Wii U version. Using the files in the romFS, BCML can build mod files to be loaded with Atmosphere. For simplicity, I'm going to assume you already have a homebrewed Switch. If you don't, I recommend [this tutorial](https://switch.homebrew.guide/) or [this tutorial](https://gamebanana.com/tuts/13767).

# Dumping the romFS

-Make sure you use NXDumpTool by holding R while booting a game, NOT by opening it from the menu accessed via the Album.

-If your copy is on a cartridge, you can dump it by putting in the cartridge, then selecting `Dump gamecard content` in NXDumpTool. From here, go down to `RomFS options`. Go down to `Use update/DLC`, and select the Update. On the Switch version, the base game and the update's romFS are merged. The largest file in the game is a bit under 150MB, so it doesn't matter whether you enable FAT32 support or not. In summary, leave both options disabled, use the update, then press `RomFS section data dump`. 

-To dump the DLC with a physical copy of BOTW, go back to the main menu of NXDumpTool. Select `Dump installed SD card / eMMC content`. Because it's a physical copy (the base game isn't on the SD card or NAND), the DLC is considered an "orphan" title. To show these, press Y. The update has already been dumped, so you just need to dump the DLCs. Dump it the same way as the Base game/update (`RomFS options > RomFS section data dump`).

-If you have a digital copy, go into `Dump installed SD card / eMMC content`, then select BotW. Go down to `Use update/DLC`, then select the update and press `RomFS section data dump`. When it finishes, do the same thing but select the first DLC. Once that finishes, dump the 2nd DLC.