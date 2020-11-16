## Game (CIA)
To obtain a `.cia` file from a copy of the original japanese game follow these steps (inspired by [this guide](https://gist.github.com/PixelSergey/73d0a4bc1437dbaa53a1d1ce849fdda1)).
  * Insert the game into your 3DS
  * Boot the 3DS while holding `START` to launch Godmode9
  * Navigate to `[C:] GAMECART`
  * Press `A` on the `00040000000cf500.trim.3ds` file in the drive
  * Select `NCSD image options...`, then select `Build CIA from file`
  * Press `START` to save and reboot
  * Your `.cia` file will be in the `/gm9/out` folder on the SD card

## Game (3DS)
To obtain a `.3ds` file from a copy of the original japanese game follow these steps (inspired by [this guide](https://gist.github.com/PixelSergey/73d0a4bc1437dbaa53a1d1ce849fdda1)).
  * Insert the game into your 3DS
  * Boot the 3DS while holding `START` to launch Godmode9
  * Navigate to `[C:] GAMECART`
  * Press `A` on the `00040000000cf500.trim.3ds` file in the drive
  * Select `Copy to /gm9/out`
  * Press `START` to save and reboot
  * Your `.3ds` file will be in the `/gm9/out` folder on the SD card

## Update (CIA)
To obtain a `.cia` file of the installed v1.1 update do the following.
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
