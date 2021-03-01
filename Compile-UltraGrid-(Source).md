For source distribution, you have to compile **UltraGrid** by yourself.
Prior to compiling UltraGrid, you need to [setup](#prerequisites) a _build environment_
and [satisfy dependencies](#modules) for those _modules_, that you want to compile with UltraGrid.

If you want to use UltraGrid only locally, after the [Compilation step](#compiling-ultragrid) you may be able to directly run UltraGrid. If you want to distribute UltraGrid (or run on another computer), you should follow the [Bundling](#bundling) instructions (this is recommended for macOS in any case).

There is also a extra section dedicated [GUI compilation](#gui).

# Table of Contents
- [Table of Contents](#table-of-contents)
- [Prerequisites](#prerequisites)
  * [Windows prerequisites](#windows-prerequisites)                                                       
    + [Build environment](#build-environment)                                                             
    + [Building libraries](#building-libraries)
    + [CUDA](#cuda)  
  * [macOS prerequisites](#macos-prerequisites)
  * [Linux prerequisites](#linux-prerequisites)
- [Modules](#modules)
- [Compiling UltraGrid](#compiling-ultragrid)
  * [Cross-compile (for Windows on Linux)](#cross-compile-for-windows-on-linux)
  * [Cross-compile 64-bit ARM macOS](#cross-compile-64-bit-arm-macos)
- [Bundling](#bundling)
  * [Bundling in Linux](#bundling-in-linux)
  * [Bundling in macOS](#bundling-in-macos)
    + [Bundling macOS GUI](#bundling-macos-gui)
  * [Bundling in Windows](#bundling-in-windows)
    + [Bundling Windows GUI](#bundling-windows-gui)
- [GUI](#gui)
  * [QT](#qt)
    + [macOS GUI](#macos-gui)
      - [Dynamic Linking](#dynamic-linking)
      - [Static Linking](#static-linking)
    + [Linux GUI](#linux-gui)

# Prerequisites

In general, a working _build environment_ including a **C** and **C++** compiler is requested. **POSIX shell** is also required to run the _configure_ script. Also _autotools_ (autoconf, automake) are strongly recommended to be able to generate the _configure_ script if not present (only in releases). _C99_ C compiler and _C++17_-capable C++ compiler is required (currently at least with the feature set offered by **GCC 6**). **Pthread** library is also needed.

## Windows prerequisites

For compilation under Windows, you will need to use **MinGW** or
**MinGW-w64** (the latter one is recommended). Visual Studio with MSVC
will not run out-of-box. Strongly recommended is the use of **MSYS2**
environment (although not necessary). **Winpthreads** is also needed (already included in MinGW-w64).

### Build environment

If you do not have pregenerated “configure” script in you sources (eg.
in a release), you will need to have **autoconf** and **automake**.

You generally do not need **pkg-config** for Windows. But if you want to
regenerate a *configure* script (or generate if building from GIT), you
will need at least pkg.m4 macro (can be grabbed from pkg-config sources)
to autoconf run smoothly. Place it to
*\<path\_to\_aclocal\_binary\>/../share/aclocal/*'.

Following command is recommended to install needed dependencies inside *MSYS2*:

    pacman -Sy autoconf automake libtool make mingw-w64-x86_64-toolchain pkg-config

### Building libraries

In following sections, we assume that you install libraries into
*/mingw* or */mingw/i686-w64-mingw32*. This is fine because the
preprocessor/compiler/linker can find it easily there. On the other
hand, you slightly contaminate your MinGW installation. There is one
alternative - to install custom packages into */usr/local* as it is on
Unix-based systems. MSys maps this somewhere to its directory tree and
takes care of translation to native path when invoking a non-MSys
command (eg. compiler). Then you can use **–prefix=/usr/local** when
building packages. You may also need some (or all) of these environment
variables adjusted:

    export PATH=/usr/local/bin${PATH:-:$PATH}
    export CPATH=/usr/local/include${CPATH:-:$CPATH}
    export LIBRARY_PATH=/usr/local/lib${LIBRARY_PATH":-:$LIBRARY_PATH}

### CUDA

For CUDA, you will also need to have **Microsoft Visual Studio** installed and to have the **MSVC** compiler (cl.exe) in 
path, eg. something like the following (VS 2019):

    PATH=$PATH:/C/Program\ Files\ \(x86\)/Microsoft\ Visual\ Studio/2019/Community/VC/Tools/MSVC/14.24.28314/bin/Hostx64/x64/

**Note:** You may also use _vswhere_ to locate VS installation (this is the preferred alternative for VS 2017 and newer), see [here](https://github.com/CESNET/UltraGrid/blob/master/.github/scripts/Windows/find_msvc.ps1).

Furthermore, you need to have nvcc (CUDA compiler) in your path (usually already so, if not, add it).

## macOS prerequisites

On macOS you need to have Xcode with command line tools (need to be
installed separately). Recommended is also to install
**Homebrew** (or any of **MacPorts**, **Fink** and **pkgin**).

If you compile from GIT, that doesn't the **configure** script, you need
additional dependencies (can be installed via Homebrew):

`brew install autoconf automake pkgconfig libtool`

For bundling, a tool called **dylibbundler** is recommended. Instead of using the original one, the improved version from [here](https://github.com/SCG82/macdylibbundler) is recommended. To install it, do the following:

`git clone https://github.com/SCG82/macdylibbundler.git && cd macdylibbundler && cmake .  && make && sudo cp dylibbundler /usr/local/bin`

## Linux prerequisites

For Linux build you generally need working build environment, eg. for
Debian/Ubuntu:

`sudo apt install build-essential`

To be able to build from GIT (that doesn't have generated configure
script), you also need:

`sudo apt install autoconf automake pkg-config libtool # Ubuntu, Debian`

and of course if you are cloning from GIT:

`sudo apt install git`

# Modules

This section lists dependencies for **optional** UltraGrid modules and instructions how to install that dependencies and configure UltraGrid. When content with the selection, continue to [Compile section](#compiling-ultragrid).

It is recommended that whenever you modify an environment variable, you may add the appropriate `export` command also to your shell initializiton file (eg. *.bashrc*) to make it persist for further shell sessions.

| Module | Required libraries¹ | Ubuntu packages | Fedora packages | Notes | Non-free² |
| ------ | ------------------ | --------------- | --------------- | ----- | ---------- |
| [AJA](#aja) | AJA SDK       |                 |                 |       | yes        |
| ALSA | alsa | libasound-dev | alsa-lib-devel | | |
| avfoundation | AV Foundation Kit Framework (preinstalled in OS X) | | | | |
| [BitFlow](#bitflow) | BitFlow SDK | | | | yes        |
| [Bluefish444](#bluefish-444) | bluefish444 SDK | | | | yes        |
| [Cineform](#cineform) | Cineform SDK  | uuid-dev (dependency) |              | Requires cmake, ossp-uuid (Mac, Homebrew)  | no |
| Comprimato J2K | [UltraJ2K](https://comprimato.com/products/comprimato-jpeg2000) | | | expects libs/headers in common path | yes |
| [Conference](#conference) | OpenCV | libopencv-dev | opencl-devel |     | no         |
| CUDA DXT | CUDA | nvidia-cuda-toolkit | | | |
| DVS | DVS SDK | | | | yes        |
| DeckLink | DesktopVideo | | | DesktopVideo is not needed for UltraGrid compilation (only for drivers) | |
| [DELTACAST](#deltacast) | VideoMasterHD SDK | | | | yes        |
| [GL](#gl-display) | glew GLUT gl | libglew-dev freeglut3-dev libgl1-mesa-dev                             | mesa-libGL-devel freeglut-devel glew-devel | | |
| [GPUJPEG](#gpujpeg) | libgpujpeg | (submodule of UltraGrid, see below) | | | |
| JACK audio driver | jack | libjack-jackd2-dev | jack-audio-connection-kit-devel | | |
| JACK transport | jack | libjack-jackd2-dev | jack-audio-connection-kit-devel | | |
| JPEG to DXT | CUDA libgpujpeg | nvidia-cuda-toolkit (libgpujpeg not available in Ubuntu repositories) | | | |
| [Libavcodec](#libavcodec) | libavcodec libavutil | libavcodec-dev libavutil-dev | ffmpeg-devel | | |
| [NDI](Compile-UltraGrid-\(Source\)#ndi "wikilink") | [NDI SDK](https://www.newtek.com/ndi/sdk/) | | | expects libs/headers in common path | yes |
| OpenSSL | crypto (OpenSSL) | libssl-dev | openssl-devel | | |
| [Portaudio](#portaudio) | portaudio-2.0 | portaudio19-dev | portaudio-devel | | |
| Qt GUI | Qt5 | qtbase5-dev | | | |
| resize | opencv | libopencv-dev | opencv-devel | | |
| RTDXT | gl | libgl1-mesa-dev | | | |
| [RTSP](#rtsp-client-linux) | glib-2.0 \>= 2.24.1 libcurl | libglib2.0-dev libcurl4-nss-dev | libcurl-devel glib2-devel | | |
| [RTSP server](#rtsp-server) | live555 | liblivemedia-dev | | | |
| [SAGE](#sage) | SAGE libraries | | | | |
| scale | gl | libgl1-mesa-dev | | | |
| screen | none (OSX) x11 (Linux) | libx11-dev | | | |
| SDL | sdl2 \| sdl \>= 1.2.14 | libsdl2-dev \| libsdl1.2-dev | SDL2-devel \| SDL-devel | | |
| [SPOUT](#spout) | | | | | |
| [Syphon](#syphon) | | | | | |
| swmix | gl | libgl1-mesa-dev | | | |
| UYVY | CUDA | nvidia-cuda-toolkit | | | |
| V4L2 | libv4l2 libv4lconvert | libv4l-dev | libv4l-devel | | |

**¹** If applicable, requirements are in pkg-config compatible format.

**²** For modules marked as a non-free you shall obtain SDK from vendor by
yourself.

## AJA

In order to compile support for AJA cards with native API, you have to have obtained SDK
from AJA called NTV2.

### Linux
For Linux, the library **libajantv2.a** need to be
compiled. Also, set environment variable AJA\_DIRECTORY to path to SDK
location:

`cd ~/ntv2sdklinux_15.5.3.1/ajalibraries/ajantv2`  
`make`

Then, define AJA\_DIRECTORY environment variable pointing to path to the
SDK to tell UltraGrid configure, where to find the SDK, eg.:

`export AJA_DIRECTORY=${HOME}/ntv2sdklinux`

### macOS

Go to *\<ntv2\_dir\>/ajalibraries/ajantv2/build*.
<!--
In *ajantv2.xcodeproj/project.pbxproj* replace (all occurences) of

`CLANG_CXX_LIBRARY = "libstdc++";`

to

`CLANG_CXX_LIBRARY = "libc++";`

-->

Run:

`xcodebuild -project ajantv2.xcodeproj`  
`sudo rm -f /usr/local/lib/libajantv2.dylib`  
`sudo cp ../../../bin/ajantv2.dylib /usr/local/lib/libajantv2.dylib`  
`sudo ln -fs /usr/local/lib/libajantv2.dylib /usr/local/lib/ajantv2.dylib`

And set *AJA\_DIRECTORY* to your *NTV2SDK*, eg.:

`export AJA_DIRECTORY=/Users/toor/ntv2sdkmac_15.5.3.10`

Then you should be able to configure and compile UltraGrid with AJA
support:

`./autogen.sh --enable-aja`

(--enable-aja is not necessary but ensures that AJA will be either compiled-in or configure script fails)

### Windows

  - download [AJA SDK](http://sdksupport.aja.com) for Windows
  - compile NTV2 lib with the MSVS project in SDK root (x86, Release) if
    needed (prebuilt is for VS12 only)
  - open `build_aja_lib_win64.sh` in UltraGrid and adjust paths to match
    your installation (MSYS2 and MSVS)
  - configure UltraGrid witn `--enable-aja` (on MSW disabled by default)

## BitFlow

Following instructions applies currently to **Linux** only.

You need to have *BitFlow SDK*. Assuming you installed the SDK into
*/bitflow*, you need also camera file (bfml XML file) for you camera
copied to */bitflow/camf*. The camera file contains couple of regimes.
You need also to set appropriate camera file in configuration file to
your grabber file */bitflow/config/\<name\>*. Information about present
framegrabbers can be obtained with:*/bitflow/src/CIexample -i*.

Driver can be compiled from */bitflow/drv*. You may also want to copy
the compiled bitflow.ko to module tree (directory */lib/modules/$(uname
-r)*) and run depmod in order the dependencies to be satisfied
automatically. You may also needed to run "modprobe bitflow" manually.

In order to bitflow work properly, you need to set paths to (assuming
instalation in */bitflow*):

`export BITFLOW_INSTALL_DIRS=/bitflow\;/bitflow/flash\;/bitlow/camf`

UltraGrid needs header files to be present in source directory as
bitflow, so you just need to copy them. Libraries should be located
somewhere UltraGrid can find them (eg. /usr/local/lib):

`cp -r /bitflow/inc <path_with_ug_sources>/bitflow`  
`cp /bitflow/64b/lib/* /usr/local/lib`

If all of above is done, you should be able to build and run UltraGrid
with bitflow, bitflow support has to be enabled explicitly:

`./autogen.sh --enable-bitflow && make`  
`./bin/uv -t bitflow`

## Bluefish 444

You will need [Bluefish 444
SDK](http://bluefish444.com/support/downloads.html) for in your system.

### Linux

Extract the archive and then execute following command in extracted
directory:

`cd apis/BlueVelvetC/lin`  
`make install`  

Then export path to the the SDK directory, eg.:

`export BLUE_LATEST_SDK=$HOME/Bluefish_linux_driver_6_0_1_21`

After that, UltraGrid configure script should report support for
BlueFish cards.

## Cineform

First you need to init and update git submodules

`git submodule init && git submodule update`

### Linux & MacOS

You may need to install uuid-dev package as a Cineform dependency:

    macOS$ brew install ossp-uuid     # or
    Ubuntu$ sudo apt install uuid-dev

Then you need to build the static Cineform library:

`cd cineform-sdk && cmake . && make CFHDCodecStatic`

If the compilation succeeds the file libCFHDCodec.a should appear in the
cineform-sdk directory. After this, you can compile UltraGrid with

`./autogen.sh --enable-cineform && make`

### Windows (using GUI)

On Windows Cineform needs to be compiled as a dynamic library with MSVC.
For this you need to install CMake and Visual Studio (tested on 2017).

The first step is to open CMake select the cineform-sdk as the source
and build folders. Then press the Configure button and select Visual
Studio 15 2017. After that you need to uncheck the BUILD\_STATIC option
and press Generate.

You can then press the Open Project button to launch Visual Studio. If
you want to build Ultragrid as a 64-bit binary you need to also build
Cineform as 64-bit. To do this you need to right-click on
CFHDCodecShared in Solution Explorer and select Properties then
Configuration Manager -\> Active solution platform -\> new. Here we
select x64 and copy settings from Win32. Then we select Release
configuration. Then in Linker -\> All options we need to replace
/machine:X86 in Additional options with /machine:x64. Finally we can
build CFHDCodecShared solution.

This should result in CFHDCodec.lib in cineform-sdk/Release/ and
CFHDCodec.dll in cineform-sdk/x64/Release/

After this you can compile Ultragrid with the --enable-cineform option.
Keep in mind that you need to have the CFHDCodec.dll in PATH or in the
executable directory.

### Windows (CLI - MSYS2 or cmd/PS)

From the MSYS2 environment, the project can be build with following
commands. Similarly this commands can be used in a normal Windows
command-line shell (Command Prompt or PowerShell) only by substituting
path separators.

    CMAKE=`/c/Program\ Files\ \(x86\)/Microsoft\ Visual\ Studio/Installer/vswhere.exe -latest -find **\\Bin\\CMake.exe`
    MSBUILD=`/c/Program\ Files\ \(x86\)/Microsoft\ Visual\ Studio/Installer/vswhere.exe -latest -requires Microsoft.Component.MSBuild -find MSBuild\\**\\Bin\\MSBuild.exe`
    $CMAKE -DBUILD_STATIC=false -A x64 .
    $MSBUILD CineFormSDK.sln -property:Configuration=Release`

## Conference

For video-conferencing mode you need to have **OpenCV** installed.

For CUDA-accelerated OpenCV build, follow instructions
[here](http://blog.aicry.com/ubuntu-14-04-install-opencv-with-cuda/index.html):

    cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=ON \
       -D BUILD_NEW_PYTHON_SUPPORT=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON \
       -D BUILD_EXAMPLES=ON -D WITH_QT=ON -D WITH_OPENGL=ON -D ENABLE_FAST_MATH=1 -D CUDA_FAST_MATH=1 -D WITH_CUBLAS=1 ..

## DELTACAST

### Linux and Windows

  - download SDK from [DELTACAST download
    center](http://www.deltacast.tv/support/download-center)
  - extract it to directory of your choice, eg. *$HOME/VideoMasterHD*
  - install libraries:

`for n in $HOME/VideoMasterHD/Library/*; do`  
`    make -C $n/x64 install`  
`done`

  - install drivers:
**Note:** Drivers for Windows can be freely obtained from [here](https://www.deltacast.tv/support/download-center) without need of SDK.

`# for HDMI devices and newer SDI devices`  
`make -C $HOME/VideoMasterHD/Drivers/X300/x64`  
`make -C $HOME/VideoMasterHD/Drivers/X300/x64 install`  
`# for older SDI devices`  
`make -C $HOME/VideoMasterHD/Drivers/HD/x64`  
`make -C $HOME/VideoMasterHD/Drivers/HD/x64 install`  
`# for DVI`  
`make -C $HOME/VideoMasterHD/Drivers/DVI/x64`  
`make -C $HOME/VideoMasterHD/Drivers/DVI/x64 install`

  - finally, let UltraGrid know where is the SDK, you can do it this
    way:

`export DELTACAST_DIRECTORY=$HOME/VideoMasterHD`

  - then, you can configure UltraGrid and DELTACAST support should be
    detected automatically

#### DKMS

In *Linux* you may wish to [ create a DKMS](DELTACAST_DKMS "wikilink")
to allow automatical drivers build with new kernels.

### OS X

Install VideoMasterHD SDK downloaded from DELTACAST download center.
UltraGrid should recognize the framework and add support for DELTACAST
automatically

## GL Display

### Linux

You will need GLUT (preferably freeglut) and GLEW packages including
headers installed on your system.

### Windows

Download [freeglut](http://freeglut.sourceforge.net/index.php#download)
and [GLEW](http://glew.sourceforge.net/) sources and compile and install
it as usual. With GLEW, you will need to specify install location for
GLEW:

`export GLEW_DEST=/mingw/`  
`make install`

**Note:** You can also use a MSYS2 package.

## GPUJPEG

### Obtaining CUDA

For GPUJPEG compression you will need to have CUDA-capable NVidia card (a
reasonably recent one, GeForce 4XX or better). You will also need NVIDIA
drivers and Cuda Toolkit, both can be obtained from [NVidia web
pages](http://developer.nvidia.com/cuda-downloads) or with distro
packages/

### Obtaining GPUJPEG library

GPUJPEG sources are distributed as a submodule within UltraGrid GIT, run
following command to fetch current version:

`git submodule update --init`

The same command can be then use to update GPUJPEG to latest version
referenced by UltraGrid.

Official repository of GPUJPEG can be found here
[here](https://github.com/CESNET/GPUJPEG). (UltraGrid submodule is
tracked from there.)

#### Compile

Enter the GPUJPEG directory and compile the library.

    cd gpujpeg
    ./autogen.sh
    make
    make install

You may wish to also run *ldconfig*. Then you can configure UltraGrid as
usual.

More information on compilation can be found [here](https://github.com/CESNET/GPUJPEG#compile).

### Configuring UltraGrid

UltraGrid configuration script expects that CUDA Toolkit installation is
located either in /usr/local/cuda or in system default paths. If so, no
other action is required. If it is located in other place, you can pass
its directory to UltraGrid configuration script with
*–with-cuda=\<dir\>* parameter. Eg.:

`./autogen.sh --with-cuda=/opt/cuda/`

You should verify if GPUJPEG is going to be compiled from the script
output. Look for line like this:

    Configuration summary:
    <--- output omitted -->
    GPUJPEG ..................... yes
    <--- output omitted -->

If you have supported NVidia Toolkit and have passed its output to the
script (if needed) and you still don’t see JPEG support enabled,
consider [reporting a bug](UltraGrid-FAQ#need-more-help "wikilink").

## Libavcodec

### Linux

For standard featured FFMPEG, you can use package from your distribution
(including headers, eg. *libavcodec-dev* in Debian/Ubuntu). If you want
to enable NVENC or another optional feature, you will need to [build
FFMPEG from source](./Build-FFmpeg).

### OS X

Recommended way is to obtain libavcodec from
[MacPorts](http://www.macports.org/):

`sudo port install ffmpeg-devel`

Or, to have most complete installation, you can better use

`sudo port install ffmpeg-devel +universal +gpl2 +gpl3 +nonfree`

  - adjust PKG\_CONFIG\_PATH and PKG\_CONFIG environment variables, eg.
    by adding following line to \~/.profile (assuming default MacPorts
    location):

`export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/opt/local/lib/pkgconfig`  
`export PKG_CONFIG=/opt/local/bin/pkg-config`

  - after these steps, UltraGrid configure script should detect
    libavcodec and compile support for it.

### Windows

#### FFMPEG

You can use directly a **MSYS2** package. If so, you are done, UltraGrid
configure script will detect **FFMPEG** automatically.

Alternatively you can download builds from [this
page](http://ffmpeg.zeranoe.com/builds/), select **Dev** and **Shared**
version for Windows 64-bit. The advantage is that this version offers
greater deal of encoders, including **NVENC-** and **cuvid-accelerated**
ones, **libdav1d** for AV1 etc. Copy directories *include* and *lib*
from **Dev** to to appropriate */usr/local* directories. From *Shared*,
copy DLL files from **bin** to path visible to uv.exe binary (that is
eg. **/usr/local/bin** or to a directory where is UltraGrid executable).

### From source
See [main article](./Build-FFmpeg).

#### Build

Then build and install it as usual:

`make && sudo make install`

## PortAudio

### General

To use Portaudio, you will need Portaudio library installed inside your
system including headers. When recognize with configure script,
Portaudio support will be automatically added.

Please note that PortAudio v19 is needed, some Linux distributions still
stick with v18 only but they usually provide package for newer version
(eg. Ubungu package *portaudio19-dev*).

### Windows

Download PortAudio, configure it and install:

`cd portaudio`  
`# you may also use wasapi, which is, however, much less tested`  
`./configure --prefix=/usr/local --enable-shared --disable-static --with-winapi=wmme `  
`make && make install`

Default Windows Portaudio backend is *MME* but *WDM* also works.
*WASAPI* looks currently (stable build from 2016) defunct for capture
(although it compiles). See also
[here](https://en.wikipedia.org/wiki/Windows_legacy_audio_components).

*DirectSound* and *ASIO* APIs are also available. You can use multiple
APIs within one build.

Then you can configure and compile UltraGrid as usual. Finally, copy
PortAudio dll into location where resides UG binary:

`cp /usr/local/bin/libportaudio-2.dll bin`

#### ASIO

Use [these
instructions](http://portaudio.com/docs/v19-doxydocs/compile_windows.html)
to build PortAudio with ASIO backend. When compiled, the resulting dll
can replace the one with different backend. You can also link UltraGrid
directly with the dll, in that case (assuming MSYS build environment):

1.  copy **dll** to */usr/local/bin* and **lib** to */usr/local/lib*
2.  copy contents of **include** subdirectory to */usr/local/include*
3.  modify UltraGrid *configure.ac* not to use pkg-config (or supply
    appropriate *.pc* file by yourself)

#### WASAPI

You may need to patch file **src/hostapi/wasapi/pa\_win\_wasapi.c** if
build with MinGW (as for version current stable version
pa\_stable\_v190600\_20161030):

`58d57`  
`< #if defined(_MSC_VER) && (_MSC_VER >= 1400)`  
`65c64`  
`<  #include <functiondiscoverykeys.h>`  
`---`  
`>  //#include <functiondiscoverykeys.h>`  
`68d66`  
`< #endif`  
`72a71,73`  
`> #include <setupapi.h>`  
`> #include <initguid.h>`  
`> #include <Functiondiscoverykeys_devpkey.h>`

### Configure UltraGrid

To assure PortAudio compilation, run UltraGrid configure script with
argument *–enable-portaudio*:

`./configure --enable-portaudio`

## RTSP client/server

### RTSP client (Linux)

On Ubuntu, you need to install libcurl4-dev (or equivalent on other
distros).

### RTSP server

You will need older version of live555, eg. from
<https://github.com/xanview/live555/>, you will need commit 35c375 (Bump
to 2015.08.07). If you install it, you can reconfigure ultragrid with:

`--enable-rtsp-server --with-live555=/usr/local`

## SAGE

### Setup SAGE

If you have a working version of SAGE client already present on your
computer, you can link it with Ultragrid upon configuration. Otherwise
you can download and compile it using the manual below.

#### Configuring UltraGrid with SAGE suppport

You can configure UltraGrid to use SAGE client library by adding the
parameter *--with-sage=\<path\>* to the configuration script of
ultragrid:

`./configure --with-sage=/home/sageuser/sage3.0`

#### Compiling SAGE client

To compile a SAGE client, download it from
[here](http://www.sagecommons.org/resources/for-developers/) and save it
to the UltraGrid root directory.

**Note:** Since UltraGrid has the name pre-set statically, make sure the
directory you created is named "sage3.0". The other option is to use
*--with-sage=\<dir\>*

Enter the directory and compile SAGE library:

`cd sage3.0 && make`

### Running

To be able to use the SAGE display, you need to run from a directory,
where is placed SAGE application configuration file. The configuration
file must be named “`ultragrid.conf`”.

## Syphon

On OS X, you can compile in support for Syphon by downloading and
installing framework (to /Library/Frameworks). UltraGrid should be then
configured with following option:

`./configure --enable-syphon`

## SPOUT

For SPOUT you will need [SPOUT](https://spout.zeal.co/), ideally from
[GitHub repo](https://github.com/leadedge/Spout2). UltraGrid expects headers to be
inside `SpoutSDK` subdirectory.

Recommended instructions how to build and install SPOUT library for UltraGrid build with MSYS can be found
[in this UltraGrid GitHub CI script](https://github.com/CESNET/UltraGrid/blob/master/.github/scripts/Windows/install_spout.sh).

## NDI

### Linux

Obtain the [ <https://www.newtek.com/ndi/sdk/>](SDK "wikilink") and run
the script:

`./InstallNDISDK_v4_Linux.sh`

which creates you directory *"NDI SDK for Linux"* after agreeing
license. Then copy headers and libs to system path:

`sudo cp -r NDI\ SDK\ for\ Linux/include/* /usr/local/include`  
`sudo cp -r NDI\ SDK\ for\ Linux/lib/x86_64-linux-gnu/* /usr/local/lib`

After that, UltraGrid should detect installed NDI.

### macOS

You can install the NDI package with GUI installer or by running:

`sudo installer -pkg InstallNDISDK_v4_Apple.pkg -target /`

NDI installes itself usually to "/Library/NDI SDK for Apple/" (may
differ in different versions). In order to avoid problems I'd recommend
to symlink it to a name without spaces, eg. by replacing them by
underscores:

`sudo mv "/Library/NDI SDK for Apple" /Library/NDI`

Sometimes links are not created, if so, run:

`cd /Library/NDI/lib/x64`  
`sudo ln -s libndi.?.dylib libndi.dylib  `

Then you need to add headers/libs to your paths:

    export CPATH=${CPATH:+"$CPATH:"}/Library/NDI/include
    export LIBRARY_PATH=${LIBRARY_PATH:+"$LIBRARY_PATH:"}/Library/NDI/lib/x64
    export DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH:+"$DYLD_LIBRARY_PATH:"}/Library/NDI/lib/x64
    export DYLIBBUNDLER_FLAGS="${DYLIBBUNDLER_FLAGS:+$DYLIBBUNDLER_FLAGS }-s /Library/NDI/lib/x64" # for dylib bunlder v2

UltraGrid then detects NDI automatically.

### Windows

Make sure that configure is able to find the library
*Processing.NDI.Lib.x64* and headers (by default installed to
"C:\\Program Files\\NewTek\\NewTek NDI X.Y SDK"). This is possible 
by setting environment variables:

    NDI_D=$(ls -d /c/Program\ Files/NewTek/*SDK | tail -n 1)
    export CPATH=${CPATH:+"$CPATH:"}$NDI_D/Include
    export LIBRARY_PATH=${LIBRARY_PATH:+"$LIBRARY_PATH:"}$NDI_D/Lib/x64
    export PATH=${PATH:+"$PATH:"}$NDI_D/Bin/x64

**Note:** If the environment variable *NDI_SDK_DIR* is set, `configure` will try to add those paths automatically.

# Compiling UltraGrid

Once all above is done, based on your preferences, run the configuration
script:

    cd ultragrid
    ./autogen.sh           # optional args may follow

Here you can check whether all the features you have selected were
detected and are going to be included. If so, compile UltraGrid:

`make`

If no error has occured, the compilation is complete and UltraGrid is
ready to run. If [bundling](#bundling) is not needed, you can jump to [Running UltraGrid](Running-UltraGrid).

## Cross-compile (for Windows on Linux)

`export CC=/usr/bin/x86_64-w64-mingw32-gcc-posix`  
`export CXX=/usr/bin/x86_64-w64-mingw32-g++-posix`  
`export CPATH=`  
`export LIBRARY_PATH=`  
`export PKG_CONFIG_LIBDIR=`  
`./autogen.sh --host=x86_64-w64-mingw32 `

Notes:

1.  setting CC/CXX explicitly, otherwise Win32 threading model gcc will
    be used, which disables C++11 thread/mutex
2.  CPATH/LIBRARY\_PATH is optional to cancel potential incompatible
    includes/libs from host system
3.  PKG\_CONFIG\_LIBDIR causes host system packages to be ignored

## Cross-compile 64-bit ARM macOS 
To compile for 64-bit macOS ARM (M1) on x86_64, you can issue this commands:

    export ARCH='-arch arm64'
    ./autogen.sh --host=arm64-apple-macos11

**Note:** Appropriate Xcode supporting ARM is required (at least version 12).

# Bundling

Distributions in *macOS*, *Linux* and *Windows* usually includes adding
(non-system) libraries into a _bundle_ (macOS), a _running directory_
(Windows) or a _AppImage_ (Linux). Without that, resulting executable may not be portable
because of missing dependencies. For *Linux*, another option is to use a distribution
package, which will, however, not be described here.

## Bundling in Linux

**Note:** further text describes creation of an **AppImage**. If you do
not intend to create that package, you may ignore this part.

First, compile UltraGrid. Although not necessary, it is recommended to
use plugins:

`./autogen.sh --enable-plugins`

Then make a directory (we will use _AppDir_ below). Use it as a dest dir of make:

`make DESTDIR=AppDir install`

Copy libraries to _AppDir/lib_ (eg. using ldd on **uv** executable).
**Do not bundle** glibc libraries (eg. listed
[here](https://gitlab.com/probono/platformissues#glibc)) except
*libnsl.so.1* (which Fedora 28 doesn't distribute by default). You may
also consider removing other libraries mentioned at that page.

Create *AppDir/AppRun*, eg.:

    #!/bin/sh
    DIR=`dirname $0
    export LD_LIBRARY_PATH=$DIR/lib${LD_LIBRARY_PATH:+":$LD_LIBRARY_PATH"}
    $DIR/bin/uv "$@"

Supply *icon* and *.desktop* file (can be taken from UltraGrid *data*
directory):

`cp data/ultragrid.png AppDir/ultragrid.png`  
`cp data/uv-qt.desktop AppDir/ultragrid.desktop`

At last, call *appimagetool* from
[AppImageKit](https://github.com/AppImage/AppImageKit/) to the
*AppDir*:

`appimagetool AppDir UltraGrid.AppImage`

**References:**
1. https://github.com/AppImage/AppImageKit/wiki/Creating-AppImages
2. https://gitlab.com/probono/platformissues
3. https://github.com/CESNET/UltraGrid/blob/master/data/scripts/Linux-AppImage/create-appimage.sh

## Bundling in macOS

On Mac systems, we recommend to create UltraGrid application bundle.
UltraGrid itself doesn’t require this, but some drivers (SDL) do. To
create a bundle, type

`make bundle`

You can also use

`make bundle-nolib`

which doesn’t include libraries in that bundle (in that case the bundle
won’t probably run on another Mac).

**Note:** target *bundle* command requires **dylibbundler** (see the prerequisite [above](Compile-UltraGrid-(Source)#macos)) to be
installed, *bundle-nolib* doesn't.

This creates bundle uv.app. To run UltraGrid from bundle via
command-line, use this command:

`<path_to>/uv.app/Contents/MacOS/uv [params]`

### Bundling macOS GUI

If you build UltraGrid with GUI, you can use Makefile target
**gui-bundle** (UltraGrid needs to be configured to compile the GUI, see
[Compile UltraGrid
(Source)\#QT](Compile-UltraGrid-\(Source\)#QT "wikilink")), which
creates an application bundle *gui/QT/uv-qt.app*:

`make gui-bundle`

Because this is a
normal GUI app, it can be executed normally by clicking in Finder (if
moved to Applications), eg.:

`mv gui/QT/uv-qt.app /Applications`

Furthermore, there exists also a target **osx-gui-dmg** that creates
from the GUI bundle a DMG file.

**Note:** See also the section GUI if QT was build as a dynamic library
(Framework).

## Bundling in Windows

For Windows there exists a script *get\_dll\_depends.sh* inside source
tree that generates dependencies of a executable and prints them on
commandline. Please note that it is tailored to MSYS2 environment - it
is a BASH script expecting *objdump* to be present and uses MSYS/cygwin
paths. Intended use is something like:

    for n in `./get_dll_depends.sh <dir>/uv.exe`; do
        cp "$n" <dir>
    done

The above won't work if some path contains spaces. In that case, something more complicated like following will be required ($DIR contains destination directory):

    SAVED_IFS=$IFS
    IFS="|"; for exe in $DIR/*exe; do for n in `data/scripts/get_dll_depends.sh "$exe" | tr "\n" "|"`; do cp "$n" $DIR; done; done
    IFS=$SAVED_IFS

### Bundling Windows GUI

Use **windeployqt** to add QT assets.

# GUI

## QT

Sources for QT GUI are stored in directory **gui/QT**. To use it,
compile UG with GUI support:

`./autogen.sh --enable-qt`

and then:

`make`

The GUI will be created in **gui/QT/uv-qt.app**.

The GUI itself can be built also alone which is, however, not
recommended (preview will be disabled):

`gui/QT$ qmake`  
`gui/QT$ make`

When started, the GUI tries to find UltraGrid (uv) executable in system
path or application bundle (macOS). Custom location can be provided with
*--with-uv* parameter.

### macOS GUI

See [QT deployment](https://doc.qt.io/qt-5.11/osx-deployment.html)

You have 2 options from the perspective of distribution the bundle -
static and dynamic linking. Static linking works, dynamic was not yet
tested.

#### Dynamic Linking

You may be able to use Qt from Homebrew or MacPorts. Provided that there is
a program **macdeployqt** (distributed with QT) and **dylibbundler** present,
UltraGrid should handle the deployment automatically if make called is called
with a _gui-bundle_ target.

#### Static Linking

To use static QT, it is needed to be compiled from source (see
[Building static QT](https://wohlsoft.ru/pgewiki/Building_static_Qt_5)):

    wget https://download.qt.io/archive/qt/5.15/5.15.2/single/qt-everywhere-src-5.15.2.tar.xz # or use a newer version
    tar xJf qt-everywhere-src-*.tar.xz
    cd qt-everywhere-src-*/
    ./configure -static -release -nomake examples -opensource -confirm-license -opengl
    make -j 6
    sudo make install

UltraGrid needs to add option *--enable-qt-static* in order to use
correct link flags (otherwise eg. libqtpcre2 may be omitted):

`./configure --enable-qt --enable-qt-static`

### Linux GUI

For portable application it is mostly recommended static Qt build (eg.
for AppImage) although *linuxdeployqt* also exists. The procedure is
very similar to macOS so see the instructions above. Recommended
configure options for **Qt** are:

`./configure -static -release -nomake examples -opensource -confirm-license -opengl -no-fontconfig`
