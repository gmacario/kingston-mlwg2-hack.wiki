Introduction
============

TODO

Build the container
-------------------

```
$ cd easy-build/openwrt
```

Copy your local patches, custom scripts, etc to `easy-build/openwrt/build.local`

```
$ ./build.sh
```

Run the container
-----------------

```
$ ./run.sh
```

When logged as root@container

```
root@029a53d8cd99:/# su - build
```

Logged as build@container

```
$ cd ~/openwrt
$ git config --global user.email "gmacario@gmail.com"
$ git config --global user.name "Gianpaolo Macario"
$ git checkout master
$ git pull --all --prune
```

Apply incoming patch  https://patchwork.ozlabs.org/patch/427530/

```
$ git checkout -b try-new-patches master
$ : >target/linux/ramips/dts/MLWG2.dts
$ git add target/linux/ramips/dts/MLWG2.dts
$ git commit -s -m "Create empty file for the next patch to apply cleanly"
$ curl https://patchwork.ozlabs.org/patch/427530/mbox/ | git am
```

You may recreate the patch series with the following command

```
$ git format-patch master..try-new-patches
```

TODO: sh ~/openwrt-local-patches.sh

OLD
```
$ git checkout -b try-ldpinney-patch master
$ cat ~/20150111-1715-ldpinney_latest_files/mlwg2.patch | patch -p1
$ git add --all
$ git commit -m "Apply 2015-01-11 17:15 CET patch patch by L.D.Pinney"
```

Configure OpenWrt

```
$ cp ~/20150111-1715-ldpinney_latest_files/MLWG2.config .config
$ make menuconfig
```

(2015-01-12 00:46 CET) Start build

```
$ make
```

TODO TODO TODO TODO TODO TODO

Test the new OpenWrt image for MWLG2
====================================

Upgrade device with the new image

TODO

The serial console should then show

```
TODO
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
