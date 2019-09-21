# Requirements (Script)

* [Pack_INFO.py](https://github.com/3096/three-houses-scripts) Credit:3096

* Your Mods, INFO0.bin & INFO2.bin and the update files.

* [Python 3.7.4](https://www.python.org/downloads/)

***
## Note

_You can name your modded file whatever you like as long as it starts with the **Index number** and any spaces are filled with_ **”_”**

_Example:_ _**3620_BylethM_hair_recolor.bin.gz**_

***

### Guide (Script)

1. With all in hand, make a new folder to hold your Pack_INFO.py, mods, INFO0.bin and INFO2.bin.

2. In the folder run the **pack_INFO.py** once, and it'll make all the folders you need.
   After you run it there will be a folder named **"original_patches"**. Inside the folder, make a folder 
   named either **"patch1"** or **"patch2"** depending on which update you're using. Then drop your **INFO0 
   and INFO2** into your **patch1/2 folder**.


3. Back to where your python script is, there should be a folder named romfs. Open it and navigate to the 
   mods folder and insert any **new mod files** that aren't included in either of the updates in there. 
   Wherever you have stored or downloaded the extracted update files, copy and paste the patch1/2 folder 
   from it into the mods folder. 
   
   **If the file you edited exists in an update, have it named the same as the update file and put it in 
   the correct directory as the original.**


4. Run the **pack_INFO.py** and wait for it to finish. When it's done take the entirety of the romfs folder 
   and copy-paste it inside your title id folder on your microSD card: 
   **"\atmosphere\titles\010055D009F78000\romfs**

**IMPORTANT:** Make sure you don’t remove/delete your mods from the **mods folder** unless you do not want a mod as an entry in your **INFO0** when you run the script.