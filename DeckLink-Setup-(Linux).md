This page describes how to install Centaurus card drivers for Linux operating systems.

Download
--------

Please visit [BlackMagic web](http://www.blackmagic-design.com/support/) and download (preferably latest) drivers for your card.

Extraction
----------

To add support for Blackmagic capture cards on Linux navigate to the `DeckLink/Driver/` subdirectory, choose a driver archive according to the architecture of your machine (i386/x86_64) and extract the chosen package. In the following we assume you have chosen `DesktopVideo-8.0.1-x86_64`.

`tar -xzf DesktopVideo-8.0.1-x86_64.tar.gz`

Instalation
-----------

-   There are three ways of installing the driver onto your system - installing distro packages, manually or via DKMS. By using DKMS the driver will be automatically updated for you when you upgrade to a new kernel.
-   In either case ensure that you have the kernel header files installed for your current kernel. Check for the directory `/lib/modules/$(uname -r)/build/`. Compilation of the driver requires a Linux 2.6 kernel with version 2.6.23 or higher.

### Installing distribution-specific packages

This is probably the easiest way and it is recommended wheather possible. You just install a package (DesktopVideo) for you distribution by your package manager (dpkg, yum...). You can also install MediaExpress, which is simple capture/display application for Blackmagic cards but this is not required for UG.

### Manual instalation

After the package is extracted, enter it and copy its content

     #as root
     cd DesktopVideo-8.0.1rc4-x86_64/
     cp -R ./usr/src/DesktopVideo-8.0.1rc4-x86_64/ /usr/src/
     cp ./usr/bin/* /usr/bin/
     cp ./etc/udev/rules.d/* /etc/udev/rules.d/
     mkdir -p /usr/lib/blackmagic
     cp -r ./usr/lib64/* /usr/lib/
     cp ./etc/xdg/autostart/* /etc/xdg/autostart/
     ldconfig

To install the driver manually, navigate to the `/usr/src/DesktopVideo-8.0.1rc4/` directory and compile the driver

     cd /usr/src/DesktopVideo-8.0.1rc4/
     make #create driver

When the driver is compiled, copy the driver to the appropriate directory and load it

     cp blackmagic.ko /lib/modules/$(uname -r)/kernel/drivers
     depmod -a
     modprobe blackmagic #load driver module

### Semi-manual Instalation via DKMS

After the package is extracted, enter it and copy its content

      #as root
      cd DesktopVideo-8.0.1rc4-x86_64/
      cp -R ./usr/src/DesktopVideo-8.0.1rc4-x86_64/ /usr/src/
      cp ./usr/bin/* /usr/bin/
      cp ./etc/udev/rules.d/* /etc/udev/rules.d/
      mkdir -p /usr/lib/blackmagic
      cp -r ./usr/lib64/* /usr/lib/
      cp ./etc/xdg/autostart/* /etc/xdg/autostart/
      ldconfig

Then enter to directory `/usr/src/DesktopVideo-8.0.1rc4-x86_64/` and build the driver with dkms tool.

      #as root
      dkms add -m DeckLink -v 7.5.2
      dkms build -m DeckLink -v 7.5.2
      dkms install -m DeckLink -v 7.5.2

-   To activate driver once installed:

` modprobe blackmagic`

### Notes

There is currently issue with Linux kernels 3.0.23-3.0.xx and Blackmagic driver 9.5a9 (eg. Ubuntu 11.10 kernel). The build fails due to change in Linux kernel ABI. It suffices to replace line in /var/lib/dkms/desktopvideo/9.5a9/source/blackmagic_lib.c:759 :

`#if LINUX_VERSION_CODE >= KERNEL_VERSION(3, 2, 0)`

with

`#if LINUX_VERSION_CODE >= KERNEL_VERSION(3, 0, 23) `

We have reported it to Blackmagic Design and according to their response they have enqueued the change into next driver release so the tweak won't be needed after that. Anyway, it is still needed as for 3th Jun 2012.

### Firmware update

You may want to check dmesg after correctly loaded blackmagic module, you should see something like this:

     [  917.125846] blackmagic: Loading driver (version: 8.0.1rc4)
     [  917.125964] blackmagic_driver 0000:24:00.0: PCI INT A -> GSI 16 (level, low) -> IRQ 16
     [  917.125973] blackmagic_driver 0000:24:00.0: setting latency timer to 64
     [  917.126016] blackmagic_driver 0000:24:00.0: setting latency timer to 64
     [  919.256071] blackmagic: Successfully loaded device "blackmagic0" [pci@0000:24:00.0]

If you encounter this message:

`[   11.073168] blackmagic: hardware device is not usable, please run firmware utility to check firmware version status`

You will need to upgrade card firmware:

`BlackmagicFirmwareUpdater status`

tells which card needs update, and then execute:

`BlackmagicFirmwareUpdater update`

More verbose HOWTO is [here](http://opencast.jira.com/wiki/display/MH/Blackmagic+Design+Intensity+Pro+%28PCIe%29+HDMI).
