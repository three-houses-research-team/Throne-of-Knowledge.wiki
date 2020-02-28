**Note: Model editing is very beta and limited in its scope at the moment**

## Tools
* [FETH Model Tools](https://cdn.discordapp.com/attachments/604337130650730498/681555292676554834/FETH_Model_Tools.zip) (Credits: Dimy & vagonumero13)
* [Blender](https://www.blender.org/)


## Guide
-drag and drop g1m file on 1.exe to convert triangle strip to triangles. Output will be a new g1m, with all necessary fields replaced.

-drag the latter on 2.exe (vago's tool). A folder will be created with .ib/.vb file (one per submesh). These can be imported and modified in Blender using the plugin found in the zip

-once done with the modifications drag the g1m on 3.exe. It will repack the .ib/.vb files to modify the g1m with the blender edits

-3.exe will put DX11 as a platform. So just drag and drop the final g1m to 4.exe to change that.
This g1m will then be importable in FETH. Can probably be combined with G1T edits as long as you mess with the material section for the g1m. If you want to swap outfits or something like that weight transfer should give good enough results.
