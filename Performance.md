UltraGrid Performance
=====================

This site contains the results of performance tests of [UltraGrid](/UltraGrid).

End-to-End Latency
------------------

The following table compares performance of individual cards. The results are measured as end-to-end frame-delay, i.e. the number of frames sent before the reciever outputs the original frame.

### Linux

**Setup:**

-   Testing machine: **hd2**
-   Reference machine: **hd4** with BlackMagic Decklink HD Extreme
-   For the test, we used 1080i HD video at 29.97Fps.

| Card                              | send                   | recieve                |
|-----------------------------------|------------------------|------------------------|
| DVS Centaurus II                  |  5    |  3    |
| BlackMagic DeckLink HD Extreme    |  3.75 |  3.75 |
| BlackMagic DeckLink 4K Extreme    |  3.5  |  3    |
| BlackMagic Decklink Quad          |  4.5  |  4    |
| BlackMagic Decklink Intensity PRO |  4.5  |  4    |
| BlackMagic Decklink Intensity     |  4.5  |  4.5  |
| Deltacast 3G                      |  4.5  |  3    |
| OpenGL                            |  -    |  2.5  |
||

### MacOS X

**Setup:**

-   Testing machine: **hd7**
-   Reference machine: **hd4** with BlackMagic Decklink HD Extreme
-   For the test, we used 1080i HD video at 29.97Fps.

| Card                         | send                  | recieve                |
|------------------------------|-----------------------|------------------------|
| AJA Kona 3G                  |  4   |  3.5  |
| DeckLink HD Pro (Quicktime)  |  4.5 |  5.5  |
| DeckLink HD Pro (native API) |  4.5 |  4    |
| OpenGL (with VSync)          |  -   |  2.25 |
| OpenGL (without VSync)       |  -   |  1.75 |
||

### Windows

**Setup:**

-   Testing machine: **hd7**
-   Reference machine: **hd4** with BlackMagic Decklink HD Extreme
-   For the test, we used 1080i HD video at 29.97Fps.

| Card                              | send                  | recieve               |
|-----------------------------------|-----------------------|-----------------------|
| BlackMagic DeckLink HD Extreme    |  4.5 |  3.5 |
| BlackMagic Decklink Quad          |  4.5 |  4   |
| BlackMagic Decklink Intensity PRO |  4.5 |  3.5 |
| BlackMagic Decklink Intensity     |  4.5 |  4   |
| Deltacast 3G                      |  4   |  3   |
||

Compression
-----------

### Performance

Here you can see the performance of individual compression modules (encoding). For the measurement purposes, we used machine **hd2** running Ubuntu as receiver and **hd7** as sender. We used Decklink HD Extreme as grabbing cards on both sides. We used a 4k video with increasing framerate to pin down the biggest achievable that still offers fluent video experience.

<table>
<caption><strong>UYVY, 8bit</strong></caption>
<thead>
<tr class="header">
<th><p>module</p></th>
<th><p>2k</p></th>
<th><p>4k</p></th>
<th><p>Content</p></th>
<th><p>HW</p></th>
<th><p>version</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><strong>RTDXT:DXT1</strong></p></td>
<td><p> 150 Fps</p></td>
<td><p> 52 Fps</p></td>
</tr>
<tr class="even">
<td><p><strong>RTDXT:DXT5_YCoCg</strong></p></td>
<td><p> 110 Fps</p></td>
<td><p> 38 Fps</p></td>
</tr>
<tr class="odd">
<td><p><strong>cuda_DXT</strong></p></td>
<td><p> 280 Fps</p></td>
<td><p> 80 Fps</p></td>
</tr>
<tr class="even">
<td><p><strong>libavcodec:codec=H.264</strong></p></td>
<td><p> 50 Fps</p></td>
<td><p> 16 Fps</p></td>
</tr>
<tr class="odd">
<td><p><strong>libavcodec:codec=H.264</strong></p></td>
<td><p></p></td>
<td><p> 43 Fps</p></td>
<td><p>New Zeland 4K</p></td>
<td><p>Intel i7-4960X</p></td>
</tr>
<tr class="even">
<td><p><strong>libavcodec:codec=H.264</strong></p></td>
<td><p></p></td>
<td><p> 32 Fps</p></td>
<td><p>New Zeland 4K</p></td>
<td><p>Intel i7-980X</p></td>
</tr>
<tr class="odd">
<td><p><strong>libavcodec:codec=VP8</strong></p></td>
<td><p></p></td>
<td><p> 28 Fps</p></td>
<td><p>New Zeland 4K</p></td>
<td><p>Intel i7-4960X</p></td>
</tr>
<tr class="even">
<td><p><strong>libavcodec:codec=MJPEG</strong></p></td>
<td><p></p></td>
<td><p> 65 Fps</p></td>
<td><p>New Zeland 4K</p></td>
<td><p>Intel i7-4960X</p></td>
</tr>
<tr class="odd">
<td><p><strong>JPEG:90</strong></p></td>
<td><p> 170 Fps</p></td>
<td><p> 45 Fps</p></td>
</tr>
<tr class="even">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 150 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>kypowall0 (i7-4770S, NV GTX 980, 4x8G DDR3@1600)</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="odd">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 137 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>hd12 (i7-4960X, 32 GB 1866 MHz DDR3, NV GTX 960)</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="even">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 157 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>i7-5960X, DDR4@2166, NV GTX 960</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="odd">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 201 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>i7-5960X, DDR4@2166, GeForce GTX Titan Black</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="even">
<td><p><strong>JPEG:90:8</strong></p></td>
<td></td>
<td><p> 207 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>i7-5960X, DDR4@2166, GeForce GTX Titan Black</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="odd">
<td><p><strong>JPEG:90:16</strong></p></td>
<td></td>
<td><p> 200 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>i7-5960X, DDR4@2166, GeForce GTX Titan Black</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="even">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 178 + 146 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>i7-5960X, DDR4@2166, GeForce GTX Titan Black + NV 960</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="odd">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 92 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>bunny(2x Xeon E5-2660 v2, DDR3@1.6Ghz, GeForce GTX Titan)</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="even">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 96 + 96 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>bunny(2x Xeon E5-2660 v2, DDR3@1.6Ghz, 2 x GeForce GTX Titan)<br />
(utilization of both cards around 50%,<br />
the same in previous case)</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
<tr class="odd">
<td><p><strong>JPEG:90</strong></p></td>
<td></td>
<td><p> 130 Fps</p></td>
<td><p>NZ (frame 2500)</p></td>
<td><p>hdd1(i7-4930K, 780Ti,2x4GB DDR3@1333)</p></td>
<td><p>UG v1.3-140-g08dba83</p></td>
</tr>
</tbody>
</table>

### Latency

We also measured the latency added by the compression modules. For the tests 1080p@30fps was used, compressing at [[**hd7**|UltraGrid_Testbed#hd7]]running Ubuntu and decompression done by **hd2**

| module           | end-to-end latency                |
|------------------|-----------------------------------|
| **uncompressed** |  3.75            |
| **cuda_dxt**     |  3.75 (**+0**)   |
| **RTDXT:DXT1**   |  6 (**+2**)      |
| **RTDXT:DXT5**   |  5.5 (**+1.75**) |
| **JPEG:90:0**    |  4 (**+0.25**)   |
| **JPEG:97:0**    |  4 (**+0.25**)   |
| **H.264**        |  5 (**+1.25**)   |
||

Bandwidth
---------

Here you can see the measured bandwidth including overhead with 9000B Ethernet frames. Uncompressed signal was 8-bit YUV422.

| module           | 1080i@30                  | 2k@30                      | 4k (4096 × 2160)@25fps     |
|------------------|---------------------------|----------------------------|----------------------------|
| **uncompressed** |  980 Mbps |  1504 Mbps |  3489 Mbps |
| **DXT1**         |  245 Mbps |  376 Mbps  |  870 Mbps  |
| **DXT5 YCoCg**   |  489 Mbps |  752 Mbps  |  - Mbps    |
| **JPEG:90**      |  80 Mbps  |  85 Mbps   |  160 Mbps  |
| **H.264**        |  22 Mbps  |  22 Mbps   |  60 Mbps   |
||

