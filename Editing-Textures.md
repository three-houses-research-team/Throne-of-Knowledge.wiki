# Tools
* [G1Tool](https://github.com/three-houses-research-team/G1Tool/releases) (Credits: Raytwo)
* [[Texture Convert] LINKDATA导入导出工具-0.430](https://www.dropbox.com/s/5kf72o1jgpeax0x/%5BTexture%20Convert%5D%20LINKDATA%E5%AF%BC%E5%85%A5%E5%AF%BC%E5%87%BA%E5%B7%A5%E5%85%B7-0.430.7z?dl=0) (Credits: tianmuxia)
* An image editor that can view .dds files with at most DX10+ compression.
  * GIMP 2.10.12+
  * Photoshop
     * [Intel® Texture Works Plugin](https://software.intel.com/en-us/articles/intel-texture-works-plugin)
     * [NVIDIA Texture Tools](https://developer.nvidia.com/nvidia-texture-tools-adobe-photoshop)
  * Paint.NET 4.2.2+
     * [(Lower versions) DDS FileType Plus](https://forums.getpaint.net/topic/111731-dds-filetype-plus-2019-05-29/)

# Guide

## Exporting Textures (.dds)
In the **[Texture Convert] LINKDATA导入导出工具-0.430** folder, drag and drop the desired file onto the **Export.bat** batch script. A new folder with the file's filename should be created with .dds files.

## Importing Textures (.dds)
In the **[Texture Convert] LINKDATA导入导出工具-0.430** folder, run the **Import.bat** batch script. Drop the original file onto the command prompt, and press enter. Drop the folder containing the .dds files and press enter. The file should now have the edits.

## Image Editors 

### GIMP
<table>
  <tr>
    <th>Filename</th>
    <th>Compression Type</th>
    <th>Format</th>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT1.dds</td>
    <td>BC1 / DXT1</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT3.dds</td>
    <td>BC2 / DXT3</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT5.dds</td>
    <td>BC3 / DXT5</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-ARGB.dds</td>
    <td>None</td>
    <td>ABGR8</td>
  </tr>
</table>

1. Open up the dds file you want to edit. On load, a ```Load DDS``` dialog will pop up. Untick ```Load mipmaps``` and click the ```OK``` button.

2. Once done editing, click ```File > Export As```. In the ```Export Image``` dialog, export the image as a dds file. In the ```Export as DDS``` dialog, click the ```Compression:``` dropdown list and select the compression and format based on the table above. Click the ```Mipmaps``` dropdown list and select ```Generate mipmaps```.

3. Once finished, click the ```Export``` button.

### Photoshop

<table>
  <tr>
    <th>Filename</th>
    <th>Compression Type</th>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT1.dds</td>
    <td>DXT1 ARGB 4 bpp | 1 bit alpha</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT3.dds</td>
    <td>DXT3 ARGB 8 bpp | explicit alpha</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT5.dds</td>
    <td>DXT5 ARGB 8 bpp | interpolated alpha</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-ARGB.dds</td>
    <td>8.8.8.8 ARGB 32 bpp | unsigned</td>
  </tr>
</table>

1. Open up the dds file you want to edit. In the ```Load Options``` dialog menu, if it has a checkbox that says ```Load mip-maps into separate layer```, remember that. Do not toggle any of the checkboxes and click the ```OK``` button. 

2. Once done editing, click ```File > Save As```. In the ```Save As``` dialog, click the ```Save as type:``` dropdown list and click ```D3D/DDS (*.DDS; *.DDS)``` and NOT  ```Intel® Texture Works (*.DDS; *.DDS)```. 

3. In the ```NVIDIA dds Format``` dialog, click the dropdown list in the same row as the ```Save``` and ```Cancel``` button. Select the compression type based on the table above. In the ```Mip Map Generation``` section, if there was a checkbox that says ```Load mip-maps into separate layer``` in step 2, select ```Generate MIP maps```. If there wasn't, select ```No MIP maps```. 

4. Once finished, click the ```Save``` button.

### Paint.NET
<table>
  <tr>
    <th>Filename</th>
    <th>Compression Type</th>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT1.dds</td>
    <td>BC1 (Linear, DXT1)</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT3.dds</td>
    <td>BC2 (Linear, DXT3)</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-DXT5.dds</td>
    <td>BC3 (Linear, DXT5)</td>
  </tr>
  <tr>
    <td>XXXXX_XXXXXX-ARGB.dds</td>
    <td>R8G8B8A8 (Linear, A8B8G8R8)</td>
  </tr>
</table>

1. Open up the dds file you want to edit.

2. Once done editing, click ```File > Save As```. In the ```Save As``` dialog, click the ```Save as type:``` dropdown list and click ```DirectDraw Surface (DDS)(*.dds)```.

3. In the ``Save Configuration`` dialog, under ``Settings``, click the dropdown list and select the compression type based on the table above.

4. In the ``Save Configuration`` dialog, under ``Additional Options``, tick ``Tick Generate Mip Maps``.

5. Once finished, click the ``OK`` button.