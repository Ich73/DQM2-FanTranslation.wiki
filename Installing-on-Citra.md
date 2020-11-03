These instructions show you how to install the latest changes on Citra using LayeredFS Patching.  
Alternatively you can follow the [Installing Releases](https://github.com/Ich73/DQM2-FanTranslation/wiki/Installing-Releases) instructions and install the patched CIA on Citra.

Navigation:
  1. [Prerequisites](#prerequisites)
  2. [Setup Workspace](#setup-workspace)
     1. [The CIA](#the-cia)
     2. [The Translation](#the-translation)
  3. [Install the Game](#install-the-game)
  4. [Update Workspace](#update-workspace)
  5. [Game Patching](#game-patching)
     1. [Distribute](#distribute)
     2. [Send](#send)

## Prerequisites
You need:
  * a 3DS with CFW (see [3DS Hacks Guide](https://3ds.hacks.guide/))
  * the 3DS emulator [Citra](https://citra-emu.org/)
  * [Translation Toolkit](https://github.com/Ich73/TranslationToolkit/releases/latest)
  * [Hacking Toolkit V9](https://github.com/Asia81/HackingToolkit9DS-Deprecated-/releases/tag/9) (_Important:_ use Version 9)
  * [xdelta UI](http://www.romhacking.net/utilities/598/)

## Setup Workspace
### The CIA
#### Dumping
First you need to obtain a `.cia` file of the game. This can be done as follows when you own a copy of the original japanese game (inspired by [this guide](https://gist.github.com/PixelSergey/73d0a4bc1437dbaa53a1d1ce849fdda1)).
  * Insert the game into your 3DS
  * Boot the 3DS while holding `START` to launch Godmode9
  * Navigate to `[C:] GAMECART`
  * Press `A` on the `00040000000cf500.trim.3ds` file in the drive
  * Select `NCSD image options...`, then select `Build CIA from file`
  * Press `START` to save and reboot
  * Your `.cia` file will be in the `/gm9/out` folder on the SD card

If you want to play v1.1 of the game, you need a `.cia` file of the update. When you have already installed the update you can do the following.
  * Boot the 3DS while holding `START` to launch Godmode9
  * Navigate to `[1:] SYSNAND CTRNAND` (or `[A:] SYSNAND SD`) and press `R+A`
  * Select `Search for titles`
  * Press `A` to continue
  * Press `A` on the file with the ID `0004000E000CF500`
  * Select `TMD file options...`
  * Select `Build CIA (standard)`
  * Press `A` to continue
  * Press `START` to reboot
  * Your `.cia` file will be in the `/gm9/out` folder on the SD card

#### Extracting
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

If you have a `.cia` file of the update as well you need to extract it as well.
  * Copy the `.cia` file from the SD card to your computer inside a different empty folder and name it something short (e.g. `DQM2-v1.1/DQM2-v1.1.cia`)
  * Copy `HackingToolkit3DS.exe` from the previously downloaded `Hacking Toolkit V9` inside that folder
  * Run `HackingToolkit3DS.exe`
    * Enter `CE` to extract the `.cia` file
    * Enter the name or your `.cia` file (e.g. `DQM2-v1.1`)
    * When asked to decompress the `code.bin` file, answer `n`
    * Wait until the process is finished
    * This will create the folders `ExtractedExeFS` and `ExtractedRomFS` among other things

### The Translation
Now it is time to prepare your workspace.
  * Create a new empty translation folder (e.g. `DQM2-Translation`)
  * Copy `xdelta.exe` from the previously downloaded `xdelta UI` to your translation folder (e.g. `DQM2-Translation/xdelta.exe`)
  * Copy `TranslationToolkit.exe` from the previously downloaded `Translation Toolkit` to your translation folder (e.g. `DQM2-Translation/TranslationToolkit.exe`)

To copy the required files from the CIA folder and download and apply all patches do the following.
  * Run `TranslationToolkit.exe`
    * Enter `SW` to setup the workspace
    * Enter the download URL for this repository (`https://github.com/Ich73/DQM2-FanTranslation/archive/master.zip`)
    * Enter the full path to your CIA folder (e.g. `C:\Users\Cobi\DQM2`)
    * _If_ you extracted the v1.1 udpdate in the previous step
       * Enter `y`
       * Enter the version `v1.1`
       * Enter the full path to your update CIA folder (e.g. `C:\Users\Cobi\DQM2-v1.1`)
       * Enter `n`
    * _Otherwise_
       * Enter `n`
    * Enter `y` to start the script
    * Wait until the process is finished

## Install the Game
To install the game on Citra you need to do the following.
  * Copy the `.cia` file from the SD card to your computer
  * Run `Citra`
    * Choose `File > Install CIA...` and select your `.cia` file

## Update Workspace
_Note:_ This step is only required if you want to update your workspace with the latest changes. You can skip this step if you're currently setting up your workspace for the first time.  

To download and apply all patches do the following.
  * Run `TranslationToolkit.exe`
    * Enter `UW` to update the workspace
    * Enter the download url for this repository (`https://github.com/Ich73/DQM2-FanTranslation/archive/master.zip`)
    * Enter `y` to start the script
    * Wait until the process is finished

## Game Patching
This is done by using two scripts from the `Translation Toolkit`.  

### Distribute
First you need to distribute the correct files.
  * Run `TranslationToolkit.exe`
    * Enter `D` to distribute
    * Enter the language you want to patch (e.g. `EN` _or_ `DE,EN`)
    * Enter the version of the game you want to play (`v1.0` _or_ `v1.1`)
    * Enter the destination folder (e.g. `_dist_v1.0_EN` _or_ `_dist_v1.1_DE_EN`)
    * Enter `y` to start the script
    * Wait until the process is finished

### Send
Then you need to send those files to Citra.
  * Run `TranslationToolkit.exe`
    * Enter `SC` to send to Citra
      * If you want to force overriding all files enter `SC -f` instead
    * Enter the folder from the `D` script (e.g. `_dist_v1.0_EN`)
    * Enter `00040000000cf500` (the title ID)
    * Enter `y` to start the script
    * Wait until the process is finished

You can now start the game with the patched files.
