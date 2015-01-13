Introduction
============

This page documents a few tests made on the [OpenWrt](https://openwrt.org/) image
for the [Kingston MWLG2](http://wiki.openwrt.org/toh/kingston/mlwg2).

Prerequisites
-------------

* Flash image `openwrt-ramips-mt7620-mlwg2-squashfs-sysupgrade.bin`
on your MLWG2 as detailed in [[Rebuilding OpenWrt for MLWG2]].

```
gmacario@mv-linux-powerhorse:~⟫ cd ~/easy-build/build-openwrt/shared/output-20150112-1805
gmacario@mv-linux-powerhorse:~/easy-build/build-openwrt/shared/output-20150112-1805⟫ md5sum *.bin
a193f29cdf4af086f3d50e42f34c1e9b  openwrt-ramips-mt7620-mlwg2-initramfs-uImage.bin
c7a3fd5f50e8053160a71af58f864300  openwrt-ramips-mt7620-mlwg2-squashfs-sysupgrade.bin
gmacario@mv-linux-powerhorse:~/easy-build/build-openwrt/shared/output-20150112-1805⟫ grep mlwg2 md5sums  | md5sum -c -
openwrt-ramips-mt7620-mlwg2-initramfs-uImage.bin: OK
openwrt-ramips-mt7620-mlwg2-squashfs-sysupgrade.bin: OK
gmacario@mv-linux-powerhorse:~/easy-build/build-openwrt/shared/output-20150112-1805⟫
```

* (Optional) A terminal emulator connected to MLWG2 serial console as
described [here](http://wiki.openwrt.org/toh/kingston/mlwg2).

* A controlling PC

Test the MLWG2 with OpenWrt
===========================

Power up the MLWG2, wait until serial console shows

```
procd: - init complete -
```

From another PC, log into the MLWG2.

You may log into the MLWG2 via one of the following:
1. Serial console (preferred): From the serial console, type "Enter"
2. telnet (if no root password was configured in OpenWrt)
3. ssh (if root password configured)

The default IP address for the Ethernet interface is 192.168.1.1.

Notice that you may use the `uci` command to reconfigure networking
to take a free IP address of your local Ethernet.

```
$ ssh root@192.168.64.90
root@192.168.64.90's password:


BusyBox v1.22.1 (2015-01-12 17:55:47 UTC) built-in shell (ash)
Enter 'help' for a list of built-in commands.

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 CHAOS CALMER (Bleeding Edge, r43949)
 -----------------------------------------------------
  * 1 1/2 oz Gin            Shake with a glassful
  * 1/4 oz Triple Sec       of broken ice and pour
  * 3/4 oz Lime Juice       unstrained into a goblet.
  * 1 1/2 oz Orange Juice
  * 1 tsp. Grenadine Syrup
 -----------------------------------------------------
root@OpenWrt:~#
```

Inspect runtime
---------------

### cat /proc/version

```
TODO
```

### cat /proc/cmdline

```
TODO
```

### cat /proc/cpuinfo

```
TODO
```

### cat /proc/filesystems

```
TODO
```

### cat /proc/meminfo

```
TODO
```

### cat /proc/mounts

```
TODO
```

### cat /proc/mtd

```
TODO
```

### ls -la /

```
TODO
```

### ls -la /etc

```
TODO
```

### cat /etc/inittab

```
TODO
```

### cat /etc/init.d/rcS

```
TODO
```

Verify networking
-----------------

### ifconfig -a

```
TODO
```

Verify GPIO
-----------------

### TODO

```
TODO
```

<!-- EOF -->
