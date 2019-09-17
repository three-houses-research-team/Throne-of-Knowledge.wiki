# Requirements

* [Pack_INFO.py](https://github.com/3096/three-houses-scripts/blob/master/pack_info.py) Credit: 3096

* Your Mods, INFO0.bin & INFO2.bin

* [Python 3.7.4](https://www.python.org/downloads/)

***
## Note

_You can name your modded file whatever you like as long as it starts with the **Index number** and **”-“** and any spaces are filled with_ **”_”**

_Example:_ _**3620-BylethM_hair_recolor.bin.gz**_

***

### Guide

1. With all in hand, make a new folder to hold your Pack_INFO.py, mods, INFO0.bin and INFO2.bin.

2. In the folder, create a folder named **"original_patches"**. Inside the folder, make a folder named either 
   **"patch1"** or **"patch2"** depending on which update you're using. Then drop your **INFO0 and INFO2** 
   into your **patch1/2 folder**.

3. Go back to where your python script is located and create a folder named **"romfs"**. inside the romfs 
   folder you will want to create a 2 new folders. One named **"mods"**, where you put your mods. And the 
   other a **patch1/2** folder which will be the output directory.

4. Now, back to where your **Pack_INFO.py** is, right click the file and click on **"Edit with IDLE"**.
   From the new window that popped up, on the top click on: **"Run > Run Module..."**. 

5. Wait for it to finish then exit out and go into your **romfs folder > patch1/2.** There should now be 
   your **INFO0.bin** and **INFO2.bin** all packaged and ready to be put in: 
   **"\atmosphere\titles\010055D009F78000\romfs\patch(number)"** located on your MicroSD card. Make sure 
   your mods are in your **patch folder** as well.

**IMPORTANT:** Make sure you don’t remove/delete your mods from the **mods folder** unless you do not want a mod as an entry in your **INFO0**.