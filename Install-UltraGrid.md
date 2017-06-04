Here you can download the **UltraGrid** for your computer. You can use either source release or binary packages suitable for your system.

Table of Contents
=================

* [Binaries](#binaries)
 * [Linux binaries](#linux-binaries)
  * [Fedora](#fedora)
   * [Ubuntu](#ubuntu)
    * [Debian 8 Jessie](#debian-8-jessie)
    * [Debian 9 Stretch](#debian-9-stretch)
    * [Ubuntu 14.04](#ubuntu-1404)
    * [Ubuntu 16.04](#ubuntu-1604)
 * [Windows binaries](#windows-binaries)
 * [macOS binaries](#macos-binaries)
* [Source](#source)
  * [Fedora, Ubuntu &amp; Debian](#fedora-ubuntu--debian)
  * [Latest stable release](#latest-stable-release)
* [Older versions](#older-versions)
 * [GIT Repository (Most recent, but unstable - we provide only limited support)](#git-repository-most-recent-but-unstable---we-provide-only-limited-support)
 * [GIT Snapshot (Updated nightly)](#git-snapshot-updated-nightly)


***


Binaries
--------

# Linux binaries

The Linux binaries are hosted in the repository of [Laboratory of Advanced Network Technologies](https://www.sitola.cz/wordpress/repository/en/). This repository holds certain 3rd party dependencies, namely RPM-fusion & CUDA repositories. If you encounter a problem with unmet dependencies, please reffer to repository installation instruction on repository homepage.

## Fedora 

UltraGrid is packaged using the SITOLA repository and default packaging systems, in order to install it you need to:

-   Install the SITOLA repository. To do this, download the latest sitola-repo package available for your distribution and install it (can be found in the <your-distro-name>/noarch subdir):

**Fedora 24:**

`wget http://obs.fi.muni.cz:82/sitola/Fedora_24/noarch/sitola-repo-2-64.1.noarch.rpm`

`sudo yum localinstall sitola-repo-2-64.1.noarch.rpm`

**Fedora 25:**

`wget http://obs.fi.muni.cz:82/sitola/Fedora_25/noarch/sitola-repo-2-64.1.noarch.rpm`

`sudo yum localinstall sitola-repo-2-64.1.noarch.rpm`

-   After the installation run `yum clean all`. The repository becomes available with first yum operation that requires metadata download (eg. yum list ultragrid\*). For example:

`sudo yum clean all`
`sudo yum list ultragrid*`

-   Install ultragrid

`yum install ultragrid`

Consider updating your system configuration (follow [[OS Setup|OS-Setup-UltraGrid)]]. If you wish to install Ultragrid including support for the 3rd party unpackaged software that is not available through normal repositories, consider installing the ultragrid-full package.

`yum install ultragrid-full`

If you want to use CUDA accelerated parts (eg. GPUJPEG), install CUDA.
<!--
`wget `[`http://developer.download.nvidia.com/compute/cuda/repos/fedora21/x86_64/cuda-repo-fedora21-7.0-28.x86_64.rpm`](http://developer.download.nvidia.com/compute/cuda/repos/fedora21/x86_64/cuda-repo-fedora21-7.0-28.x86_64.rpm)
`sudo yum localinstall cuda-repo-fedora21-7.0-28.x86_64.rpm`
-->
<span id="ubuntu"></span><span id="debian"></span>

## Ubuntu

UltraGrid is packaged using the SITOLA repository and default packaging systems. The latest release is usually packaged within a month following official release. In order to install it you need to:

-   Install the SITOLA repository. To do this, download the latest sitola-repo package available for your distribution and install it:

### Debian 8 Jessie

`wget http://obs.fi.muni.cz:82/sitola/Debian_80/all/sitola-repo_20170401_all.deb`

`sudo dpkg -i sitola-repo_20170401_all.deb`

### Debian 9 Stretch

`wget http://obs.fi.muni.cz:82/sitola/Debian_90/all/sitola-repo_20170401_all.deb`

`sudo dpkg -i sitola-repo_20170401_all.deb`

### Ubuntu 14.04

`wget http://obs.fi.muni.cz:82/sitola/Ubuntu_1404/all/sitola-repo_20170401_all.deb`

`sudo dpkg -i sitola-repo_20170401_all.deb`

### Ubuntu 16.04

`wget http://obs.fi.muni.cz:82/sitola/Ubuntu_1604/all/sitola-repo_20170401_all.deb`

`sudo dpkg -i sitola-repo_20170401_all.deb`

-   After the installation run *apt-get update* to update the package cache.

`sudo apt-get update`

-   Install ultragrid

`sudo apt-get install ultragrid`

Consider updating your system configuration (follow [[OS Setup|OS-Setup-UltraGrid)]]. If you wish to install Ultragrid including support for the 3rd party unpackaged software that is not available through normal repositories, consider installing the ultragrid-full package.

`sudo apt-get install ultragrid-full`

Or you can get most fresh version of UltraGrid with

`sudo apt-get install ultragrid-nightly`

## Windows binaries

-   version **1.4** - <https://github.com/CESNET/UltraGrid/releases/download/v1.4/UltraGrid-1.4-win32.zip>
-   version **1.3** - <https://github.com/CESNET/UltraGrid/releases/download/v1.3/UltraGrid-1.3-win32.zip>
-   **nightly build** - <https://github.com/CESNET/UltraGrid/releases/download/nightly/UltraGrid-nightly-win32.zip>

## macOS binaries

-   version **1.4** (31st Mar 2017) [UltraGrid-1.4.dmg](https://github.com/CESNET/UltraGrid/releases/download/v1.4/UltraGrid-1.4.dmg)

-   version **1.3** (23rd Dec 2014) [UltraGrid-1.3-OSX.dmg](https://github.com/CESNET/UltraGrid/releases/download/v1.3/UltraGrid-1.3-OSX.dmg)

-   **nightly build** - <https://github.com/CESNET/UltraGrid/releases/download/nightly/UltraGrid-nightly-macos.dmg>

Source
------

## Fedora, Ubuntu & Debian

### Latest stable release

-   version **1.4** (released 31st Mar 2017) ([ultragrid-1.4.tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.4.tar.gz))

### Older versions

-   version **1.3** (released 23rd Dec 2014) ([ultragrid-1.3.tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.3.tar.gz))

-   version **1.2** ([ultragrid-1.2.tar.gz](https://github.com/CESNET/UltraGrid/archive/v1.2.tar.gz))

### GIT Repository (Most recent, but unstable - we provide only limited support)

-   <https://github.com/CESNET/UltraGrid.git>

### GIT Snapshot (Updated nightly)

-   <https://github.com/CESNET/UltraGrid/archive/nightly.tar.gz>
