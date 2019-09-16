The files are read in Little Endian; the least significant byte is ordered first and the most significant byte last. Basically, something like 10 20 30 40 is written as 40 30 20 10 in Little Endian.

# Requirements
* A hex editor like [HxD](https://mh-nexus.de/en/hxd/)
* [INFO0.bin](https://github.com/three-houses-research-team/Throne-of-Knowledge/blob/master/INFO0.bin) (1.02)
* [INFO2.bin](https://github.com/three-houses-research-team/Throne-of-Knowledge/blob/master/INFO2.bin) (1.02)
* Latest update installed

Both files can be found in the update.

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
    <td>Index of file being patched/overriden</td>
  </tr>
  <tr>
    <td>0x09</td>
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
    <td>0x020</td>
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
    <td>Number of entries. If an entry was deleted or added, game will crash on titlescreen
  </tr>
  <tr>
    <td>0x08</td>
    <td>0x08</td>
    <td>Unknown</td>
  </tr>
</table>

# Guide
(If you edited a file from the update and didn't add anything, you don't need to touch the INFO0.bin or the INFO2.bin and can skip to step)
1. With your edited file that you are going to inject into the game, open up the INFO0.bin in a hex editor and make a new file. In the new file, add 0x20 bytes of 0 or copy and paste [this](https://raw.githubusercontent.com/three-houses-research-team/Throne-of-Knowledge/master/Entry_Template).
2. At offset 0x00 of the new file, write the index number of the file you are going to inject in hex. If you don't know how, google hex to decimal. Because the file is read in Little Endian, you have to write the hex value from right to left. 

**For example: I want to inject file 5060.bin. 5060 to hex is 13 C4. I would write it as C4 13 at offset 0x00 because the file is read in Little Endian.**

3. At offset 0x09 of the new file, write the file size of the file you are going to inject in hex. Open up the file you're going to inject in your hex editor and do ctrl+a. In HxD at the bottom bar, there is a a section called Length(h):. That is the file size of your file in hex. Once again, write the file size at 0x09 and 0x10 from right to left.
4. Skip 0x18-0x1F and leave as 0.
5. Now, place your edited file in a new folder with the name of the folder of the update with where the INFO.bins came from.
6. At the end of the entry, paste rom:/XXX/file.ext (XXX being the folder name containing your file you are going to inject and file being the file name with the extension) as a text string or in the decoded text section of HxD (The reason for the root being rom is because the microSD card will be mounted as the rom when applying the patches to the game). To finish, add 0's until offset 0x1F to make the entry 0x120 bytes.
7. Copy the entire entry of the new file, and at the end of the INFO0.bin, paste the entry.
8. Repeat as necessary, if you are going to add more files.
9. Save the INFO0.bin in the folder containing the files you are going to inject.
10. Open INFO2.bin in your hex editor, and at offset 0x00, change the number of entries. Remember, you read it from right to left. So, if it says 32 01 00 00 00 00 00 00, you read it as 01 32. Convert that byte string to decimal and add the number of entries you added to that number. Convert that new number to hex. You can google decimal to google, if you don't know how. Paste that new value in offset 0x00 and save the INFO2.bin in the folder containing your INFO0.bin and files you are going to inject.
11. On your microSD card, paste the folder containing the folder with the files you are going to inject and the INFO0.bin and INFO2.bin in sd:/atmosphere/titles/010055d009f78000/, and you should see your edits.
