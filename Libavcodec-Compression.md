**FFmpeg** provides a huge collection of codecs for use. Some of them
(but not all) may be used with UltraGrid.

## Table of Contents

- [Basics](#basics)
  * [MJPEG](#mjpeg)
  * [H.264](#h264)
  * [HEVC](#hevc)
  * [Other compressions](#other-compressions)
- [HW accelerations](#hw-accelerations)
  * [Linux](#linux)
    + [Encode](#encode)
    + [Decode](#decode)
  * [macOS](#macos)
  * [Windows](#windows)
  * [Compatibility table](#compatibility-table)
- [Advanced](#advanced)
  * [Specifying lavc/lavd pixel format](#specifying-lavclavd-pixel-format)
    + [Checking available pixel formats](#checking-available-pixel-formats)
    + [Checking supported pixel formats](#checking-supported-pixel-formats)
      - [NVENC/NVDEC](#nvencnvdec)
      - [VDPAU/VAAPI](#vdpauvaapi)

## Basics

When no compression is specified, _MJPEG_ is used. You can, however, pick another compression like H.264 or HEVC. Selection of other codecs is available as well (i. a. _ProRes_, _VP9_ or _AV1_).

### MJPEG

Basic, but still useful and computationally decent compression is *MJPEG* which can be used if invoked in a following way:

    uv -t testcard -c libavcodec:codec=MJPEG
    uv -t testcard -c libavcodec:codec=MJPEG:q=23
    uv -t testcard -c libavcodec  # MJPEG is a default compression

**Note:** _quality_ seems to be only option affecting quality of bitrate of MJPEG.

### H.264

Usage:

    uv -t deltacast -c libavcodec:codec=H.264 <address>                 # use H.264
    uv -t deltacast -c libavcodec:codec=H.264:bitrate=20M <address>     # specifies requested bitrate
    uv -t deltacast -c libavcodec:codec=H.264:subsampling=420 <address> # enforce 4:2:0 subsampling (may be needed for the stream to be decodable with VAAPI)

Using **NVENC** encoding (NVIDIA only):

<code>uv -t deltacast -c <b>libavcodec:encoder=h264_nvenc</b> <address></code>

Use **CUVID** (HW accelerated) *decoder* (see [below](#nvencnvdec)):

<code>uv -d gl --param <b>force-lavd-decoder=h264_cuvid</b></code>

### HEVC

Since HEVC is relatively new and still a bit demanding compression
providing a great compression ratio, you may need to tweak things a bit
to achieve optimal performance.

There are multiple encoders supporting HEVC encoding, namely **libx265**
and **hevc\_nvenc** (and also **hevc\_qsv** if available). While
encoding HEVC is still a bit demanding, it is advisable to use the NVENC
encoder (or QSV) to encode the stream:

<code>uv -t deltacast -c libavcodec:<b>encoder=hevc_nvenc</b> <address></code>

Currently, the stream encoded by NVENC encoder isn’t much parallelizable
by decoder, so you may want to **force hardware decoder** *(please note that
the decoder currently adds some 4 frames of latency\!)*:

<code>uv -d gl <b>--param force-lavd-decoder=hevc_cuvid</b></code>

Alternatively, you may *reduce the bit rate*, 10 or 15 Mbps is a way
*easier to decode*:

<code>uv -t deltacast -c libavcodec:encoder=hevc_nvenc:<b>bitrate=15M</b> <address></code>

You can use also software encoder, which can be a bit slowish, however
decoder parallelizes easily.

<code>uv -t deltacast -c libavcodec:<b>encoder=libx265</b> <address></code>

Once you have both hardware encoder and decoder, you can turn on spatial
AQ to improve the image quality (of course it can be used also along
with SW decoder, however decoding is then a bit more computationally
demanding).

<code>uv -t deltacast -c libavcodec:<b>encoder=hevc_nvenc:spatial_aq=1</b> <address></code>

### Other compressions

Besides H.264/HEVC, UltraGrid supports also few other codecs that may be
used, eg.:

- **VP8/VP9**
- **AV1**
- **J2K** - FFMPEG's implementation of J2K is however very slow

```
uv -t deltacast -c libavcodec <addr>             # use default libavcodec codec (currently MJPEG)
uv -t deltacast -c libavcodec:codec=MJPEG <addr> # use MJPEG codec explicitly
uv -t deltacast -c libavcodec:help <addr>        # prints available codecs/encoders (and decoders)
```

## HW accelerations

_UltraGrid_ offers some hardware compression accelerations. _Encoders_ are always standalone, therefore specifying `encoder=<name>` is sufficient. For _decoders_ there are on one hand also standalone decoders that may be used similarly but also so called hardware accelerations (currently implemented in UG only for Linux).

Please note that the HW decoders may not be able to decode arbitrary video. If decoder refuses to decode, it is useful to try to set **encoder** to encode 8-bit 4:2:0 YCbCr video (usually sufficient `-c libavcodec[other_opts]:subsampling=420`).

### Linux
#### Encode

HW accelerated *encoding* is toggled by selecting appropriate encoder,
eg. **hevc\_vaapi** or **hevc\_nvenc**:

<code>uv -t testcard -c libavcodec:<b>encoder=hevc_nvenc</b> <receiver></code>

#### Decode
There are actually 2 possiblities how to use HW accelerated decoding with libavcodec:

1. use a *hwaccel* infrastructure

   Eg. **VAAPI/VDPAU** accelerated *decoding* (if supported) can be toggled with following command:
   
   <code>uv -d decklink --param <b>use-hw-accel</b></code>

2. using a regular, HW-accelerated decoder (can be listed with `-c libavcodec:help`)

   Using **CUVID** or **QSV** *decoder* (see also section H.264/HEVC above) would be:

   <code>uv -d gl <b>--param force-lavd-decoder=hevc_cuvid</b></code><br/>
   <code>uv -d gl <b>--param force-lavd-decoder=hevc_qsv</b></code>

   or if unsure which codec arrives, you can *list more decoders*:

   <code>uv -d gl --param force-lavd-decoder=<b>hevc_cuvid:h264_cuvid</b></code>

   _QSV_ encoder works exactly in the same way. On the other hand _VA-API_ doesn't have standalone decoder, thus point **1** must be used.

   **Note:** Using a **cuvid** may introduce additional latency.

Prefer **CUVID**/**QuickSync** and similar decoders for higher bit depths because current UltraGrid **VAAPI**/**VDPAU** implementation supports only 8-bits decoding.

**Note:** If using **VAAPI** for decoding, set _4:2:0_ subsampling on the encoder, otherwise decoding won't work, eg.:

`uv -t testcard -c libavcodec:encoder=libx264:subsampling=420 <receiver>`

### macOS

In macOS, you can use:

1.  **videotoolbox** encoder:

    <code>uv -c libavcodec:<b>encoder=h264_videotoolbox</b> # (or <b>hevc_videotoolbox</b>)</code>

2.  for NVIDIA cards (on macOSes still supporting NVIDIA, i. e. up to *High Sierra*) - **NVENC** *encoder*, **CUVID** *decoder* (similar
    to Linux, described above)

### Windows

Windows offers number of possible HW-accelerated encoders and decoders
which may be viewed by:

`uv -c libavcodec:help`

No FFMPEG hw acceleration is specifically implemented for Windows,
however, standalone HW-accelerated encoders/decoders works as on
other platforms, eg.:

  - **NVENC**/**CUVID**
  - **Intel Quick Sync** - currently (2018-09-24) only 4:2:0 subsampling
    works (both decoding and encoding)
  - **AMF** (?)

Remember that to enable HW-accelerated **decoding** you need to provide
name of the decoder with a parameter `--param
force-lavd-decoder=`<name>.

### Compatibility table
|  API         | Encode          | Decode |
| -----        | ------          | ------ |
| NVENC        | Win/Linux       | Win/Linux (CUVID) |
| QuickSync    | Win/Linux **¹** | Win/Linux **¹** |
| VideoToolbox | Mac             | no |
| VA API **²** | Linux           | Linux |
| VDPAU **²**  | Linux           | Linux |

* **¹** recent Linux distributions are required (aka Ubuntu 20.10 or Debian 11)
* **²** see also [Hw. acceleration support](Hw.-acceleration-support "wikilink")

See also:

* https://trac.ffmpeg.org/wiki/HWAccelIntro
* https://en.wikipedia.org/wiki/Quicksync
* https://en.wikipedia.org/wiki/Nvidia_NVENC

## Advanced

### Specifying lavc/lavd pixel format

UltraGrid parameters allow more fine-grained selecting of parameters, eg. converting **R12L** to **10** or **12-bit 4:4:4 YCbCr** to keep bit depth instead of keeping color space (default)

Then use option `lavc-use-codec` at encoder:
   
    uv -t decklink:codec=R12L --param lavc-use-codec=yuv444p16le -c libavcodec:encoder=hevc_nvenc <recv>

And at the decoder, you can toggle the counterpart, option `decoder-use-codec`:

    uv -d decklink --param decoder-use-codec=R12L <sender>

Here the codec is one that is supported by the display. If you enter an unsupported one, decoder writes you available options. Or you can use a keyword `help` to see display supported codecs.

#### Checking available pixel formats
It is sometimes tricky to know which pixel formats are available and provided by the decoder. Fortunately it can be probed with UltraGrid, just run (for example for **x264**; don't forgot to press *Ctrl-C* to exit UltraGrid):

`uv -t testcard -c libavcodec:encoder=libx264 --verbose=7 2>&1 | grep 'supported pixel formats'`

You can also check what codec would go from decoder. This is only informative, UltraGrid can do a conversion if needed. But if you expect 12-bit and there are only 8-bits available, it would need more tweaking (another decoder or a card):

`uv -t testcard -c libavcodec:encoder=libx264 -d dummy --verbose=7 2>&1 | grep 'Available output pixel formats:'`

**Note:** the available output pixel formats may differ according to input stream properties, thus pass the parameters to encoder exactly.

#### Checking supported pixel formats
Sometimes is easier to get an *overview* of device capabilities first.

##### NVENC/NVDEC
To see capabilities of a graphic card, you can download and compile [this tool](https://github.com/philipl/nv-video-info) (requires [nv-codec-headers](https://github.com/FFmpeg/nv-codec-headers)) and see output of **nvencinfo** and **nvdecinfo** for an list of HW supported features

    git clone https://github.com/FFmpeg/nv-codec-headers.git
    cd nv-codec-headers && make && sudo make install
    cd ..
    git clone https://github.com/philipl/nv-video-info
    cd nv-video-info && ./autogen.sh && make
    ./nvencinfo

Also [this matrix](https://developer.nvidia.com/video-encode-decode-gpu-support-matrix) may be useful.

##### VDPAU/VAAPI
For *VDPAU* and *VAAPI* there exist functions **vdpauinfo** and **vainfo** to check capabilities