Requirements:

Homebrewed Switch

Physical or Digital copy of BOTW for Switch

The first step to using BCML for Switch is to dump the romFS of the game, which is where all of BOTW's files are located. Long story short, BCML mods only ship parts of most files, which BCML then uses the romFS to reconstruct. This cuts file size ***tremendously***, and helps mods not break each other. For simplicity, I'm going to assume you already have a homebrewed Switch. If you don't, I recommend [this tutorial](https://switch.homebrew.guide/) or [this tutorial](https://gamebanana.com/tuts/13767).

## Dumping the romFS

Download the latest `Lockpick_RCM.bin` from [GitHub](https://github.com/shchmue/Lockpick_RCM/releases). Either place it on your SD card at `bootloader\payloads` then select it in Hekate's payloads menu, or inject it with a tool like TegraRcmGUI (like you would the Hekate payload). Press `POWER` to select the `Dump from SysNAND` option. Reboot to Hekate, or reboot to RCM and inject Hekate.     

Download [NXDumpTool](https://github.com/DarkMatterCore/nxdumptool/releases/download/v1.1.14/nxdumptool.nro) and place the NRO file in the `switch\` folder on your SD card. Hold R while booting any game to load the homebrew menu, then launch NXDumpTool.

<details>
<summary>If you want to dump it directly on your Switch, click this dropdown. This is generally the slowest method.</summary>
<br>

### Dumping a physical copy
Put in the cartridge, then select `Dump gamecard content` in NXDumpTool and go down to `RomFS options`. Go down to `Use update/DLC`, and select the Update. Note: If you have an eMMC and game cart update option, select the eMMC option. Also, you don't need to dump the base after dumping the update in this way, because the dump includes both.
The largest file in the game is just under 150MB, so it doesn't matter whether you enable FAT32 support or not. In summary, leave both options disabled, use the update, then press `RomFS section data dump`. This will take a while, have some coffee or watch TV for a bit.

Go back to the main menu of NXDumpTool and select `Dump installed SD card / eMMC content`. Because it's a physical copy (the base game isn't on the SD card or NAND), the DLC is considered an "orphan" title. To show these, press Y. The update has already been dumped, so you just need to dump the DLCs. Dump it the same way as the Base game/update (`RomFS options > RomFS section data dump`). Don't be alarmed if the DLC dumps seem abnormally fast, this is normal. One of the "DLCs" listed is literally 1 text file to update the version number in-game.

### Dumping a digital copy

If you have a digital copy, go into `Dump installed SD card / eMMC content`, then select BotW. Select `RomFS options`, then go down to `Use update/DLC` and select the update. Press `RomFS section data dump`, and wait (As with a physical copy, this will take a long time. Have a coffee or something). When it (finally) finishes, repeat the same process, but selecting the first DLC. Then, do the same with the 2nd DLC. Don't be alarmed if the DLC dumps seem abnormally fast, this is normal. One of the "DLCs" listed is literally 1 text file to update the version number in-game.

-----

</details>

More dumping methods coming soon