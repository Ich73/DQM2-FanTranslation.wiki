These instructions show you how to install a [release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) on your 3DS with CFW.

## Prerequisites
You need:
  * a 3DS with CFW (see [3DS Hacks Guide](https://3ds.hacks.guide/))
    * including [FBI](https://github.com/Steveice10/FBI)
  * a [release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) you want to install
  * [Hacking Toolkit V9](https://github.com/Asia81/HackingToolkit9DS-Deprecated-/releases/tag/9) (_Important:_ use Version 9)
  * [xdelta UI](http://www.romhacking.net/utilities/598/)

## Setup
**_Important:_ The previous version of these instructions (release v0.1.0) had a small error. You need to delete your old main folder and redo the setup.**  
_Note:_ The setup is only required to do a single time. Once this is done you can skip to [Patching](#patching) for updating the game.  
  
First you need to obtain a `.cia` file of the game. This can be done as follows when you own a copy of the original japanese game (inspired by [this guide](https://gist.github.com/PixelSergey/73d0a4bc1437dbaa53a1d1ce849fdda1)).
  * Insert the game into your 3DS
  * Boot the 3DS while holding `START` to launch Godmode9
  * Navigate to `[C:] GAMECART`
  * Press `A` on the `00040000000cf500.trim.3ds` file in the drive
  * Select `Copy to /gm9/out`
  * Press `START` to save and reboot
  * Your `.cia` file will be in the `/gm9/out` folder on the SD card

The next step is to extract the `.cia`.
  * Install Hacking Toolkit by running `SetupUS.exe` from the previously downloaded `Hacking Toolkit V9`
    * Click `Install`
    * Click `Next >`
    * Click `Finish`
  * Copy the `.cia` file from the SD card to your computer inside an empty folder and name it something short (e.g. `DQM2/DQM2.cia`)
  * Copy `HackingToolkit3DS.exe` from the previously downloaded `Hacking Toolkit V9` inside that folder
  * Run `HackingToolkit3DS.exe`
    * Enter `CE` to extract the `.cia` file
    * Enter the name or your `.cia` file (e.g. `DQM2`)
    * When asked to decompress the `code.bin` file, answer `n`
    * Wait until the process is finished
    * This will create the folders `ExtractedBanner`, `ExtractedExeFS` and `ExtractedRomFS` among other things
  * Copy `banner.bin` from the folder `ExtractedExeFS` to your main folder and name it `banner-JA.bin` (e.g. `DQM2/banner-JA.bin`)
  * Delete the `.cia` file (e.g. `DQM2/DQM2.cia`) or move it somewhere else to avoid problems later on

## Patching
**_Important:_ The previous version of these instructions (release v0.1.0) had a small error. You need to delete your old main folder and redo the setup.**  

First you need to unpack the previously downloaded release file.
  * Copy the downloaded `Patches-<XY>.zip` file to the folder (e.g. `DQM2/Patches-<XY>.zip`)
  * Extract the archive
  * This creates the files `banner.xdelta` and `RomFS.xdelta`

The next step is to apply the patches.
  * Patching the banner
    * Run `xdeltaUI.exe` from the previously downloaded `xdelta UI`
      * Select `Patch`: `banner.xdelta` from the zip archive
      * Select `Source File`: `banner-JA.bin` inside your main folder (e.g. `DQM2/banner-JA.bin`)
      * Select `Output File`: `banner.bin` inside the `ExtractedExeFS` folder to override it (e.g. `DQM2/ExtractedExeFS/banner.bin`)
      * Click `Patch`
 * Patching RomFS
    * Run `xdeltaUI.exe`
      * Select `Patch`: `RomFS.xdelta` from the zip archive
      * Select `Source File`: `DecryptedRomFS.bin` inside your main folder (e.g. `DQM2/DecryptedRomFS.bin`)
      * Select `Output File`: `CustomRomFS.bin` inside your main folder (e.g. `DQM2/CustomRomFS.bin`)
      * Click `Patch`
      * Wait until the process is finished
    * Run `HackingToolkit3DS.exe`
      * Enter `RFSE` to open the RomFS Extractor
      * Select the created `CustomRomFS.bin` file inside your main folder (e.g. `DQM2/CustomRomFS.bin`)
      * Click `Go`
      * Wait until the process is finished
    * Delete the `ExtractedRomFS` folder
    * Rename the created `CustomRomFS_` folder to `ExtractedRomFS`

Now you need to rebuild a `.cia` file that you can install on your 3DS.
  * Run `HackingToolkit3DS.exe`
    * Enter `CR` to rebuild a `.cia` file
    * Enter `DQM2`
    * Enter `0`
    * Enter `0`
    * Wait until the process is finished

## Installing
_Note:_ To avoid losing your save file, I recommend taking a backup of your save using [Checkpoint](https://github.com/FlagBrew/Checkpoint) before installing the game.  
  
The last step is to install the `.cia` file on your 3DS.
  * Copy the file `DQM2_Edited.cia` to the folder `/cias` on the SD card of your 3DS
  * Boot the 3DS and start FBI
  * Navigate to `SD > cias`
  * Select the file `DQM2_Edited.cia` and press `A`
  * Select `Install and delete CIA` and press `A` to confirm
  * Wait until the installation is finished

Now you have the translated game installed on your 3DS.