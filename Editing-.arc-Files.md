These `.arc` files are archive files containing multiple icons, images and backgrounds. They consist of multiple folders where the `timg` folder contains `.bclim` files holding an image each. Since the same `.bclim` image is used in multiple `.arc` files I recommend creating a directory for editing `.bclim` files and then automatically replace them and archive them to create edited `.arc` files.

Navigation:
  1. [Prerequisites](#prerequisites)
  2. [Extract Archives](#extract-archives)
  3. [Edit Images](#edit-images)
  4. [Archive Files](#archive-files)


### Prerequisites
You need:
  * `Karameru` and `Kukkii` from [Kuriimu](https://github.com/IcySon55/Kuriimu)
  * [Translation Toolkit](https://github.com/Ich73/TranslationToolkit)


### Extract Archives
The first step is to make sure _all_ `.arc` files are located in every's language folder. For that we copy the original files and apply all patches (again).
  * Repeat this for all `<LANG>` you want to edit (e.g. `EN`)
    * Go to `DQM2-Translation/Layout_JA` and copy all `.arc` files
    * Go to `DQM2-Translation/Layout_<LANG>` and paste
    * Go to `DQM2-Translation/NaviMap_JA` and copy all `.arc` files
    * Go to `DQM2-Translation/NaviMap_<LANG>` and paste
  * Run `TranslationToolkit.exe`
    * Enter `AP` to apply all patches
    * Enter `y` to start the script
    * Wait until the process is finished

Now you can extract all `.arc` archives using `Karameru`.
  * Run `Karameru.exe` from the previously downloaded `Kuriimu`
  * Select `Batch Extract` from the toolbar (not menubar)
    * Navigate to the folder `DQM2-Translation/Layout_<LANG>` and click `OK`
      * when asked to search subdirectories answer `Yes`
  * Select `Batch Extract` from the toolbar
    * Navigate to the folder `DQM2-Translation/NaviMap_<LANG>` and click `OK`
      * when asked to search subdirectories answer `No` (this speeds up the process)
  * Repeat this for all `<LANG>` you want to edit


### Edit Images
As said before I recommend editing the `.bclim` files in a different folder.
  * Create a folder `_bclim_<LANG>` for every `<LANG>` you want to edit (e.g. `_bclim_EN`)

Now is the time to select the images you want to edit.
  * Copy the images you want from `DQM2-Translation/Layout_JA/**/**/timg/` to `DQM2-Translation/_bclim_<LANG>`
  * Copy the images you want from `DQM2-Translation/NaviMap_JA/**/timg/` to `DQM2-Translation/_bclim_<LANG>`

Extract the PNG images from the `.bclim` files can be done as follows.
  * Run `Kukkii.exe` from the previously downloaded `Kuriimu`
  * Select `Batch Export PNG` from the toolbar
  * Navigate to the folder `DQM2-Translation/_bclim_<LANG>` and click `OK`

You can now edit the PNG images with an image editor of your choice. It has to support transparency.  
I recommend checking out [GIMP](https://www.gimp.org/).


### Archive Files
When you're done editing you now have to pack all PNG images inside their corresponding `.bclim` files.
  * Run `Kukkii.exe`
  * Select `Batch Import PNG` from the toolbar
  * Navigate to the folder `DQM2-Translation/_bclim_<LANG>` and click `OK`

Now you have to replace all `.bclim` files from the `.arc` files with the edited `.bclim` files.
  * Run `TranslationToolkit.exe`
  * Enter `RF` to replace files
    * Enter `_bclim_<LANG>` as the source folder
    * Enter `Layout_<LANG>` as the destination folder
    * Enter `y` to start the script
  * Enter `RF` to replace files
    * Enter `_bclim_<LANG>` as the source folder
    * Enter `NaviMap_<LANG>` as the destination folder
    * Enter `y` to start the script
  * Repeat this for every `<LANG>` you edited

Once the `.bclim` files are replaced it is time to update the `.arc` archives.
  * Run `Karameru.exe`
  * Select `Batch Archive` from the toolbar
    * Navigate to the folder `DQM2-Translation/Layout_<LANG>` and click `OK`
      * when asked to search subdirectoreis answer `Yes`
  * Select `Batch Archive` from the toolbar
    * Navigate to the folder `DQM2-Translation/NaviMap_<LANG>` and click `OK`
      * when asked to search subdirectoreis answer `No` (this speeds up the process)
  * Repeat this for all `<LANG>` you want to edit

You can now use `Translation Toolkit` to send the edited files to your 3DS or create patches for contributing to this project. More information on that can be found in [Developing Translations](https://github.com/Ich73/DQM2-FanTranslation/wiki/Developing-Translations).