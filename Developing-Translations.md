These instructions show you how to use this repository for contributing to this fan translation.  

Navigation:
  1. [Prerequisites](#prerequisites)
  2. [Setup Workspace](#setup-workspace)
  3. [Updating Workspace](#updating-workspace)
  4. [Editing Files](#editing-files)
  5. [Game Patching](#game-patching)
  6. [Contributing](#contributing)
  7. [Releasing Patches](#releasing-patches)

## Prerequisites
You need:
  * a 3DS with CFW (see [3DS Hacks Guide](https://3ds.hacks.guide/))
    * including [Luma](https://github.com/LumaTeam/Luma3DS)
    * including an FTP Server, I recommend [FTPD](https://github.com/mtheall/ftpd)
  * the data from this repository
    * using Git via this URL `https://github.com/Ich73/DQM2-FanTranslation.git` (required for contributing)
    * _OR_ by downloading a [zip archive](https://github.com/Ich73/DQM2-FanTranslation/archive/master.zip)
  * [Translation Toolkit](https://github.com/Ich73/TranslationToolkit)
  * [Hacking Toolkit V9](https://github.com/Asia81/HackingToolkit9DS-Deprecated-/releases/tag/9) (_Important:_ use Version 9)
  * [xdelta UI](http://www.romhacking.net/utilities/598/)

To patch games you need to enable game patching in Luma.
  * Boot the 3DS while holding `SELECT` to launch Luma3DS configuration
  * Enable `Enable game patching`
  * Press `START` to save and boot your 3DS

## Setup Workspace
### The CIA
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
  * Copy the file `ExtractedExeFS/banner.bin` to the root of your translation folder (e.g. `DQM2-Translation`) and rename it to `banner-JA.bin`

### The Translation
Now it is time to prepare your workspace.
  * _If_ you got the data from this repository using Git
    * Pull the data and enter the directory on your computer (e.g. `DQM2-Translation`)
  * _If_ you got the data using a zip archive
    * Extract the archive to an empty folder different from the CIA folder (e.g. `DQM2-Translation`)
  * Copy the contents of the following folders from your CIA folder (e.g. `DQM2`) to your translation folder (e.g. `DQM2-Translation`) and rename them as follows
    * `ExtractedBanner` -> `Banner_JA`
    * `ExtractedRomFS/data/Event` -> `Event_JA`
    * `ExtractedRomFS/data/Font` -> `Font_JA`
    * `ExtractedRomFS/data/Layout` -> `Layout_JA`
    * `ExtractedRomFS/data/Message` -> `Message_JA`
    * `ExtractedRomFS/data/NaviMap` -> `NaviMap_JA`
  * Copy `xdelta.exe` from the previously downloaded `xdelta UI` to your translation folder (e.g. `DQM2-Translation/xdelta.exe`)
  * Copy `TranslationToolkit.exe` from the previously downloaded `Translation Toolkit` to your translation folder (e.g. `DQM2-Translation/TranslationToolkit.exe`)

This gives you the basic structure of your workspace. To apply the latests patches from this repository to the orginal files copied in the previous step do the following.
  * Run `TranslationToolkit.exe`
    * Enter `AP` to apply all patches
    * Enter `y` to start the script
    * Wait until the process is finished

## Updating Workspace
_Important:_ If you had version 0.2.0 installed, you need to delete the `FontLarge.bcfnt` and `FontLarge.bcfnt.xdelta` files from the folder `Font`.  
_Note:_ This step is only required if you want to update your workspace with the latest changes. You can skip this step if you're currently setting up your workspace for the first time.

Now it is time to update your workspace.
  * _If_ you got the data from this repository using Git
    * Pull the latest commits and enter your translation folder (e.g. `DQM2-Translation`)
  * _If_ you got the data using a zip archive
    * Extract the new [zip archive](https://github.com/Ich73/DQM2-FanTranslation/archive/master.zip) to your translation folder (e.g. `DQM2-Translation`)

To apply the latests patches do the following.
  * Run `TranslationToolkit.exe`
    * Enter `AP` to apply all patches
    * Enter `y` to start the script
    * Wait until the process is finished

## Editing Files
Skip this if you just want to install the latest translations.  
  
The content of the folders is as follows:
  * `Banner` contains the logo that is shown on the top screen in the 3DS home menu (see [Editing the Banner](https://github.com/Ich73/DQM2-FanTranslation/wiki/Editing-the-Banner))
  * `Event` contains `.e` files storing the story and dialog texts (see [Editing .e Files](https://github.com/Ich73/DQM2-FanTranslation/wiki/Editing-.e-Files))
  * `Font` contains the `.bcfnt` fonts that are used in game (see [Editing .bcfnt Files](https://github.com/Ich73/DQM2-FanTranslation/wiki/Editing-.bcfnt-Files))
  * `Layout` contains `.arc` archives storing `.bclim` images for icons, pictures, frames, etc. (see [Editing .arc Files](https://github.com/Ich73/DQM2-FanTranslation/wiki/Editing-.arc-Files))
  * `Message` contains `.binJ` files storing texts that can be edited using [BinJ Editor](https://github.com/Ich73/BinJEditor) (see [Editing .binJ Files](https://github.com/Ich73/DQM2-FanTranslation/wiki/Editing-.binJ-Files))
  * `NaviMap` contains `.arc` archives storing `.bclim` images for icons, pictures, frames, etc. (see [Editing .arc Files](https://github.com/Ich73/DQM2-FanTranslation/wiki/Editing-.arc-Files))

## Game Patching
This is done by using two scripts from the `Translation Toolkit`.  

Now you need to distribute the correct files.
  * Run `TranslationToolkit.exe`
    * Enter `D` to distribute
    * Enter the language you want to patch (e.g. `EN`)
    * Enter the destination folder (e.g. `_dist_EN`)
    * Enter `y` to start the script
    * Wait until the process is finished

Then you need to send those files to the 3DS using FTP.
  * Boot the 3DS
    * Start your FTP application
  * Run `TranslationToolkit.exe`
    * Enter `S` to send
    * Enter the folder from the `D` script (e.g. `_dist_EN`)
    * Enter `00040000000cf500` (the title ID)
    * Enter the IP of your 3DS for the FTP connection. FTPD displays it on the top screen (e.g. **[192.168.1.1]**:5000).
    * Enter the Port for the FTP connection. FTPD displays it on the top screen (e.g. [192.168.1.1]:**5000**).
    * Enter the username for the FTP connection. In FTPD you can configure this in the settings by opening the Menu (Y) and selecting Settings.
    * Enter the password for the FTP connection. This value can be configured the same way as the username can.
    * Enter `y` to start the script
    * Wait until the process is finished

You can now start the game with the patched files.

## Contributing
This step requires that you create a fork of this project, push the files there and create a pull request. You'll find lots of resources explaining this.  
  
You can use the `Translation Toolkit` to create all needed patches for your commit.
  * Run `TranslationToolkit.exe`
    * Enter `CP` to create all patches
    * Enter `y` to start the script
    * Wait until the process finishes

Now all patches were created and you can commit the changes and create a pull request.

## Releasing Patches
_Note:_ This step is only required if you want to create patches like I do for the releases your own.

If you want to release patches your own you can follow these steps.
  * Distribute files
    * Go to your translation folder (e.g. `DQM2-Translation`)
    * Run `TranslationToolkit.exe`
      * Enter `D` to distribute
      * Enter the language you want to distribute (e.g. `EN` _or_ `DE,EN`)
      * Enter the destination folder (e.g. `_dist_EN` _or_ `_dist_DE_EN`)
      * Enter `y` to start the script
      * Wait until the process is finished
    * Copy all contents from the output folder (e.g. `_dist_EN`) to your CIA folder (e.g. `DQM2`) and override them
  * Create banner patch
    * Go to your CIA folder (e.g. `DQM2`)
    * Run `HackingToolkit3DS.exe`
      * Enter `B` to edit the banner
      * Enter `2` to rebuild the banner
    * Open the terminal
      * Run `xdelta -f -s banner-JA.bin banner.bin banner.xdelta`
  * Create RomFS patch
    * Go to your CIA folder (e.g. `DQM2`)
    * Run `HackingToolkit3DS.exe`
      * Enter `RFSB` to open the RomFS Builder
      * Select the `ExtractedRomFS` folder
      * Click `Go`
      * Select the `CustomRomFS.bin` file inside your main folder (e.g. `DQM2/CustomRomFS.bin`)
    * Open the terminal
      * Run `xdelta -f -s DecryptedRomFS.bin CustomRomFS.bin RomFS.xdelta`
  * Archive patches
    * Bundle `banner.xdelta` and `RomFS.xdelta` into `Patches-<LANG>.zip`
