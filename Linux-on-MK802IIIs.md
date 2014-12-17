## Getting root

MK802IIIs came rooted so we only needed a virtual terminal app for Android.

We are using FLOSS [ConnectBot app](https://code.google.com/p/connectbot/) from [Fdroid](https://f-droid.org/)

## Installing GNU/Linux

Installing a GNU/Linux distribution on PC is as easy as downloading an _iso_ file, writing it into a CD or DVD and clicking "Next" on graphical installer.

Because the are hundreds (if not thousands) of different ARM devices with their own SoC, GNU/Linux installation on these devices has their own instructions.

Linux kernel and modules (_drivers_) are compiled ad-hoc for each type of device and distributed separately from user-space programs. The so-called _rootfs_ that contains software built for ARM architecture and are compatible with every ARM device.

Kernel and rootfs are interchangeable. There are available on the internet two (modified) versions of Linux that can run on the MK802IIIs: 3.0.8+ and 3.0.36+. The most used rootfs for our device is Picuntu 0.9, a modified version of Ubuntu 12.10.

We are using Linux 3.0.36+ and Picuntu 0.9 currently, but we will try to install a more recent version of Ubuntu or another ARM-compatible distribution as Debian, openSUSE or Fedora.

### Writing Linux kernel into device NAND

### Getting a _rootfs_

## Connecting to the internet
Driver module for MT5931 WiFi module, the one included in the MK802IIIs, is not mainlined on Linux. 

We have found the driver code *insert URL* but we have not succeeded installing this driver in the minicomputer.