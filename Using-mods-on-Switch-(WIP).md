Guide up-to-date as of: November 13 2021


Requirements:

Homebrewed Switch

Physical or Digital copy of BOTW for Switch

The first step to using BCML for Switch is to dump the romFS of the game, which is where all of BOTW's files are located. Long story short, BCML mods only ship parts of most files, which BCML then uses the romFS to reconstruct. This cuts file size ***tremendously***, and helps mods not break each other. For simplicity, I'm going to assume you already have a homebrewed Switch. If you don't, I recommend [this tutorial](https://switch.homebrew.guide/) or [this tutorial](https://gamebanana.com/tuts/13767).

## Dumping the romFS

Download the latest `Lockpick_RCM.bin` from [GitHub](https://github.com/shchmue/Lockpick_RCM/releases). Either place it on your SD card at `bootloader\payloads` then select it in Hekate's payloads menu, or inject it with a tool like TegraRcmGUI (like you would the Hekate payload). Press `POWER` to select the `Dump from SysNAND` option. Reboot to Hekate, or reboot to RCM and inject Hekate.     

Download [NXDumpTool](https://github.com/DarkMatterCore/nxdumptool/releases/download/v1.1.14/nxdumptool.nro) and place the NRO file in the `switch\` folder on your SD card. Hold R while booting Breath of the Wild to load the homebrew menu, then launch NXDumpTool.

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

<details>
<summary>To dump the ROM then extract it on PC, click this dropdown. This is usually much faster, as long as you have a PC that's not exceptionally old.</summary>
<br>

### Dumping a physical copy
Put in the cartridge, then select `Dump gamecard content` in NXDumpTool and select the first option (`NX Card Image (XCI) dump`). Use the following options:     
(Note: If your SD card is not FAT32, disable FAT32 support)  

![720p](https://user-images.githubusercontent.com/73564623/141651550-65c64ab0-3ba9-466a-ab03-f98bcadb726a.png)

This will take a while (about 30 minutes on my SD card)
Go back to the main menu of NXDumpTool and select `Dump installed SD card / eMMC content`. Press Y to show content for physical games, and find the BOTW Update. Select it, and hit `Nintendo Submission Package (NSP) dump`. Set every option to `Yes` (Some of these might not be necessary, but I found this to be the most consistent), and disable FAT32 support on non-FAT32 cards, as before. If you have multiple update options in the `Update to dump` option, select the eMMC one.     
Go back, and select either DLC. Start the dump using the same settings, and then repeat for the other DLC. 

### Dumping a digital copy

If you have a digital copy, go into `Dump installed SD card / eMMC content`, then select BotW. Select `Nintendo Submission Package (NSP) dump`, then `Dump base application NSP`. Set every option to `Yes` (Some of these might not be necessary, but I found this to be the most consistent), and disable FAT32 support if your card isn't FAT32. Repeat with the update and DLC NSP (For the DLC, select the same option both times, but change the `DLC to dump` option).

### Extracting romFS on PC

Mount your SD card from Hekate by plugging your Switch into your PC and going to `Tools > USB Tools > SD Card`, or plug the SD card directly into your PC. Go into `switch/nxdumptool/NSP` and copy all the BOTW dumps onto your PC, and do the same for the XCI dump in `switch/nxdumptool/XCI` if you dumped from a cartridge.    

If you dumped with FAT32 support, download [NXDumpMerger](https://github.com/emiyl/nxDumpMerger/releases/download/v1.0.0/nxDumpMerger_Windows.exe), and pick the first split dump file/folder. Hit `Merge Dump`, then wait. Once the dump has been merged into a single file, you can delete the split dump files.

Install [Yuzu](https://github.com/yuzu-emu/liftinstall/releases/download/1.8/yuzu_install.exe), then copy `prod.keys` and `title.keys` from the `switch` folder on your SD card to `%appdata%\yuzu\keys` (You can put this into windows search or file explorer to get to the folder).  
  
Open Yuzu, and double-click to add a game directory, then select whatever folder you copied your NSP and XCI dumps to. Go to `File > Install files to NAND` and select the Update and DLC files. Right click BOTW, and go to `Dump RomFS > Dump RomFS` (no, that's not a typo). Leave it on the `Base` option (counterintuitively, this will also dump the update), and start the dump. Repeat with DLC 1 and 2.

</details>



BCML instructions coming soon