## Getting root

[MK802IIIs](MK802IIIs-computer) came rooted so we only needed a virtual terminal app for Android. Just in case of needing root, follow [this instructions](http://hwswbits.blogspot.com.es/2013/09/root-rockchip-stickstablets-from-linux.html).

We are using FLOSS [ConnectBot app](https://code.google.com/p/connectbot/) from [Fdroid](https://f-droid.org/)

## Installing GNU/Linux

Installing a GNU/Linux distribution on PC is as easy as downloading an _iso_ file, writing it into a CD or DVD and clicking "Next" on graphical installer.

Because the are hundreds (if not thousands) of different ARM devices with their own SoC, GNU/Linux installation on these devices has their own instructions.

Linux kernel and modules (_drivers_) are compiled ad-hoc for each type of device and distributed separately from user-space programs. The so-called _rootfs_ that contains software built for ARM architecture and are compatible with every ARM device.

Kernel and rootfs are interchangeable. There are two (modified) versions of Linux that can run on the MK802IIIs available on the internet: 3.0.8+ and 3.0.36+. The most used rootfs for our device is Picuntu 0.9, a modified version of Ubuntu 12.10.

We are using Linux 3.0.36+ and Picuntu 0.9 currently, but we will try to install a more recent version of Ubuntu or [another ARM-compatible distribution](http://hwswbits.blogspot.com.es/2013/11/your-own-official-linux-distro-in-sd.html) as Debian, [openSUSE](http://hwswbits.blogspot.com.es/2013/12/opensuse-for-rockchip-arm-devices.html) or Fedora.

### Writing Linux kernel into device NAND

*[Detailed information about Linux on NAND](http://linux-rockchip.info/mw/index.php?title=Linux_on_NAND)*

Kernel in some ARM devices is not located in /boot folder but in an internal NAND memory. MK802IIIs, based on RK3066 SoC, is one of these devices.
An application called [RKFlashtool](https://github.com/neo-technologies/rkflashtool) is needed for writing Linux into NAND from a PC. RKFlashtool is command-line based but there is also a GUI called [RKFlashtool-GUI](https://github.com/Enverbalalic/RKFlashtool-GUI).

Linux kernel compilation instructions: http://hwswbits.blogspot.com.es/2013/03/compiling-picuntu-kernel-ubuntu-linux.html

http://hwswbits.blogspot.com.es/2013/10/booting-to-linux-instead-of-android.html

### Getting a _rootfs_

## Connecting to the internet

Driver module for MT5931 WiFi module, the one included in the MK802IIIs, is not mainlined on Linux. 

We have found the [driver code and](https://github.com/RubCaj/MK802IIIS/tree/master/mt5931_src/drivers/net/wireless/mt5931) [install instructions](https://github.com/aloksinha2001/picuntu-3.0.8-alok/issues/2#issuecomment-19883047) but we have not succeeded installing this driver in the minicomputer.

Maybe we could try with .ko files from [here](https://github.com/VeronicaEC/veronicaec.github.io/tree/master/MK808/Rockchip_TOOLS/Modules_RK3066) or compile [this kernel](https://github.com/usumfabricae/Linux3188).

## Bluetooth

MK802IIIs includes a Mediatek MT6622 bluetooth module. Eva doesn't need bluetooth communication, but we have found a [linux driver code](https://github.com/usumfabricae/MT6622_hciattach)

## GPU

MK802IIIs has a Mali 400 GPU.

Not tested install instructions:

* http://hwswbits.blogspot.in/2013/04/3d-hw-acceleration-on-picuntu-linux.html