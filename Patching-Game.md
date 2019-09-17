The files are read in Little Endian; the least significant byte is ordered first and the most significant byte last. Basically, something like 10 20 30 40 is written as 40 30 20 10 in Little Endian.

# Requirements
* A hex editor like [HxD](https://mh-nexus.de/en/hxd/) (It is assumed you have basic knowledge of reading hex and using a hex editor)
* [INFO0.bin](https://github.com/three-houses-research-team/Throne-of-Knowledge/blob/master/INFO0.bin) (1.02)
* [INFO2.bin](https://github.com/three-houses-research-team/Throne-of-Knowledge/blob/master/INFO2.bin) (1.02)
* Latest game update installed on Switch 

Both files can be found in folder patch2 of the latest update.

# Documentation
## INFO0.BIN
<table>
  <tr>
    <th>Offset Relative To Entry</th>
    <th>Size</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>0x00</td>
    <td>0x08</td>
    <td>Index of file being <b>overriden</b> in data0.bin</td>
  </tr>
  <tr>
    <td>0x08</td>
    <td>0x08</td>
    <td>Uncompressed size (bytes) of file</td>
  </tr>
  <tr>
    <td>0x10</td>
    <td>0x08</td>
    <td>Compressed size (bytes) of file</td>
  </tr>
  <tr>
    <td>0x18</td>
    <td>0x08</td>
    <td>Specify if the file is compressed. This should be kept 0, and the compressed and uncompressed size the same</td>
  </tr>
  <tr>
    <td>0x20</td>
    <td>0x100</td>
    <td>Filepath as text string</td>
  </tr>
</table>

## INFO1.BIN
<table>
  <tr>
    <th>Offset Relative To Entry</th>
    <th>Size</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>0x00</td>
    <td>0x08</td>
    <td>Index of file being <b>added</b> to data0.bin</td>
  </tr>
  <tr>
    <td>0x08</td>
    <td>0x08</td>
    <td>Uncompressed size (bytes) of file</td>
  </tr>
  <tr>
    <td>0x10</td>
    <td>0x08</td>
    <td>Compressed size (bytes) of file</td>
  </tr>
  <tr>
    <td>0x18</td>
    <td>0x08</td>
    <td>Specify if the file is compressed. This should be kept 0, and the compressed and uncompressed size the same</td>
  </tr>
  <tr>
    <td>0x20</td>
    <td>0x100</td>
    <td>Filepath as text string</td>
  </tr>
</table>

## INFO2.BIN
<table>
  <tr>
    <th>Offset</th>
    <th>Size</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>0x00</td>
    <td>0x08</td>
    <td>Number of entries in INFO0.bin. If an entry was deleted or added and value was not updated, game will crash on titlescreen
  </tr>
  <tr>
    <td>0x08</td>
    <td>0x08</td>
    <td>Number of entries in INFO1.bin. If an entry was deleted or added and value was not updated, game will crash on titlescreen</td>
  </tr>
</table>

# Guide To Patching

(If you are patching the game with a file already found in the update or an edited INFO0.bin containing the file's filepath, skip to step 11. Make sure your folder has the edited file(s) and INFO0 AND INFO2.)

1. Place your edited file(s) and INFO0 & INFO2 in a folder with your desired name, preferably the name of the folder that contained INFO0 and INF02, if you are not going to remove the existing entries in INFO0. With your edited file(s) that you are going to inject into the game, open up the INFO0.bin in a hex editor and make a new file. In the new file, add 0x20 bytes of 0 or copy and paste [this](https://raw.githubusercontent.com/three-houses-research-team/Throne-of-Knowledge/master/Entry_Template).
2. At offset 0x00 of the new file, write the index number of the file you are going to inject in hex. Because the file is read in Little Endian, you have to write the hex value from right to left. 

**For example: I want to inject file 5060.bin. 5060 to hex is 13 C4. I would write it as C4 13 at offset 0x00 because the file is read in Little Endian.**

3. At offset 0x09 of the new file, write the file size of the file you are going to inject in hex. Open up the file you are going to inject in your hex editor and do ctrl+a. In HxD at the bottom bar, there is a a section called Length(h):. That is the file size of your file in hex. Once again, write the file size at 0x09 and 0x10 from right to left.
4. Skip 0x18-0x1F and leave value as 0.
6. At the end of the entry, paste rom:/XXX/file.ext (XXX being the folder name containing your file you are going to inject and file being the file name with its extension) as a text string or in the decoded text section of HxD (The reason for the root being rom is because the microSD card will be mounted as the rom when applying the patches to the game). To finish, add 0's until offset 0x1F to make the entry 0x120 bytes.
7. Copy the entire entry of the new file, and at the end of the INFO0.bin, paste the entry.
8. Repeat as necessary, if you are going to add more files.
9. Save the INFO0.bin in the folder containing the file(s) you are going to inject.
10. Open INFO2.bin in your hex editor, and at offset 0x00, change the number of entries. Remember, you read it from right to left. So, if it says 32 01, you read it as 01 32. Convert that byte string to decimal and add the number of entries you added to that number or add regularly in hex. Paste that new value in offset 0x00 and save the INFO2.bin.
11. On your microSD card, paste the folder with your edits in 
sd:/atmosphere/titles/010055d009f78000/.
