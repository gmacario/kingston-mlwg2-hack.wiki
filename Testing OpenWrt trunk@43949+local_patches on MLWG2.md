Introduction
============

TODO

Prerequisites
-------------------

* Flash image `openwrt-ramips-mt7620-mlwg2-squashfs-sysupgrade.bin`
as detailed in [[Rebuilding OpenWrt for MLWG2]]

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

* Connect to the device via serial console, telnet (if no root password), or ssh (if root password configured)

Test the OpenWrt image for MWLG2
================================

(2015-01-12 22:23 CET)
Upgrade device with the new image (2015-01-12 18:05)

Power up MLWG2, wait until serial console shows

```
procd: - init complete -
```

From another PC, log into the MWLG2

Notice that we have restored a custom configuration
* changed device IP to 192.168.64.90 (default IP is 192.168.1.1)
* have also set root password (so telnet is disabled while SSH is enabled)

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
