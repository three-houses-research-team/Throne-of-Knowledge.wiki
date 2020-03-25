# CFW
* If your switch can boot into CFW, you can skip to the [next section](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Dump-&-Extract-Game#dump-game)
* Else, follow this [guide](https://nh-server.github.io/switch-guide/)

# Dump Game
## Requirements

* [nxdumptool](https://github.com/DarkMatterCore/nxdumptool/releases) (Credits: DarkMatterCore)

* [hactool](https://github.com/SciresM/hactool/releases) (Credits: SciresM)


## Guide
1. Move **nxdumptool.nro** to the **switch** folder in your microSD card.

2. Load into CFW on your switch and open the album app while holding R to open **nxdumptool**.

3. In **nxdumptool**
   * If it's the gamecart version select ``Dump gamecard content`` and select Fire Emblem: Three Houses.
   * If it's the eShop version select ``Dump SD card / eMMC (NANDUSER) content`` and select Fire Emblem: Three Houses.

4. Select ``NSP dump``, and if prompted, select "Dump base application NSP".

5. Copy the NSP from your microSD card to the hactool folder. In the hactool folder, click the address bar and type ``cmd`` and press enter. In the command prompt window, type ``hactool -t pfs0 [NSP filepath] --outdir [output folder]`` with [NSP filepath] being the filepath of the NSP and [output folder] the folder that will contain the NCA files.

# Extract RomFS & ExeFS of Base Game
##  **Requirements**
* [hactool](https://github.com/SciresM/hactool/releases) (Credits: SciresM)

* [Python 2.7](https://www.python.org/download/releases/2.7/)

* [Extract.7z](https://www.dropbox.com/s/c2d3m7b7lell3ba/Extract.7z?dl=0) (Credits: SciresM for extractIndexNum.py)

* [Encryption Keys](https://github.com/shchmue/Lockpick_RCM) (Credits: shchmue)
***
## Guide

**Note: If there is a tik file in the [output folder], open up the file in a hex editor and go to offset 0x180 and copy 16 bytes from that position. That hex string is the titlekey and is needed for step 1. If no tik file was in the [output folder], ignore.**

1. **If there wasn't a tik file in the [output folder]**

In the command prompt window, type ``hactool --k [keys] --romfsdir=[romfs] --exefsdir=[exefs] [main NCA filepath]`` with [keys] being the encryption keys file, [romfs] being the folder that will contain the romfs, [exefs] being the folder that will contain the exefs, and [main NCA filepath] being the filepath of the NCA file with the biggest filesize.

1. **If there was a tik file in the [output folder]**

In the command prompt window, type `hactool --k [keys] -titlekey=[titlekey] --romfsdir=[romfs] --exefsdir=[exefs] [main NCA filepath]`` with [keys] being the encryption keys file, [titlekey] being the titlekey hex string, [romfs] being the folder that will contain the romfs, [exefs] being the folder that will contain the exefs, and [main NCA filepath] being the filepath of the NCA file with the biggest filesize.

2. In the [romfs] folder, copy only **data0.bin** and **data1.bin** to a new folder with any desired name. Extract **Extract.7z**, and move all its files to the folder with only **data0.bin** and **data1.bin**. Make sure there are no folders and no other files in that directory other than: **data0.bin, data1.bin, extractIndexNum.py, filelist.csv, Organize_Index.ps1, and Runme.bat**

3. Run the **Runme.bat** batch script, and wait until the console has terminated.

4. In the **out** folder is the extracted game files.

**Note: If you are facing issues, follow these [steps](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/Dump-&-Extract-Game#extract-romfs--exefs-of-dlc) instead.**

Refer to [here](https://docs.google.com/spreadsheets/d/14HT0w3qaRPknzxeHysswVMUfry8J2G_RHY8k48Nmy5w/edit#gid=0) for info on the files.

# Extract RomFS & ExeFS of DLC
* [Python 2.7](https://www.python.org/download/releases/2.7/)

* [extractIndexNum.py](https://raw.githubusercontent.com/three-houses-research-team/Throne-of-Knowledge/master/extractIndexNum.py) (Credits: SciresM)

## Guide
**Note: Open up the file in a hex editor and go to offset 0x180 and copy 16 bytes from that position. That hex string is the titlekey and is needed for step 1.**

1. In the command prompt window, type ``hactool --k [keys] --romfsdir=[romfs] --exefsdir=[exefs] [main NCA filepath]`` with [keys] being the encryption keys file, [romfs] being the folder that will contain the romfs, [exefs] being the folder that will contain the exefs, and [main NCA filepath] being the filepath of the NCA file with the biggest filesize.

2. Open up the tik file in the [romfs] folder in a hex editor and go to offset 0x180 and copy 16 bytes from that position. That hex string is the titlekey and is needed for step 3.

3. In the command prompt window, type `hactool --k [keys] -titlekey=[titlekey] --romfsdir=[romfs] --exefsdir=[exefs] [main NCA filepath]`` with [keys] being the encryption keys file, [titlekey] being the titlekey hex string, [romfs] being the folder that will contain the romfs, [exefs] being the folder that will contain the exefs, and [main NCA filepath] being the filepath of the NCA file with the biggest filesize.

4. In the [romfs] folder, copy only **data0.bin** and **data1.bin** to a new folder with any desired name. Place the **extractIndexNum.py** script in the directory with just **data0.bin** and **data1.bin**.

5. Create a new folder with any desired name in the directory.

6. Run the **extractIndexNum.py** script, and wait until the console has terminated. If you have different versions of python installed. Make sure you have your python configured in your system variables. Refer to [this](https://docs.python.org/2/using/windows.html), if you don't know how to configure. Run a command window in the same directory as **extractIndexNum.py** and type ``py -2 extractIndexNum.py`` and press enter.
***
[Patching](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki#patching-game) 