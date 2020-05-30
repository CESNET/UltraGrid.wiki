# Table of contents
- [Video compression settings](#video-compression-settings)
  * [Uncompressed video](#uncompressed-video)
  * [DXT Compression](#dxt-compression)
  * [GPUJPEG compression](#gpujpeg-compression)
    + [Sending](#sending)
    + [Receiving](#receiving)
    + [Note on transmit errors](#note-on-transmit-errors)
  * [Libavcodec compressions](#libavcodec-compressions)
    + [H.264](#h264)
      - [10-bit H.264 compression (experimental)](#10-bit-h264-compression-experimental)
    + [HEVC](#hevc)
      - [10-bit HEVC compression (experimental)](#10-bit-hevc-compression-experimental)
    + [Other compressions](#other-compressions)
    + [HW accelerations](#hw-accelerations)
      - [Linux](#linux)
      - [macOS](#macos)
      - [Windows](#windows)
  * [Comprimato J2K](#comprimato-j2k)
    + [J2K encode](#j2k-encode)
    + [J2K decode](#j2k-decode)
  * [Cineform](#cineform)
- [Audio compression settings](#audio-compression-settings)

# Video compression settings

## Uncompressed video

Whenever running UltraGrid with uncompressed video, it is desirable to
use Jumbo frames if possible (see
[here](UltraGrid-FAQ#Determining-max-MTU-size "wikilink")):

`uv -m 8500 <other_parameters> receiver`

This tells UltraGrid to use Jumbo Frames (You have to have Jumbo frames
enabled along the whole path, see Setup how to set it up on endpoints).

## DXT Compression

To compress the video, use the option `-c` with one of the following
parameters

  - `RTDXT:DXT1` - GPU DXT1 compression - decreases bandwidth to 1/4 for
    YUV 4:2:2 or to 1/8 for RGBA
  - `RTDXT:DXT5` - GPU DXT5 YCoCg,a bit more exacting version of DXT,
    with lower compression ratio, but higher quality.
  - `cuda_dxt` - DXT1/DXT5 using CUDA, superior performance than GLSL
    based RTDXT but requires a NVIDIA GPU

The resulting command can be

`uv -t decklink:mode=Hi50:codec=UYVY -c RTDXT:DXT1 192.0.43.10`

  - Sender - Centaurus, 8bit, compressed via RTDXT using DXT5 YCoCg
    compression (*Linux only*)

`uv -t dvs -c RTDXT:DXT5 192.0.43.20`

  - cuda\_dxt, AV Foundation (macOS)

`uv -t avroundation -c cuda_dxt 192.0.43.10`

  - receiver (any platform/GPU)

`uv -d gl`

**Note:** To see preliminaries for RTDXT please see the
[preliminaries](System-Requirements "wikilink") page.

## GPUJPEG compression

### Sending

If you have compiled JPEG support, you can use JPEG compression, eg:

` uv -t decklink -c JPEG  `<receiver>`  # if DeckLink supports format
detection, it can be omitted `

You can also set quality and reset-interval of compression:

` uv -t decklink -c JPEG:80 # <quality>, 80 is default`

Lastly, you can also set CUDA device index, eg:

` uv -t decklink -c JPEG:80 --cuda-device  `<device>

where available devices can be listed with **–cuda-device help**

### Receiving

You do not need any special settings on the receiver. Of course, also
receiver needs to be CUDA-capable and has to have compiled JPEG support.

### Note on transmit errors

Please note that JPEG compression is quite sensitive to transmission
errors (eg. lost packets), so if you use a lossy network, you may want
to use some of [FEC
schemes](Running-UltraGrid#Forward-Error-Checking "wikilink").

## Libavcodec compressions

**FFMPEG** provides a huge collection of codecs for use. Some of them
(but not all) may be used with UltraGrid.

H.264/HEVC compression is provided via **libavcodec** (both Libav or
FFPEG supported). Some other lavc codecs are supported as well.

### H.264

Usage:

    uv -t deltacast -c libavcodec:codec=H.264 <address>                 # use H.264
    uv -t deltacast -c libavcodec:codec=H.264:bitrate=20M <address>     # specifies requested bitrate
    uv -t deltacast -c libavcodec:codec=H.264:subsampling=420 <address> # use subsampling 420 (default 422 for interlaced, 420 for progressive)

Using **NVENC** encoding (NVIDIA only):

`uv -t deltacast -c`<b>`libavcodec:encoder=h264_nvenc`</b>` <address>`

Use **CUVID** (HW accelerated) *decoder*:

`uv -d gl --param`<b>`force-lavd-decoder=h264_cuvid`</b>

#### 10-bit H.264 compression (experimental)

In following setup, sender must capture v210 codec, display must be able
to display directly v210 (most of SDI cards are). \* sender
(Ubuntu/Debian only, for other Linux distribution use actual path to
10-bit x264)

` LD_PRELOAD=/usr/lib/x86_64-linux-gnu/x264-10bit/libx264.so.148 uv -t
testcard:1920:1080:25:v210 -c libavcodec:encoder=libx264 --param
lavc-use-codec=yuv422p10le <receiver_addr>`

  - receiver

`uv -d decklink --param lavd-use-10bit`

### HEVC

Since HEVC is relatively new and still a bit demanding compression
providing a great compression ratio, you may need to tweak things a bit
to achieve optimal performance.

There are multiple encoders supporting HEVC encoding, namely **libx265**
and **hevc\_nvenc** (and also **hevc\_qsv** if available). While
encoding HEVC is still a bit demanding, it is advisable to use the NVENC
encoder (or QSV) to encode the stream:

`uv -t deltacast -c libavcodec:encoder=hevc_nvenc <address>`

Currently, the stream encoded by NVENC encoder isn’t much parallelizable
by decoder, so you may want to force hardware decoder *(please note that
the decoder currently adds some 4 frames of latency\!)*:

`uv -d gl --param force-lavd-decoder=hevc_cuvid`

Alternatively, you may reduce the bit rate, 10 or 15 Mbps is a way
easier to decode:

`uv -t deltacast -c libavcodec:encoder=hevc_nvenc:bitrate=15M <address>`

You can use also software encoder, which can be a bit slowish, however
decoder parallelizes easily.

`uv -t deltacast -c libavcodec:encoder=libx265 <address>`

Once you have both hardware encoder and decoder, you can turn on spatial
AQ to improve the image quality (of course it can be used also along
with SW decoder, however decoding is then a bit more computationally
demanding).

`uv -t deltacast -c libavcodec:encoder=hevc_nvenc:spatial_aq=1 <address>`

#### 10-bit HEVC compression (experimental)

In following setup, sender must capture v210 codec, display must be able
to display directly v210 (most of SDI cards are).

  - sender

` uv -t testcard:1920:1080:25:v210 -c libavcodec:encoder=libx265 --param
lavc-use-codec=yuv422p10le <receiver_addr>`

  - receiver

`uv -d decklink --param`<b>`lavd-use-10bit`</b>

### Other compressions

Besides H.264/HEVC, UltraGrid supports also few other codecs that may be
used, eg.:

- **MJPEG**
- **VP8/VP9**
- **J2K** - FFMPEG's implementation of J2K is however very slow

```
uv -t deltacast -c libavcodec <addr>             # use default libavcodec codec (currently MJPEG)
uv -t deltacast -c libavcodec:codec=MJPEG <addr> # use MJPEG codec explicitly
uv -t deltacast -c libavcodec:help <addr>        # prints available codecs/encoders (and decoders)
```

### HW accelerations

#### Linux

**VAAPI/VDPAU** accelerated *decoding* (if supported) can be toggled
with following command:

`uv -d decklink --param`<b>`use-hw-accel`</b>

**CUVID** *decoder* is described above (section H.264/HEVC).

HW accelerated *encoding* is toggled by sellecting appropriate encoder,
eg. **hevc\_vaapi** or **hevc\_nvenc**:

`uv -t testcard -c libavcodec:encoder=hevc_vaapi <receiver>`

#### macOS

In macOS, you can use:

1.  **videotoolbox** encoder: `uv -c
    libavcodec:encoder=h264_videotoolbox` (or *hevc\_videotoolbox*)
2.  for NVIDIA cards - **NVENC** *encoder*, **CUVID** *decoder* (similar
    to Linux, described above)

#### Windows

Windows offers number of possible HW-accelerated encoders and decoders
which may be viewed by:

`uv -c libavcodec:help`

No FFMPEG hw acceleration is specifically implemented for Windows,
however, standalone HW-accelerated encoders/decoders may work as with
other platforms, eg.:

  - **NVENC**, **CUVID**
  - **Intel Quick Sync** - currently (2018-09-24) only 4:2:0 subsampling
    works (both decoding and encoding)
  - **AMF** (?)

Remember that to enable HW-accelerated **decoding** you need to provide
name of the decoder with a parameter `--param
force-lavd-decoder=`<name>.

## Comprimato J2K
### J2K encode
Examples:

`uv -c cmpto_j2k[optional_parameters] [--cuda-device <first>[,<second>]]`

Parameters:
- **rate** - target bitrate
- **quality** - decimal number *0-1*, higher is better (default 0.7)
- **mem_limit** - memory limit that encoder can occupy (default 1 GB), recommended as much as possible (without affecting other application)
- **tile_limit** - number of concurrently compressed images - higher number increases parallelism but also can decrease latency (default 1)
- **pool_limit** - superset of the above - includes all stages (default 4), similar rules apply)
- **cuda-device** - CUDA device(s) to use

### J2K decode
Usage:

`uv [--param param=val[param2=val2]] [--cuda-device <first>[,<second>]]`

Following options are available:
- **j2k-dec-mem-limit** - same as for encoder
- **j2k-dec-tile-limit** - same as *pool_limit* for encoder
- **j2k-queue-len** - maximal number of frames waiting for decompress (default 2)
- **j2k-dec-encoder-queue** - same as for encoder
- **cuda-device** - CUDA device(s) to use

# Cineform
Usage:

`uv -c cineform[:opts]`

use `-c cineform:help` to see available options.

# Audio compression settings

Audio compression scheme is selected by *–audio-codec* option.
Currently, libavcodec-supplied compressions are supported. Depending on
you libavcodec build, you can use following codecs:

  - AAC
  - A-law
  - FLAC
  - G.722
  - MP3
  - OPUS
  - PCM
  - speex
  - u-law

The preferred codec is OPUS which provides decent quality at low
bitrates. You can use SPEEX as well.

There are two options that can be passed with the codec:

  - **sample\_rate** - specifies sampling rate to be resampled to before
    passing to audio codec. This has two results - lower sampling rate
    results in lower bitrate. Secondly, some codecs (eg. speex) support
    only limited set of sampling rates (here 32000/16000/8000), so you
    need to resample to this samplerate if you want to use such codec.
    Source sampling rate is usually 48 kHz.
  - **bitrate** - for codec that support this setting, you may set this
    option (currently only OPUS)

Some examples:

`uv --audio-codec A-law:sample_rate=8000 # standard 8 kHz A-law
compression used in European digital communication (similarly u-law for
North America and Japan). Results in 64 kbps dataflow suitable to
transmit speech`

`uv --audio-codec OPUS # high-quality audio codec`

`uv --audio-codec OPUS:bitrate=64000 # similar as previous, use 64 kbps`

`uv --audio-codec speex:sample_rate=32000`
