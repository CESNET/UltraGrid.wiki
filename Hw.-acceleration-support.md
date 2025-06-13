UltraGrid supports video encoding and decoding libavcodec HW acceleration with VA-API and vendor specific APIs (VDPAU, QuickSync, AMF, VideoToolbox, NVENC/CUVID). Currently the acceleration works best with VA-API on Intel and VDPAU on Nvidia proprietary drivers.

## Table of Contents

- [Table of Contents](#table-of-contents)
- [AMD support](#amd-support)
- [QuickSync](#quicksync)
  * [Software requirements](#software-requirements)
    + [Debugging](#debugging)
  * [Intel XE-Lp Alder Lake-P Graphics (Gen 12)](#intel-xe-lp-alder-lake-p-graphics-gen-12)
    + [Encode](#encode)
      - [HEVC](#hevc)
    + [Decode](#decode)
      - [HEVC](#hevc-1)
  * [Intel Arc A770 (DG2, Gen 12.7)](#intel-arc-a770-dg2-gen-127)
- [Vulkan](#vulkan)

## AMD support

If not stated otherwise, encode/decode with H.264 and HEVC was tested in the setups below.

| GPU     |  OS             | API    | UG version | status |
| ------- | --------------- | ------ | ---------- | ------ |
| RX 580  |  Ubuntu 18.04   | VA-API | pre-1.8    | +/- works<sup>1,2</sup> |
| RX 580  |  Ubuntu 18.04   | VDPAU  | pre-1.8    | works, decode only³ |
| RX 580  |  Windows 10     | AMF⁴   | pre-1.8    | works, encode only |
| RX 580  |  Arch 10/2023   | VA-API | 1.8.5      | encode works⁵ |
| RX 580  |  Arch 10/2023   | VA-API | [ac110f1](https://github.com/CESNET/UltraGrid/commit/ac110f1b49a15a326f53e6fac2a8b8300380cebc)    | works⁵ |
| RX 7600 |  Arch 10/2023   | VA-API | 1.8.5      | encode works |
| RX 7600 |  Arch 10/2023   | VA-API | [ac110f1](https://github.com/CESNET/UltraGrid/commit/ac110f1b49a15a326f53e6fac2a8b8300380cebc) | works 
| RX 7600 |  Arch 20250613  | AMF⁴   | [7d53ff95](https://github.com/CESNET/UltraGrid/commit/7d53ff95c4df495a58d58de33db74540639bd004) | H.264/HEVC/AV1 encode works |
| RX 7600 |  Arch 20250613  | Vulkan | [7d53ff95](https://github.com/CESNET/UltraGrid/commit/7d53ff95c4df495a58d58de33db74540639bd004) | encode works |

**10-bit** encoding (4:2:0 - _P010_) is available only in **hevc\_amf** and **avi\_amf** encoders (but not with _h264\_amf_).

¹ encoded stream _H.264_ was not decodable until amdgpu-pro-19.20-812932-ubuntu-18.04 and kernel 5.0.0-17-generic installed, _HEVC_ broken

² _H.264_ decoded but wrong colors in chroma

³ works in copy mode only

⁴ encode doesn't support _intra-refresh_ (setting [intra_refresh_mb](https://github.com/FFmpeg/FFmpeg/blob/9e531370b3da27aa72703b9bb40cdd697e88607e/libavcodec/amfenc_h264.c#L122) doesn't seem to help; use quality constrain parameter - `:qp_i=36`, which hand solves bitrate variance but causes artifacts on the _I-frames_)

⁵ slices are not supported by the encoder, `:slices=1` need to be set

## QuickSync

### Software requirements

- Debian 12/Ubuntu 24.04 - `libmfx-gen1.2` and `intel-media-va-driver-non-free` installed
- user should be a member of **render** group (the output of cmd `groups` should contain "_render_", if not, use `sudo gpasswd -a <user> render; newgrp render`)

#### Troubleshooting

1. Check the output of `vpl-inspect` (package _onevpl-tools_) and `vainfo`.
2. try to set `LIBVA_DRIVER_NAME=iHD`
3. with an older distro, build own [libvpl](https://github.com/intel/libvpl) (instead of package _libmfx-gen1.2_), [media driver](https://github.com/intel/media-driver.git) (instead of _intel-media-va-driver-non-free_, also see [the notes](https://github.com/intel/media-driver?tab=readme-ov-file#known-issues-and-limitations))
4. if building own FFmpeg, libvpl-dev is required

### Intel XE-Lp Alder Lake-P Graphics (Gen 12)

- CPU utilization seem to be rather even when using acceleration (some 2.5 core for one direction)

#### Encode 

##### HEVC

- works using _XV30_ (10-bit YCbCr 4:4:4), _yuyv422_ or _vuya_ (8-bit YCbCr 4:4:4). _y210le_ (10-bit 4:2:2) can be used if intra refresh is disabled
- _X2RGB10_ (10-bit RGB) works but converts RGB to YCbCr internally
- _bgra_ works when enabled [HuC mode](https://github.com/intel/media-driver#known-issues-and-limitations) and _low\_power_ is enabled (VA-API entry point _VAEntrypointEncSliceLP_) – `-c libavcodec:encoder=hevc_qsv:low_power=1`

#### Decode

##### HEVC

- 10 and 12-bit YCbCr 4:4:4 works correctly
- RGB formats **don't** currently work - QSV decompresses them correctly as RGB but presents them (incorrectly) in a YCbCr container/pixelfmt _xv36_, _xv30_ or _vuya_ (depending on bit-depth)
- UHD 4K resolution and YUV 4:4:4 (or equivalent RGB) causes "GPU Hang" errors, reported [here](https://github.com/intel/cartwheel-ffmpeg/issues/227) and [here](https://github.com/intel/media-driver/issues/1609); does occur with kernel 5.15 but not 6.0 regardless the in HuC mode
- not sure if there are not artifacts

The above color space issues can be tracked [here](https://github.com/intel/cartwheel-ffmpeg/issues/222).

### Intel Arc A770 (DG2, Gen 12.7)

Ubuntu at least 23.10 is recommended (unless drivers from Intel are used).

## Vulkan

UltraGrid supports Vulkan decode through ffmpeg. Currently only copy mode is supported (the hw. frames are transferred to cpu managed memory). To use this, UltraGrid needs to be build with a recent enough ffmpeg (release 6.2) and the system needs to have a recent version of the `mesa` package installed (23.1 for H.264 and 23.2 for HEVC).

The implementation has been observed to work on Intel and Nvidia GPUs. Currently, when running on Intel GPUs, the environment variable `ANV_VIDEO_DECODE=1` needs to be set to enable Vulkan decode support in the driver.