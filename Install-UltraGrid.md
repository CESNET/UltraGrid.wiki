Here you can download the **UltraGrid** for your computer. You can use
either source release or binary packages suitable for your system.

# Table of contents

- [Table of contents](#table-of-contents)
- [Binaries](#binaries)
  * [Linux binaries](#linux-binaries)
      <!--
    + [Debian and Ubuntu](#debian-and-ubuntu)

      - [Debian 10 Buster](#debian-10-buster)
      - [Debian 9 Stretch](#debian-9-stretch)
      - [Ubuntu 20.04 Focal Fossa](#ubuntu-2004-focal-fossa)
      - [Ubuntu 18.04 Bionic Beaver](#ubuntu-1804-bionic-beaver)

      -->
    + [AppImage](#appimage)
      - [ARM](#arm)
    + [Arch Linux](#arch-linux)
  * [Windows binaries](#windows-binaries)
  * [macOS binaries](#macos-binaries)
- [Source](#source)
  * [Latest stable release](#latest-stable-release)
  * [Older versions](#older-versions)
  * [Sources](#sources)

# Binaries

## Linux binaries

<!--
EDITOR TODO: uncomment the whole part if we resume package builds + uncomment also TOC

The Linux binaries are hosted in the repository of [Laboratory of
Advanced Network
Technologies](https://www.sitola.cz/wordpress/repository/en/). This
repository holds certain 3rd party dependencies, namely CUDA
repositories. If you encounter a problem with unmet dependencies, please
refer to repository installation instruction on repository homepage.

### Debian and Ubuntu
**Note:** *Debian* and *Ubuntu* package build is temporarily disabled, please use an
[AppImage](https://github.com/CESNET/UltraGrid/wiki/Install-UltraGrid#AppImage) instead.

**Note:** If using a newer *Ubuntu* version than listed, please use an
[AppImage](https://github.com/CESNET/UltraGrid/wiki/Install-UltraGrid#AppImage)
for current *UltraGrid* version.

UltraGrid is packaged using the SITOLA repository and default packaging
systems. The latest release is usually packaged within a month following
official release. In order to install it you need to:

  - Install the SITOLA repository. To do this, download the latest
    sitola-repo package available for your distribution and install it:

    #### Debian 10 Buster
    
        wget -r -nd -nH -np -A 'sitola-repo*.deb' 'http://obs.fi.muni.cz:82/sitola/Debian_10.0/all'
        sudo dpkg -i sitola-repo_*.deb

    #### Debian 9 Stretch

        wget -r -nd -nH -np -A 'sitola-repo*.deb' 'http://obs.fi.muni.cz:82/sitola/Debian_90/all/'
        sudo dpkg -i sitola-repo_*.deb

    #### Ubuntu 20.04 Focal Fossa

        wget -r -nd -nH -np -A 'sitola-repo*.deb' 'http://obs.fi.muni.cz:82/sitola/Ubuntu_2004/all/'
        sudo dpkg -i sitola-repo_*.deb

    #### Ubuntu 18.04 Bionic Beaver

        wget -r -nd -nH -np -A 'sitola-repo*.deb' 'http://obs.fi.muni.cz:82/sitola/Ubuntu_1804/all/'
        sudo dpkg -i sitola-repo_*.deb

  - After the installation run *apt-get update* to update the package
    cache.

    `sudo apt-get update`

  - Install UltraGrid

    `sudo apt-get install ultragrid`

Consider updating your system configuration (follow [OS
Setup](OS-Setup-UltraGrid "wikilink")).

If you want to get the most fresh version of UltraGrid you can install
it with:

`sudo apt-get install ultragrid-nightly`



-->
### AppImage

Linux binary builds are distributed in a form of an [AppImage](https://appimage.org/).
AppImage is a format of SW distribution of a portable Linux application
without needing a superuser permissions. Available versions for
**x86\_64** (for **ARM** [scroll below](#arm)):

  - **continuous** -
    [UltraGrid-continuous-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-continuous-x86_64.AppImage)
     - **alternative** builds, eg. compiled against glibc 2.17 or supporting Kepler GPUs for **nvenc** can be obtained [here](https://ces.net/UltraGridAltBuilds).
  - version **1.10.3** -
    [UltraGrid-1.10.3-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/v1.10.3/UltraGrid-1.10.3-x86_64.AppImage)
  - version **1.10** -
    [UltraGrid-1.10-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/v1.10/UltraGrid-1.10-x86_64.AppImage)
  - version **1.9** -
    [UltraGrid-1.9-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/v1.9/UltraGrid-1.9-x86_64.AppImage)
  - version **1.8** -
    [UltraGrid-1.8-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/v1.8/UltraGrid-1.8-x86_64.AppImage)
  - version **1.7** -
    [UltraGrid-1.7-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/v1.7/UltraGrid-1.7-x86_64.AppImage)
  - version **1.6** -
    [UltraGrid-1.6-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/v1.6/UltraGrid-1.6-x86_64.AppImage)
  - version **1.5** -
    [UltraGrid-1.5.glibc2.17-x86\_64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/v1.5/UltraGrid-1.5.glibc2.17-x86_64.AppImage)

AppImage can be run without installing but there may occur small
incompatibilities. **Download** it:

    wget https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-continuous-x86_64.AppImage
    chmod a+x UltraGrid-continuous-x86_64.AppImage

Then, you can directly **run UltraGrid**:

`$ ./UltraGrid-continuous-x86_64.AppImage -v`

You may also need to load a *FUSE* module prior to running the AppImage:

`$ modprobe fuse # the module may be also added to /etc/modules`

If you see something like this:

`/tmp/.mount_UltraGk8iU7S/bin/uv: /lib/x86_64-linux-gnu/libc.so.6: version 'GLIBC_2.31' not found (required by /tmp/.mount_UltraGk8iU7S/bin/uv)`

That means that your distribution is no longer supported with binary builds (but you might still be able to compile UltraGrid from sources!)

Latest continuous (related to the date of testing) and AppImage v1.10.2 (for v1.10.3 see below) is **compatible** (tested - testcard+libavcodec+SDL, GUI) with (last checked 2026-01-21):

  - **Alma** Linux 10
  - **Arch Linux**
  - **Debian** 12, 13
  - **Fedora** 43
  - **openSUSE** Tumbleweed
  - **Ubuntu** 22.04, 24.04, 25.10

The current version **1.10.3** was not re-tested but there has not been
any disrupting changes that should have change the compatibility (except
of the changes in external libraries).

For rolling-release distributions (Arch, OpenSUSE Tumbleweed) the latest (relative to date of the test) version was tested. All distributions except Arch Linux are tested using a live medium (most common version used if multiple options, eg. _KDE_ for openSUSE).

Neither current version runs on:

  - **Alpine** Linux
  - **CentOS** 7 and 8, **Alma/Rocky** Linux 8.x and 9.x ([alternative builds](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-alt-glibc2.17-x86_64.AppImage) work)
  - **Debian** 10, 11 (the above alternative build should work)
  - in general _any_ distribution with _glibc < 2.35_ (can be verified eg. on [DistroWatch](https://distrowatch.com/search.php?pkg=glibc&relation=less&pkgver=2.26&distrorange=InLatest#pkgsearch))

The occasionally rebuild [alternative AppImage](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-alt-glibc2.17-x86_64.AppImage) is built with **CentOS 7** and requires at least _glibc_ 2.17.

#### ARM

There are 2 *experimental* AppImages for ARM Linux distributions:

  - **continuous ARM HF** -
    [UltraGrid-latest-armhf.AppImage](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-latest-armhf.AppImage)
    - based on **Raspberry Pi OS**, recommended for **Raspberry Pi**
    (requires version **2019-06-20**)
  - **continuous ARM 64** -
    [UltraGrid-latest-arm64.AppImage](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-latest-arm64.AppImage)
    - based on **Debian 10**

For instructions how to run the AppImage please look in the parent
section.

### Arch Linux

There exists an [AUR repository for UltraGrid](https://aur.archlinux.org/packages/ultragrid-git/).

## Windows binaries

  - **continuous build** -
    <https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-continuous-win64.zip>
  - version **1.10.3** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.10.3/UltraGrid-1.10.3-win64.zip>
  - version **1.10** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.10/UltraGrid-1.10-win64.zip>
  - version **1.9** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.9/UltraGrid-1.9-win64.zip>
  - version **1.8** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.8/UltraGrid-1.8-win64.zip>
  - version **1.7** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.7/UltraGrid-1.7-win64.zip>
  - version **1.6** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.6/UltraGrid-1.6-win64.zip>
  - version **1.5** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.5/UltraGrid-1.5-win64.zip>
  - version **1.4** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.4/UltraGrid-1.4-win32.zip>
  - version **1.3** -
    <https://github.com/CESNET/UltraGrid/releases/download/v1.3/UltraGrid-1.3-win32.zip>

## macOS binaries

For version 1.5 and below, it is necessary to allow to open apps from
unidentified developers on macOS. This requires additional steps on
macOS 10.15 Catalina. See
<https://www.geekrar.com/how-to-allow-third-party-apps-install-on-macos-catalina/>
for more details and tutorial.

  - **continuous build**
    [arm64](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-continuous-arm64.dmg)
    | [x86_64](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-continuous-x86_64.dmg)
    - most recent build, requires macOS at least **15** for x86_64 and **14** for arm64
  - **alternative build**
    [UltraGrid-nightly-alt.dmg](https://github.com/CESNET/UltraGrid/releases/download/continuous/UltraGrid-nightly-alt.dmg)
    - also current build, intended systems with older macOS versions
    (**10.12+**)
    - as the build is not notarized (possible from 10.15), you'll need to [explicitly allow the application](Media/macos-allow-unidentified.png)
  - version **1.10.3** (20th Feb 2026) [amd64](https://github.com/CESNET/UltraGrid/releases/download/v1.10.3/UltraGrid-1.10.3-arm64.dmg) | [x86_64](https://github.com/CESNET/UltraGrid/releases/download/v1.10.3/UltraGrid-1.10.3-x86_64.dmg)
    - requires macOS **15** for x86_64 and **14** for arm64
  - version **1.10** (14th Nov 2025) [amd64](https://github.com/CESNET/UltraGrid/releases/download/v1.10/UltraGrid-1.10-arm64.dmg) | [x86_64](https://github.com/CESNET/UltraGrid/releases/download/v1.10/UltraGrid-1.10-x86_64.dmg)
    - requires macOS **13** for x86_64 and **14** for arm64
  - version **1.9** (13th Feb 2024) [amd64](https://github.com/CESNET/UltraGrid/releases/download/v1.9/UltraGrid-arm64-1.9.dmg) | [x86_64](https://github.com/CESNET/UltraGrid/releases/download/v1.9/UltraGrid-x86_64-1.9.dmg)
  - version **1.8** (9th Dec 2022) <https://github.com/CESNET/UltraGrid/releases/download/v1.8/UltraGrid-1.8.dmg>
  - version **1.7** (9th Nov 2021)
    <https://github.com/CESNET/UltraGrid/releases/download/v1.7/UltraGrid-1.7.dmg>
  - version **1.6** (30th Jun 2020)
    <https://github.com/CESNET/UltraGrid/releases/download/v1.6/UltraGrid-1.6.dmg>
  - version **1.5** (8th Oct 2018)
    <https://github.com/CESNET/UltraGrid/releases/download/v1.5/UltraGrid-1.5.dmg>
  - version **1.4** (31st Mar 2017)
    [UltraGrid-1.4.dmg](https://github.com/CESNET/UltraGrid/releases/download/v1.4/UltraGrid-1.4.dmg)
  - version **1.3** (23rd Dec 2014)
    [UltraGrid-1.3-OSX.dmg](https://github.com/CESNET/UltraGrid/releases/download/v1.3/UltraGrid-1.3-OSX.dmg)

# Source

## Latest stable release

  - version **1.10.3** (released 20th Feb 2026)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.10.3.tar.gz),
    [zip](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.10.3.zip))

## Older versions

  - version **1.10** (released 14th Nov 2025)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.10.tar.gz),
    [zip](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.10.zip))
  - version **1.9** (released 13th Feb 2024)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.9.tar.gz),
    [zip](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.9.zip))
  - version **1.8** (released 9 Dec 2022)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.8.tar.gz),
    [zip](https://github.com/CESNET/UltraGrid/archive/refs/tags/v1.8.zip))
  - version **1.7** (released 9 Nov 2021)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.7.tar.gz),
    [zip](https://github.com/CESNET/UltraGrid/archive/v1.7.zip))
  - version **1.6** (released 30 Jun 2020)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.6.tar.gz),
    [zip](https://github.com/CESNET/UltraGrid/archive/v1.6.zip))
  - version **1.5** (released 8 Oct 2018)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.5.tar.gz),
    [zip](https://github.com/CESNET/UltraGrid/archive/v1.5.zip))
  - version **1.4** (released 31 Mar 2017)
    ([ultragrid-1.4.tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.4.tar.gz))
  - version **1.3** (released 23 Dec 2014)
    ([ultragrid-1.3.tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.3.tar.gz))
  - version **1.2**
    ([ultragrid-1.2.tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.2.tar.gz))

## Sources 

  - [GIT Repository (most recent, but may be unstable)](https://github.com/CESNET/UltraGrid.git)
  - [GIT Snapshot](https://github.com/CESNET/UltraGrid/archive/continuous.zip)
    ([tar.gz](https://github.com/CESNET/UltraGrid/archive/continuous.tar.gz))
