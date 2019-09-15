Files are read in Big Endian; a byte string is ordered and read from last byte to first byte.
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
    <td>Index of file being patched/overriden.</td>
  </tr>
  <tr>
    <td>0x09</td>
    <td>0x08</td>
    <td>Uncompressed size (bytes) of file.</td>
  </tr>
  <tr>
    <td>0x010</td>
    <td>0x08</td>
    <td>Compressed size (bytes) of file.</td>
  </tr>
  <tr>
    <td>0x018</td>
    <td>0x08</td>
    <td>Specify if the file is compressed. </td>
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
    <td>0x04</td>
    <td>Number of entries. If an entry was deleted or added, game will crash on titlescreen. <b>Important to update.</b>
  </tr>
  <tr>
    <td>0x08</td>
    <td>0x01</td>
    <td>Unknown. Probably related to INFO0.BIN</td>
  </tr>
</table>
