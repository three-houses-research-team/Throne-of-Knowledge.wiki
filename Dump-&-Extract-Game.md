# Dump Game
## Requirements

[nxdumptool v1.1.4](https://github.com/DarkMatterCore/nxdumptool/releases) Credit: DarkMatterCore

[nsp-nca-xci to layeredfs](https://gbatemp.net/threads/extract-nsp-nca-xci-update-all-in-one-tool-for-layeredfs.511156/page-7#post-8735685) Credit: Assasin1990

The game and first update installed
***
    
    1. Download and put the nxdumptool.nro in your **switch** folder in your SD card.

    2. Load up your switch in your CFW and open your Album while holding R then select nxdumptool.

    3. In nxdumptool select **Dump SD card / eMMC (NANDUSER) content**. Then, press Y.

    4. Select **010055D009F78800 v65536 (0.0.1.0) (Update)**. Then start NSP dump process.

    5. Once the process has finished, exit out to home screen and completely turn off your switch and eject your SD card.

    6. Find your .nsp file you dumped and put it somewhere easy to find on your computer.

    7. Open up **NSP-NCA-XCI to Layeredfs** and type in the numbers in this order: 2 > 5 > drag and drop nsp file.

# Extract Game Files
##  **Requirements**
* [Python 2.7](https://www.python.org/download/releases/2.7/)

* [Extract.7z](https://www.dropbox.com/s/c2d3m7b7lell3ba/Extract.7z?dl=0) (Credits: SciresM)

* Extracted game romfs
***
1. Create a new folder with any desired name with only **data0.bin** and **data1.bin**. Extract **Extract.7z**, and move all its files to the directory with only **data0.bin** and **data1.bin**.

2. Run the **Runme.bat** batch script, and wait until the console has terminated.

3. In the **out** folder is the extracted game files.