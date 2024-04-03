> [!IMPORTANT]
> These instructions show you how to install a [Release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) on your 3DS with CFW.  
> For the old version of these instructions read [Installing Releases (Manual)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Installing-Releases-(Manual)).  
> If you want to install a Release on Citra read [Installing on Citra (Release)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Installing-on-Citra-(Release)).

## Prerequisites
You need:
  * a 3DS with CFW (see [3DS Hacks Guide](https://3ds.hacks.guide/))
    * including [FBI](https://github.com/Steveice10/FBI)
  * the patches from the [Release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) you want to install
    * e.g. [Patches-v1.0-EN.zip](https://github.com/Ich73/DQM2-FanTranslation/releases/latest/download/Patches-v1.0-EN.zip)
    * e.g. [Patches-v1.1-EN.zip](https://github.com/Ich73/DQM2-FanTranslation/releases/latest/download/Patches-v1.1-EN.zip)
  * [Game Patcher](https://github.com/Ich73/GamePatcher/releases/latest)

## Setup 
> [!NOTE]
> The setup is only required to do a single time. Once this is done you can skip to [Patching](#patching) for updating the game.  

### Dumping
First you need to obtain a `.cia` file of the game from your original copy of the game: [Dumping the Game](https://github.com/Ich73/DQM2-FanTranslation/wiki/Dumping#game-cia).  
_Optional:_ If you have the official v1.1 update installed, you can dump a `.cia` of it as well: [Dumping the Update](https://github.com/Ich73/DQM2-FanTranslation/wiki/Dumping#update-cia).

### Workspace
Create a new folder and place the following in it:
  * The `.cia` file of the original game
  * The patches for the original game (e.g. `Patches-v1.0-EN.zip`)
  * `GamePatcher.exe` from the previously downloaded `Game Patcher`

_Optional:_ If you have the official v1.1 update, place the following in the folder, in addition to the above files:
  * The `.cia` file of the official update
  * The patches for the official update (e.g. `Patches-v1.1-EN.zip`)

## Patching
To apply the downloaded patches to the dumped `.cia` file(s) do the following:
  * Run `GamePatcher.exe`
  * Wait until the process is finished
  * When asked to clean up you have three options:
    * `n` to preserve all folders and tools and therefore speed up the next execution
    * `y` to delete all the folders created in the current execution
    * `all` to delete all folders in the current directory as well as all the downloaded tools

## Installing
> [!WARNING]
> To avoid losing your save file, I recommend taking a backup of your save using [Checkpoint](https://github.com/FlagBrew/Checkpoint) before installing the game.  

The last step is to install the patched `.cia` file(s) on your 3DS.
  * Copy the `.cia` files(s) to the folder `/cias` on the SD card of your 3DS
  * Boot the 3DS and start FBI
  * Navigate to `SD > cias`
  * Select the patched `.cia` file of the original game and press `A`
    * Select `Install and delete CIA` and press `A` to confirm
    * Wait until the installation is finished
  * _Optional:_ Select the patched `.cia` file of the official update and press `A`
    * Select `Install and delete CIA` and press `A` to confirm
    * Wait until the installation is finished

Now you have the translated game installed on your 3DS.