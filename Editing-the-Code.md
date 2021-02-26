The code of the game `code.bin` is written in ARM assembly with Little-endian encoding.  
  
You can convert the code using [ctr-elf2](https://github.com/NWPlayer123/ctr-elf2) to `code.elf` and disassemble it using [IDA](https://www.hex-rays.com/products/ida/).  
With Luma's [Debugger](https://github.com/LumaTeam/Luma3DS/wiki/Rosalina#gdb-stub) you can debug the code using Remote GDB.  
The tool for editing the code is a Hex Editor. I recommend [HxD](https://mh-nexus.de/en/hxd/).

### Disassembly
To disassemble the `code.bin` file with IDA do the following.
  * Convert `code.bin` to `code.elf`
    * Install [Python 2.7](https://www.python.org/downloads/release/python-2718/)
    * Download [make_elf.py](https://raw.githubusercontent.com/NWPlayer123/ctr-elf2/master/make_elf.py) from ctr-elf2
    * Place `make_elf.py` inside a folder (e.g. `DQM2-IDA`)
    * Copy `ExtractedHeaderFS.bin` to that folder and name it `exh.bin` (e.g. `DQM2-IDA/exh.bin`)
    * Copy `ExtractedExeFS/code.bin` to the foder `ExeFS` inside that folder (e.g. `DQM2-IDA/ExeFS/code.bin`)
    * Open the command line and run the script (e.g. `py -2 make_elf.py`)
 * Debug using IDA
    * Install and Open IDA
    * Choose `New` and select `code.elf`
    * Wait until IDA completes the analysis

### Edit
To edit the code open the Hex Editor, edit the bytes and save the file.
