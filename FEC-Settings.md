Forward Error Correction
------------------------

FEC can be turned on on sender, while recognized automatically with receiver. All schemes can be used for video while first one (multiplied stream) is eligible also for audio.

For high-bitrate video (uncompressed, JPEG, DXT) it is usually a good idea to use LDGM. For lower bitrate video (H.264/HEVC) it is advisable to use Reed-Solomon.

### Interleaved multiplied stream

Turned on by

`uv ... `**`-f`` ``mult:3`**

where **3** is multiplying factor, so video streams goes three-times.

### LDGM

There are more possibilities to control properties of LDGM:

-   the most straightforward one is to provide it with expected maximal loss in percent:

`uv ... `**`-f`` ``LDGM:`<max_loss>`%`**

<max_loss> is maximal expected loss. UltraGrid will try to select appropriate LDGM configuration with respect to your predefined loss. You can look at messages to see how successful the lookup has been.

-   If you are aware of LDGM scheme, you can set its properties directly. The syntax is:

`uv ... `**`-f`` ``LDGM:`<k>`:`<m>`:`<c>**

Where <k> is matrix width, <m> matrix height and <c> number of ones per column.

-   Last possibility is not to specify anything:

`uv ... `**`-f`` ``LDGM`**

In that case, static predefined values are used. Note that this way is useful only in some cases. It has 3/4 redundancy.

#### Selecting encoding device

By default, CPU is used to compute LDGM parity. This is usually sufficient for lower bitstream (up to uncompressed HD). However, its performance falls behind with higher bitrates. In that case, CUDA implementation of LDGM should be used:

`uv -f LDGM `**`--ldgm-device`` ``GPU`**` -t `<capture>` `<receiver>` # sets encoding of LDGM on GPU`

In a similar way you can set decoding of LDGM on GPU

`uv -d gl `**`--ldgm-device`` ``GPU`**` `<sender>

If you want to set explicitly that encoding/decoding should be performed on CPU (default), you can use option:

`uv --ldgm-device `**`CPU`**

### Reed–Solomon

For streams with lower bitrate (eg. H.264) it is more useful to use Reed-Solomon error correction codes. Usage:

`uv -f rs -t `<capture>` -c libavcodec:codec=H.264`

uses Reed-Solomon with default parameters, you can also specify parameters of RS directly with following syntax:

`uv -f rs`**`:k:n`**

-   k is the count of source symbols
-   n is count of generated symbols (source + parity)
-   k/n gives code ratio of the scheme, k around 200 is recommended because both k and n shouldn't exceed 255

Therefore, following command causes the use of 200 symbols plus 50 redundant symbols per frame (25% redundancy):

`uv -f rs`**`:200:250`**` -t `<capture>` -c libavcodec:codec=H.264`
