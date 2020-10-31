The code of the game `code.bin` is written in ARM assembly with Little-endian encoding.  
  
You can convert the code using [ctr-elf2](https://github.com/NWPlayer123/ctr-elf2) to `code.elf` and disassemble it using [IDA](https://www.hex-rays.com/products/ida/).  
With Luma's [Debugger](https://github.com/LumaTeam/Luma3DS/wiki/Rosalina#gdb-stub) you can debug the code using Remote GDB.  
The tool for editing the code is a Hex Editor. I recommend [HxD](https://mh-nexus.de/en/hxd/).

Navigation:
  1. [Diassembly](#disassembly)
  2. [Edit](#edit)
  3. [Modifications](#modifications)
     1. [Dialogue Buffer](#dialogue-buffer)
     2. [Item Sack Buffer](#item-sack-buffer)
     3. [Main Character Names](#main-character-names)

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

-----

### Modifications
#### Dialogue Buffer
The original code only allows you to render up to ~60 characters of text in dialogue boxes.  
To fix this the following modifications change the buffer address by 0x8000 bytes and set the buffer size to 0x800 (for 256 characters).
<table><thead>
<tr><th colspan=2>Address</th><th rowspan=2>Original Bytes</th><th rowspan=2>Edited Bytes</th></tr>
<tr><th>v1.0</th><th>v1.1</th></tr>
</thead><tbody>
<tr><td><code>0x100E0</code></td><td><code>0x10770</code></td><td><code>00 10 A0 E1 08 10 85 E5 42</code></td><td><code>02 09 80 E2 02 6B A0 E3 41</code></td></tr>
</tbody></table>

#### Item Sack Buffer
With the original code the have value for items in the item sack changed if the itemname was 15 to 20 characters long.  
If the name was longer than 21 characters the name itself was displayed incorrectly as well.  
To fix this the following modifications change the buffer address and size.
<table><thead>
<tr><th colspan=2>Address</th><th rowspan=2>Original Bytes</th><th rowspan=2>Edited Bytes</th></tr>
<tr><th>v1.0</th><th>v1.1</th></tr>
</thead><tbody>
<tr><td><code>0x498A50</code></td><td><code>0x49A1C4</code></td><td><code>08 10 8D E2</code></td><td><code>12 1C 4D E2</code></td></tr>
<tr><td><code>0x498A9C</code></td><td><code>0x49A210</code></td><td><code>08 00 8D E2</code></td><td><code>12 0C 4D E2</code></td></tr>
<tr><td><code>0x498AA8</code></td><td><code>0x49A21C</code></td><td><code>08 10 8D E2</code></td><td><code>12 1C 4D E2</code></td></tr>
</tbody></table>

#### Main Character Names
The names for イル (Iru → Tara) and ルカ (Ruka/Luca → Cobi) are defined inside the code.  
This affects [a)](#a-default-name) the default name of the main character when starting a new adventure and [b)](#b-dialogue-name) the name shown when talking to the them.  
To fix this the modifications in [a)](#a-default-name) change the default name and the modifications in [b)](#b-dialogue-name) load the name from the position in [a)](#a-default-name) instead of using the hardcoded names. So changing the names in [a)](#a-default-name) will change the names for [b)](#b-dialogue-name) as well.

##### a) Default Name
The names are encoded with the same table used for `.binJ` and `.e` files (see [BinJ Editor/Decoding Tables](https://github.com/Ich73/BinJEditor/wiki/Decoding-Tables)).
<table><thead>
<tr><th colspan=2>Address</th><th rowspan=2>Original Bytes</th><th rowspan=2>Edited Bytes</th><th rowspan=2>Comment</tr>
<tr><th>v1.0</th><th>v1.1</th></tr>
</thead><tbody>
<tr><td><code>0x56D0FC</code></td><td><code>0x56E0CC</code></td><td><code>A8 D7 00 00 00 00 ...</code></td><td><code>20 27 38 27 00 00 ...</code></td><td>イル (Iru) → Tara</td></tr>
<tr><td><code>0x56D118</code></td><td><code>0x56E0E8</code></td><td><code>D7 B0 00 00 00 00 ...</code></td><td><code>0F 35 28 2F 00 00 ...</code></td><td>ルカ (Ruka/Luca) → Cobi</td></tr>
</tbody></table>

##### b) Dialogue Name
<table><thead>
<tr><th colspan=2>Address</th><th rowspan=2>Original Bytes</th><th rowspan=2>Edited Bytes</th></tr>
<tr><th>v1.0</th><th>v1.1</th></tr>
</thead><tbody>
<tr><td><code>0x20B80C</code></td><td><code>0x20C7D8</code></td><td><code>04 10 8D E2</code></td><td><code>04 10 9D E5</code></td></tr>
<tr><td><code>0x20B814</code></td><td><code>0x20C7E0</code></td><td><code>0D 10 A0 E1</code></td><td><code>00 10 1D E5</code></td></tr>
<tr><td><code>0x20B860</code></td><td><code>0x20C82C</code></td><td><code>A8 D7 E3 1B D7 B0 E3 1B</code></td><td><code>FC D0 66 00 18 D1 66 00</code></td></tr>
</tbody></table>
