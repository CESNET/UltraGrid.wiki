For source distribution, you have to compile UltraGrid by yourself. Prior to compiling UltraGrid, you need to satisfy dependencies for individual modules you want to compile with UltraGrid.

Instructions for the setting of optional modules and UltraGrid itself are listed below.

Prerequisites
=============

Windows
-------

For compilation under Windows, you will need to use **MinGW** or **MinGW-w64** (the latter one is recommended). Visual Studio with MSVC will not run out-of-box. Strongly recommended is the use of **MSYS2** environment (although not necessary). Windows implementation of **pthreads** is also needed. 

### Build environment

If you do not have pregenerated "configure" script in you sources (eg. in a release), you will need to have **autoconf** and **automake**. Configure, compile and install them as usual, but do not forgot to append --prefix=/mingw:

`./configure`

`make`

`make install`

#### Pkg-config

You generally do not need **pkg-config** for Windows. But if you want to regenerate a *configure* script (or generate if building from GIT), you will need at least pkg.m4 macro (can be grabbed from pkg-config sources) to autoconf run smoothly. Place it to <path_to_aclocal_binary>/../share/aclocal/.

### Building libraries

In following sections, we assume that you install libraries into */mingw* or */mingw/i686-w64-mingw32*. This is fine because the preprocessor/compiler/linker can find it easily there. On the other hand, you slightly contaminate your MinGW installation. There is one alternative - to install custom packages into */usr/local* as it is on Unix-based systems. MSys maps this somewhere to its directory tree and takes care of translation to native path when invoking a non-MSys command (eg. compiler). Then you can use **--prefix=/usr/local** when building packages. You may also need some (or all) of these environment variables adjusted:

     export PATH=/usr/local/bin`[ -n "$PATH" ] && echo :$PATH` 
     export CPATH=/usr/local/include`[ -n "$CPATH" ] && echo :$CPATH` 
     export LIBRARY_PATH=/usr/local/lib`[ -n "$LIBRARY_PATH" ] && echo :$LIBRARY_PATH` 

### CUDA

You will need to add path to your Visual Studio installation to your path, eg. something like the following (VS 2012):

`PATH=$PATH:/c/Program\\ Files\\ \(x86\)/Microsoft\\ Visual\\ Studio\\ 11.0/Common7/Tools:/c/Program\\ Files\\ \(x86\)/Microsoft\\ Visual\\ Studio\\ 11.0/Common7/IDE:/c/Program\\ Files\\ \(x86\)/Microsoft\\ Visual\\ Studio\\ 11.0/VC/bin`

Furthermore, you need to have nvcc (CUDA compiler) in your path (usually already so, if not, add it).

Builds from GIT
---------------

Sources in our GIT tree do not have the **configure** script, therefore it must be generated first. For doing this, you will need to run autogen.sh script, which generates and runs one for you. For successful script run, you will need autoconf, automake, libtool and pkg-config. Feel free to install it from your platform-specific distribution channel, eg. distro repository (Linux), MacPorts (OS X, preferable source) or Windows (described above):

`sudo port install autoconf automake pkgconfig libtool # OS X`

`sudo apt-get install autoconf automake pkg-config libtool # Ubuntu, Debian`

Module requirements
-------------------

If applicable, requirements are in pkg-config compatible format.

| Module            | Required libraries                                 | Ubuntu packages                                                                                         | Fedora packages | Notes | Non-free&ast;
|-------------------|----------------------------------------------------|---------------------------------------------------------------------------------------------------------|-----------------|--------------------------------------------------------------------------------------------------------------------------------------| ---- |
| DVS               | DVS SDK                                            | | | | yes
| DeckLink          | DesktopVideo                                       | | | DesktopVideo is not needed for UltraGrid compilation (only for drivers)
| BitFlow           | BitFlow SDK                                        | | | | yes
| Bluefish444       | bluefish444 SDK                                    | | | | yes
| DELTACAST         | VideoMasterHD SDK                                  | | | | yes
| SDL               | sdl2 &#124; sdl &gt;= 1.2.14                       | libsdl2-dev &#124; libsdl1.2-dev                                                                                           | SDL2-devel &#124; SDL-devel       |
| RTSP              | glib-2.0 &gt;= 2.24.1 libcurl                      | libglib2.0-dev libcurl4-nss-dev                                                                         |
| RTSP server       | live555                                            | liblivemedia-dev                                                                                        |
| resize            | opencv                                             | libopencv-dev                                                                                           |
| GL                | glew GLUT gl                                       | libglew-dev freeglut3-dev libgl1-mesa-dev                                                               | mesa-libGL-devel freeglut-devel glew-devel |
| swmix             | gl                                                 | libgl1-mesa-dev                                                                                         |
| screen            | none (OSX) x11 (Linux)                             | libx11-dev                                                                                              |
| RTDXT             | gl                                                 | libgl1-mesa-dev                                                                                         |
| UYVY              | CUDA                                               | nvidia-cuda-toolkit                                                                                     |
| JPEG              | libgpujpeg                                         | (submodule of UltraGrid, see below)|
| CUDA DXT          | CUDA                                               | nvidia-cuda-toolkit                                                                                     |
| JPEG to DXT       | CUDA libgpujpeg                                    | nvidia-cuda-toolkit (libgpujpeg not available in Ubuntu repositories)                                   |
| Comprimato J2K    | <a href="https://comprimato.com/products/comprimato-jpeg2000/">UltraJ2K</a> | | | use `--enable-cmpto-j2k` to enable, expects libs/headers in common path | yes
| SAGE              | SAGE libraries                                     |
| Portaudio         | portaudio-2.0                                      | portaudio19-dev                                                                                         |
| JACK transport    | jack                                               | libjack-jackd2-dev                                                                                      |
| JACK audio driver | jack                                               | libjack-jackd2-dev                                                                                      |
| ALSA              | alsa                                               | libasound-dev                                                                                           |
| scale             | gl                                                 | libgl1-mesa-dev                                                                                         |
| V4L2              | libv4l2 libv4lconvert                              | libv4l-dev                                                                                              |
| libavcodec        | libavcodec libavutil                               | libavcodec-dev libavutil-dev                                                                            |
| OpenSSL           | crypto (OpenSSL)                                   | libssl-dev                                                                                              |
| quicktime         | QuickTime Framework (preinstalled in OS X)         |                                                                                                         |                 | disabled by default, use AV Foundation if possible (can be enabled in 32-bit builds) |
| avfoundation      | AV Foundation Kit Framework (preinstalled in OS X) |

&ast; For modules marked as a non-free you shall obtain SDK from vendor by yourself.ms

Modules
=======

### AJA
#### Linux
In order to use AJA cards with native API, you have to have obtained SDK from AJA called NTV2. More specific, files **libaja.a** and **libajastuff.a** need to be compiled. First of them compiles make in subdirectory ntv2projects/classes. Second on is assembled with make in ajaapi/ajastuff. Also, set environment variable AJA_DIRECTORY to path to SDK location:

`cd ntv2projects/classes`

`make`

`cd ../../ajaapi/ajastuff`

`make`

You may want to also build a driver

`cd ../../ntv2projects/driver/linuxdriver`

`make`

Or for 13.x:

 `cd ajalibraries/ajantv2 && make`

 `cd ../../ajadriver/linux && make install # for driver`


Kernel object is not installed into the kernel tree by default, so you may want to load the driver prior its use:

`cd ~/ntv2sdklinux/bin && ./loadOEM2K`

**Note:** You should use the same C++ ABI for compilation of AJA libraries and UltraGrid itself (clang++ sometimes adds C++ 11 ABI version info into mangled symbol while GCC does not indicate ABI version explicitly).

Then, define AJA_DIRECTORY environment variable pointing to path to the SDK to tell UltraGrid configure, where to find the SDK, eg.:

`export AJA_DIRECTORY=/home/ultragrid/ntv2sdklinux`

#### macOS

Go to <ntv2_dir>/ajalibraries/ajantv2/build. In ajantv2.xcodeproj/project.pbxproj replace (all occurences)

 `CLANG_CXX_LIBRARY = "libstdc++";`

for

 `CLANG_CXX_LIBRARY = "libc++";`

Then

 `xcodebuild -project ajantv2.xcodeproj`

 `sudo cp ../../../bin/ajantv2.dylib /usr/local/lib/libajantv2.dylib`

 `sudo ln -s /usr/local/lib/libajantv2.dylib /usr/local/lib/ajantv2.dylib`

And set AJA_DIRECTORY to your NTV2SDK, eg.:
 `export AJA_DIRECTORY=/Users/toor/ntv2sdkmac_13.0.0.79b79`

Then you should be able to configure and compile UltraGrid with AJA support:

`./autogen.sh --enable-aja`

BitFlow
------------
Following instructions applies currently to **Linux** only.

You need to have *BitFlow SDK*. Assuming you installed the SDK into `/bitflow`, you need also camera file (bfml XML file) for you camera copied to `/bitflow/camf`. The camera file contains couple of regimes. You need also to set appropriate camera file in configuration file to your grabber file `/bitflow/config/<name>`. Information about present framegrabbers can be obtained with: `/bitflow/src/CIexample -i`.

Driver can be compiled from `/bitflow/drv`. You may also want to copy the compiled bitflow.ko to module tree 
(directory `/lib/modules/$(uname -r)`) and run depmod in order the dependencies to be satisfied automatically. You may also needed to run `modprobe bitflow` manually.

In order to bitflow work properly, you need to set paths to (assuming instalation in `/bitflow`):

`export BITFLOW_INSTALL_DIRS=/bitflow\;/bitflow/flash\;/bitlow/camf`

UltraGrid needs header files to be present in source directory as bitflow, so you just need to copy them. Libraries should be located somewhere UltraGrid can find them (eg. /usr/local/lib):

`cp -r /bitflow/inc <path_with_ug_sources>/bitflow`

`cp /bitflow/64b/lib/* /usr/local/lib`

If all of above is done, you should be able to build and run UltraGrid with bitflow, bitflow support has to be enabled explicitly:

`./autogen.sh --enable-bitflow && make`

`./bin/uv -t bitflow`


Bluefish 444
------------

You will need [Bluefish 444 SDK](http://bluefish444.com/support/downloads.html) for in your system.

### Linux

Extract the archive and then execute following command in extracted directory:

`cd apis/BlueVelvet`

`make install`

`cd ../BlueHancUtils `

`make install`

Then export path to the the SDK directory, eg.:

`export BLUE_LATEST_SDK=$HOME/EpochLinuxDriver_V5_11_0_19`

After that, UltraGrid configure script should report support for BlueFish cards.

DELTACAST
---------

### Linux and Windows

-   download SDK from [DELTACAST download center](http://www.deltacast.tv/support/download-center)
-   extract it to directory of your choice, assuming $HOME/VideoMasterHD
-   install libraries:

`make -C $HOME/VideoMasterHD/Library/VideoMasterHD/x64 install`

`make -C $HOME/VideoMasterHD/Library/VideoMasterHD_Audio/x64 install`

`make -C $HOME/VideoMasterHD/Library/VideoMasterHD_SP/x64 install # if present`

-   install drivers:

`# for HDMI devices and newer SDI devices`

`make -C $HOME/VideoMasterHD/Drivers/X300/x64`

`make -C $HOME/VideoMasterHD/Drivers/X300/x64 install`

`# for older SDI devices`

`make -C $HOME/VideoMasterHD/Drivers/HD/x64`

`make -C $HOME/VideoMasterHD/Drivers/HD/x64 install`

`# for DVI`

`make -C $HOME/VideoMasterHD/Drivers/DVI/x64`

`make -C $HOME/VideoMasterHD/Drivers/DVI/x64 install`

-   finally, let UltraGrid know where is the SDK, you can do it this way:

`export DELTACAST_DIRECTORY=$HOME/VideoMasterHD`

-   then, you can configure UltraGrid and DELTACAST support should be detected automatically

### OS X

Install VideoMasterHD SDK downloaded from DELTACAST download center. UltraGrid should recognize the framework and add support for DELTACAST automatically

GL Display
----------

### Linux

You will need GLUT (preferably freeglut) and GLEW packages including headers installed on your system.

### Windows

Download [freeglut](http://freeglut.sourceforge.net/index.php#download) and [GLEW](http://glew.sourceforge.net/) sources and compile and install it as usual. With GLEW, you will need to specify install location for GLEW:

`export GLEW_DEST=/mingw/`

`make install`

JPEG
----

### Obtaining CUDA

For JPEG compression you will need to have CUDA-capable NVidia card (a reasonably recent one, GeForce 4XX or better). You will also need NVIDIA drivers and Cuda Toolkit, both can be obtained from [NVidia web pages](http://developer.nvidia.com/cuda-downloads) or with distro packages

### Compiling GPUJPEG library

GPUJPEG sources are distributed as a submodule within UltraGrid GIT, run following command to fetch current version:

`$ git submodule update --init`

The same command can be then use to update GPUJPEG to latest version referenced by UltraGrid.

Official repository of GPUJPEG can be found here [here](http://sourceforge.net/projects/gpujpeg/). (UltraGrid submodule is tracked from there.)

#### OS X and Linux

Enter the GPUJPEG directory and compile the library.

`cd gpujpeg`

`./autogen.sh`

`make`

`make install`

You may wish to also run 'ldconfig'. Then you can configure UltraGrid as usual.

**Note:** On OS X there is sometimes needed to provide manually PKG_CONFIG/PKG_CONFIG_PATH, so you can add following to your .profile file:

`export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig`

`export PKG_CONFIG=/opt/local/bin/pkg-config #assuming you have pkg-config from MacPorts`

#### Windows

Open a gpujpeg project (inside UltraGrid source tree) in Visual Studio and build the library (target Release). No further steps need to be be done.

### Configuring UltraGrid

UltraGrid configuration script expects that CUDA Toolkit installation is located in /usr/local/cuda (default). If so, no other action is required. If it is located in other place, you can pass its directory to UltraGrid configuration script with _--with-cuda=&lt;dir&gt;_ parameter. Eg.:

`./autogen.sh --with-cuda=/opt/cuda/`

You should verify if JPEG is going to be compiled from the script output. Look for line like this:

     Configuration summary:
      <--- output omitted -->
      JPEG ........................ yes
      <--- output omitted -->

If you have supported NVidia Toolkit and have passed its output to the script (if needed) and you still don't see JPEG support enabled, consider [reporting a bug](/Reporting_bugs).

Libavcodec
----------

### Linux

For standard featured FFMPEG, you can use package from your distribution (including headers, eg. _libavcodec-dev_ in Debian/Ubuntu). If you want to enable NVENC or another optional feature, you will need to build FFMPEG from source (see below).

### OS X

Recommended way is to obtain libavcodec from [MacPorts](http://www.macports.org/):

`sudo port install ffmpeg-devel`

Or, to have most complete installation, you can better use

 `sudo port install ffmpeg-devel +universal +gpl2 +gpl3 +nonfree`

-   adjust PKG_CONFIG_PATH and PKG_CONFIG environment variables, eg. by adding following line to ~/.profile (assuming default MacPorts location):

`export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/local/lib/pkgconfig`

`export PKG_CONFIG=/opt/local/bin/pkg-config`

-   after these steps, UltraGrid configure script should detect libavcodec and compile support for it.

### Windows

#### FFMPEG

Download buids from [this page](http://ffmpeg.zeranoe.com/builds/), select LGPL Dev and Shared version for 32-bit Windows. Copy files from Dev in include, lib to appropriate /usr/local directories. From Shared, copy from bin DLL files to path visible to uv.exe binary (that is c:\\windows\\system32 or to a directory where is UltraGrid executable)

#### Libav

Download libav from [this page](http://libav.org/download.html#builds), version "32-bit Windows Builds". Decompress the archive and contents of "usr" subdirectory copy somewhere where you compilator can see it (to /usr/local or directly to MinGW directory). Alternatively, you can locate it anywhere and use CPATH and LIBRARY_PATH environment variables. You can compile UltraGrid now. Finally, you will need to copy shared libraries (usr/bin/\*dll) to c:\\windows\\system32 or to a directory where is UltraGrid executable.

### From Source

You can use latest version of libav/FFMPEG to configure custom codecs or utilize most recent features of libavcodec. In this case:

`git clone git://source.ffmpeg.org/ffmpeg.git`

or

`git clone git://git.libav.org/libav.git`

Recommended configuration options include these (all platforms, leads to GPL build):

`./configure --enable-gpl --enable-libx264 --enable-libopus`

#### HEVC

Additionally, you may want to add support for HEVC:

`./configure ... --enable-libx265`

(you may want to download x265 from git <https://github.com/videolan/x265.git>)

#### NVENC

Clone this GIT: https://git.videolan.org/git/ffmpeg/nv-codec-headers.git

Then install it:

 `make`

 `make install`

<!--
**Note:** This applies only for Linux, Windows could require something else.

-   Download NVENC SDK from here:

<https://developer.nvidia.com/nvidia-video-codec-sdk>

-   Extract the archive and put contents `nvidia_video_sdk_x.y.z/Samples/common/inc/[Nn][Vv]*` into system visible include directory (eg. /usr/local/include or directory in $CPATH env variable).
-->

-   Then enable support for NVENC in FFMPEG:

`./configure ... --enable-nonfree --enable-nvenc`

#### Intel Quick Sync Video

**Note:** Following setup is not tested yet. For installation and requirements, please refer [here](https://software.intel.com/sites/default/files/media_server_studio_getting_started_guide.pdf).

-   Download [Intel Media Server Studio](https://software.intel.com/en-us/intel-media-server-studio) (or Intel Media SDK for Windows).
-   from the download archive, install SDK - supposing it gets installed to /opt/intel/mediasdk, remove distribution-sticked VA and DRM libs and install them from SDK.
-   run:

`sudo ln -s /opt/intel/mediasdk/lib/lin_x64/libmfx.a /usr/local/lib`

`sudo ln -s /opt/intel/mediasdk/include /usr/local/include/mfx`

-   create file /usr/local/lib/pkgconfig/libmfx.pc with following contents

     prefix=/opt/intel/mediasdk
     exec_prefix=${prefix}
     libdir=${exec_prefix}/lib
     includedir=${prefix}/include
     Name: libmfx
     Description: Intel Media SDK
     Version: 2015R6
     Libs: -L${libdir} -lmfx -lstdc++ -lva-drm -lva  -lva-x11 -lva 
     Libs.private:
     Cflags: -I${includedir}

Configure FFMPEG with following flag:

`./configure --enable-libmfx --extra-libs="-ldl"`

#### Build

Then build and install it as usual:

`make && sudo make install`

PortAudio
---------

### General

To use Portaudio, you will need Portaudio library installed inside your system including headers. When recognize with configure script, Portaudio support will be automatically added.

Please note that PortAudio v19 is needed, some Linux distributions still stick with v18 only but they usually provide package for newer version (eg. Ubungu package *portaudio19-dev*).

### Windows

Download PortAudio, configure it and install:

     cd portaudio
     # you may also use wasapi, which is, however, much less tested
     ./configure --prefix=/usr/local --enable-shared --disable-static --with-winapi=wmme 
     make && make install

Default Windows Portaudio backend is WDM but MME may be more stable. WASAPI looks currently (stable build from 2016) defunct (although it compiles). See also <a href="https://en.wikipedia.org/wiki/Windows_legacy_audio_components">here</a>.

Then you can configure and compile UltraGrid as usual. Finally, copy PortAudio dll into location where resides UG binary:

`cp /usr/local/bin/libportaudio-2.dll bin`

#### WASAPI

You may need to patch file **src/hostapi/wasapi/pa_win_wasapi.c** if build with MinGW (as for version current stable version pa_stable_v190600_20161030):

    58d57
    < #if defined(_MSC_VER) && (_MSC_VER >= 1400)
    65c64
    < 	#include <functiondiscoverykeys.h>
    ---
    > 	//#include <functiondiscoverykeys.h>
    68d66
    < #endif
    72a71,73
    > #include <setupapi.h>
    > #include <initguid.h>
    > #include <Functiondiscoverykeys_devpkey.h>

### Configure UltraGrid

To assure PortAudio compilation, run UltraGrid configure script with argument *--enable-portaudio*:

`./configure --enable-portaudio`

QuickTime
---------

QuickTime capture/display module is disabled in 64-bit UltraGrid builds (default in UltraGrid 1.3 and further). To enable it use following commands:

     export CFLAGS='-m32'
     export CXXFLAGS='-m32'
     export NVCCFLAGS='-m32'
     export LDFLAGS='-m32'
     ./configure --enable-quicktime

**Note:** Some features may be unavailable in 32-bit UltraGrid builds, eg. CUDA Toolkit is available only in 64-bit flavor (you can disable explicitly UltraGrid CUDA code with --disable-cuda configure option).

RTSP client/server
------------------

### RTSP client (Linux)

On Ubuntu, you need to install libcurl4-dev (or equivalent on other distros).

### RTSP server

You will need older version of live555, eg. from  https://github.com/xanview/live555/, you will need commit 35c375 (Bump to 2015.08.07). If you install it, you can reconfigure ultragrid with:

` --enable-rtsp-server --with-live555=/usr/local`


SAGE
----

### Setup SAGE

If you have a working version of SAGE client already present on your computer, you can link it with Ultragrid upon configuration. Otherwise you can download and compile it using the manual below.

#### Configuring UltraGrid with SAGE suppport

You can configure UltraGrid to use SAGE client library by adding the parameter `--with-sage=`<path> to the configuration script of ultragrid:

`./configure --with-sage=/home/sageuser/sage3.0`

#### Compiling SAGE client

To compile a SAGE client, download it from [here](http://www.sagecommons.org/resources/for-developers/) and save it to the UltraGrid root directory (i.r. the one containing folders `ultragrid`, `FastDXT`, `portaudio` and so on).

**Note:** Since UltraGrid has the name pre-set statically, make sure the directory you created is named "sage3.0". The other option is to use `--with-sage=<DIR>` parameter, as in above example.

Enter the directory and compile SAGE library.

`cd sage3.0 && make`

### Running

To be able to use the SAGE display, you need to run from a directory, where is placed SAGE application configuration file. The configuration file must be named "`ultragrid.conf`".

Syphon
------

On OS X, you can compile in support for Syphon by downloading and installing framework (to /Library/Frameworks). UltraGrid should be then configured with following option:

`./configure --enable-syphon`

Compiling UltraGrid
===================

Once all above is done, based on your preferences, run the configuration script:

    cd ultragrid
    ./autogen.sh

Here you can check whether all the features you have selected were detected and are going to be included. If so, compile UltraGrid:

`make`

If no error has occured, the compilation is complete and ultragrid is ready to run.

Application bundle (MacOS X)
============================

On Mac systems, we recommend to create UltraGrid application bundle. UltraGrid itself doesn't require this, but some drivers (SDL) do. To create a bundle, type

`make bundle`

You can also use

`make bundle-nolib`

Which doesn't include libraries in that bundle (in that case the bundle won't probably run on another Mac).

This creates bundle uv.app. To run UltraGrid from bundle via command-line, use this command:

`<path_to> /uv.app/Contents/MacOS/uv [params]`

GUI
===

QT
--

Sources for QT GUI are stored in directory **gui/QT**. To use it, compile UG with GUI support:

`./autogen.sh --enable-qt`

and then:

`make gui/QT/uv-qt`

The GUI itself can be built also alone which is, however, not recommended (preview will be disabled):

    gui/QT$ qmake
    gui/QT$ make

When started, the GUI tries to find UltraGrid (uv) executable in system path or application bundle (macOS). Custom location can be provided with `--with-uv` parameter.