The files are read in Little Endian; the least significant byte is ordered first and the most significant byte last. Basically, something like 10 20 30 40 is written. 
as 40 30 20 10 in Little Endian.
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
    <td>0x010</td>
    <td>0x08</td>
    <td>Compressed size (bytes) of file</td>
  </tr>
  <tr>
    <td>0x018</td>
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
    <td>Number of entries in INFO0. If an entry was deleted or added, game will crash on titlescreen
  </tr>
  <tr>
    <td>0x08</td>
    <td>0x08</td>
    <td>Number of entries in INFO1.</td>
  </tr>
</table>

# Guide
