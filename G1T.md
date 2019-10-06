## Info
G1T are containers that contain textures.

## Tools
* [G1Tool](https://github.com/three-houses-research-team/G1Tool/releases) (G1T Viewer + PNG Exporter) (Credits: Raytwo)
* [[Texture Convert] LINKDATA导入导出工具-0.430](https://www.dropbox.com/s/l787alrxzwce4vp/%5BTexture%20Convert%5D%20LINKDATA%E5%AF%BC%E5%85%A5%E5%AF%BC%E5%87%BA%E5%B7%A5%E5%85%B7-0.430.rar?dl=0) (Credits: tianmuxia)
* A photo editor that can view .dds files with at most DX10+ compression.
  * Photoshop
     * [Intel® Texture Works Plugin](https://software.intel.com/en-us/articles/intel-texture-works-plugin)
     * [NVIDIA Texture Tools](https://developer.nvidia.com/nvidia-texture-tools-adobe-photoshop)
  * Paint.net
     * [DDS FileType Plus](https://forums.getpaint.net/topic/111731-dds-filetype-plus-2019-05-29/)


## How To Edit G1Ts (Photoshop)

1. In the **[Texture Convert] LINKDATA导入导出工具-0.430** folder, run ```g1t_to_dds.cmd```. Drop the desired g1t file onto the command prompt and press enter three times. A new folder with the g1t's filename should be in the same directory now with dds files.

2. Run photoshop and open up the desired dds file you want to edit. Once done editing, click ```File > Save As```. In the ```Save As``` dialog, click the ```Save as type:``` dropdown menu and click ```D3D/DDS (*.DDS; *.DDS)``` and NOT  ```Intel® Texture Works (*.DDS; *.DDS)```. 

3. In the ```NVIDIA dds Format``` dialog, click the dropdown menu in the same row as the ```Save``` and ```Cancel``` button. Look at the filename of the dds file you are editing, and it should be formatted like ```XXXXX_XXXXXX-YYYY.dds``` with ```XXXXX_XXXXXX``` being the index number and ```YYYY``` being the compression type. Find the compression type of the dds file in the dropdown menu and select it. Press the ```Save``` button.

4. In the **[Texture Convert] LINKDATA导入导出工具-0.430** folder, run ```dds_to_g1t.cmd```. Drop the original g1t file onto the command prompt and press enter. Drop the folder containing the dds files and press enter. Press enter to confirm. The g1t file should now have the edits.