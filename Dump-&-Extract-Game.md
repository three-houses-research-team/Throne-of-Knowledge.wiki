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

6. In the [output folder], the main nca's filename is **54104ff3f6939170fad3ca9e9f0240b3.nca**.

# Extract Romfs & Exefs
##  **Requirements**
* [hactool](https://github.com/SciresM/hactool/releases) (Credits: SciresM)

* [Python 2.7](https://www.python.org/download/releases/2.7/)

* [Extract.7z](https://www.dropbox.com/s/c2d3m7b7lell3ba/Extract.7z?dl=0) (Credits: SciresM for extractIndexNum.py)

* [Encryption Keys](https://github.com/shchmue/Lockpick_RCM) (Credits: shchmue)
***
## Guide

1. In the command prompt window, type ``hactool --k [keys] --romfsdir=[romfs] --exefsdir=[exefs] [main NCA filepath]`` with [keys] being the encryption keys file, [main NCA filepath] being the filepath of **54104ff3f6939170fad3ca9e9f0240b3.nca**, [romfs] being the folder that will contain the romfs, and [exefs] being the folder that will contain the exefs.

2. In the [romfs] folder, copy **data0.bin** and **data1.bin** only to a new folder with any desired name. Extract **Extract.7z**, and move all its files to the folder with only **data0.bin** and **data1.bin**. Make sure there are no folders and no other files in that directory other than: **data0.bin, data1.bin, extractIndexNum.py, filelist.csv, Organize_Index.ps1, and Runme.bat**

3. Run the **Runme.bat** batch script, and wait until the console has terminated.

4. In the **out** folder is the extracted game files.

Refer to [here](https://docs.google.com/spreadsheets/d/14HT0w3qaRPknzxeHysswVMUfry8J2G_RHY8k48Nmy5w/edit#gid=0) for info on the files.