# Requirements

* [Python 3.7.4](https://www.python.org/downloads/)
* [Patch Folder](https://www.dropbox.com/s/h9xhoj7ygk33kgk/Patch.rar?dl=0) Credits: 3096
* [INFO0.bin](https://github.com/three-houses-research-team/Throne-of-Knowledge/blob/master/INFO0.bin) (1.02)
* [INFO2.bin](https://github.com/three-houses-research-team/Throne-of-Knowledge/blob/master/INFO2.bin) (1.02)
* Latest game update installed

## Note

Your mod files can have any name, but the index number **MUST** be the first that comes in the file name and not altered, unless doing intentional swaps, testing, etc of similar nature. You can separate the index number of the file with any character besides a number.

# Guide


1. In the **Patch** folder, run command prompt by clicking the directory bar in Windows Explorer. Type ```cmd``` and press enter. Type 

2. You can download the **INFO0.bin** and **INFO2.bin** in [**Requirements**](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/(Script)-Patching#requirements-script), or from the patch folder of the latest update.

3. In the **original_patches** folder, rename the patch folder to match the patch folder of the latest update, which is ```patch2``` for update 1.02.

4. Copy **INFO0.bin** and **INFO2.bin** to the patch folder of **original_patches**.

5. Copy your mods you wish to patch to the game to the **mods** folder of the **romfs folder**. (If the file(s) you edited but not have added bytes to exists in the update or an edited INFO0.bin contains the file's filepath, put it in the mods folder as well. If you did add bytes, follow step 3 of [**(Manual) Patching**](https://github.com/three-houses-research-team/Throne-of-Knowledge/wiki/(Manual)-Patching).

6. In the **Patch** folder, run command prompt by clicking the directory bar in Windows Explorer. Type ```cmd``` and press enter. Type ```pack_info.py``` into the command prompt. If you have another version of python installed, type ```py -3 pack_info.py``` instead.

7. Copy eveything inside the **romfs** folder to ```\atmosphere\titles\010055D009F78000\romfs``` on your microSD card.

**IMPORTANT: If you deleted a file in your mods folder and run **pack_info.py**, that file will not be added to the INFO0.bin and will not show up in the game.**
