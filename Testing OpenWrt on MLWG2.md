Introduction
------------

Testing file (from 20150107-1419-OpenWrt_CC_Images):

```
gmacario@kruk:/var/lib/tftpboot$ md5sum openwrt-ramips-mt7620-mlwg2-initramfs-uImage.bin
77cb0c12ac27977698979b860315cc42  openwrt-ramips-mt7620-mlwg2-initramfs-uImage.bin
gmacario@kruk:/var/lib/tftpboot$
```

loaded via TFTP on my Kingston MobileLite Wireless G2.

Prerequisites
-------------

* Serial console for the MLWG2 - See [xxx] for details
* A USB to 3.3V TTL dongle
* A terminal emulator to control the serial console - See [xxx]
* A machine configured as a TFTP server - See [xxx]
* Ethernet cable to connect the MLWG2 to the TFTP server

Preparation
-----------

Connect the machine running the terminal emulator to the MLWG2 serial port.

Launch the terminal emulator to control the MLWG2 serial console
* Parameters: COMx:57600,8,n,1

Connect the Ethernet port in the MLWG2 to the TFTP server via the Ethernet cable

Booting OpenWrt from TFTP
-------------------------

Keep the RESET button pressed, then turn on the MLWG2
while pressing the "1" key on the terminal emulator.

```
TODO: Paste contents from 20150109-1413-mlwg2-openwrt-boot.txt
```

Provide the following parameters to the bootloader:

* TODO

Watch the serial console for the following messages

```
...
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
procd: - early -
procd: - watchdog -
procd: - ubus -
procd: - init -
Please press Enter to activate this console.
```

Press "Enter" to activate the console on the serial port.

```
procd: Console is alive


BusyBox v1.22.1 (2015-01-06 02:30:44 CST) built-in shell (ash)
Enter 'help' for a list of built-in commands.

procd: - watchdog -
  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 CHAOS CALMER (Bleeding Edge, r43860)
 -----------------------------------------------------
  * 1 1/2 oz Gin            Shake with a glassful
  * 1/4 oz Triple Sec       of broken ice and pour
  * 3/4 oz Lime Juice       unstrained into a goblet.
  * 1 1/2 oz Orange Juice
  * 1 tsp. Grenadine Syrup
 -----------------------------------------------------
root@OpenWrt:/#
```

You can now control the MLWG2 through the shell.

Inspecting runtime
------------------

### cat /proc/version

```
root@OpenWrt:/# cat /proc/version
Linux version 3.14.27 (brown@brown) (gcc version 4.8.3 (OpenWrt/Linaro GCC 4.8-2014.04 r43857) ) #12 Wed Jan 7 07:13:00 CST 2015
root@OpenWrt:/#
```

### cat /proc/cmdline

```
root@OpenWrt:/# cat /proc/cmdline
console=ttyS0,57600 rootfstype=squashfs,jffs2
root@OpenWrt:/#
```

### cat /proc/cpuinfo

```
root@OpenWrt:/# cat /proc/cpuinfo
system type             : Ralink MT7620N ver:2 eco:6
machine                 : Kingston MLWG2
processor               : 0
cpu model               : MIPS 24KEc V5.0
BogoMIPS                : 766.77
wait instruction        : yes
microsecond timers      : yes
tlb_entries             : 32
extra interrupt vector  : yes
hardware watchpoint     : yes, count: 4, address/irw mask: [0x0ffc, 0x0ffc, 0x0ffb, 0x0ffb]
isa                     : mips1 mips2 mips32r1 mips32r2
ASEs implemented        : mips16 dsp
shadow register sets    : 1
kscratch registers      : 0
core                    : 0
VCED exceptions         : not available
VCEI exceptions         : not available

root@OpenWrt:/#
```

### cat /proc/filesystems

```
root@OpenWrt:/# cat /proc/filesystems
nodev   sysfs
nodev   rootfs
nodev   ramfs
nodev   bdev
nodev   proc
nodev   tmpfs
nodev   debugfs
nodev   sockfs
nodev   pipefs
nodev   devpts
        squashfs
nodev   jffs2
nodev   overlayfs
nodev   mtd_inodefs
        ext3
        ext2
        ext4
        vfat
        msdos
root@OpenWrt:/#
```

### cat /proc/mounts

```
root@OpenWrt:/# cat /proc/mounts
rootfs / rootfs rw 0 0
proc /proc proc rw,noatime 0 0
sysfs /sys sysfs rw,noatime 0 0
tmpfs /tmp tmpfs rw,nosuid,nodev,noatime 0 0
tmpfs /dev tmpfs rw,relatime,size=512k,mode=755 0 0
devpts /dev/pts devpts rw,relatime,mode=600 0 0
debugfs /sys/kernel/debug debugfs rw,noatime 0 0
root@OpenWrt:/#
```

### cat /proc/mtd

```
root@OpenWrt:/# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00030000 00010000 "u-boot"
mtd1: 00010000 00010000 "u-boot-env"
mtd2: 00010000 00010000 "factory"
mtd3: 00f60000 00010000 "firmware"
mtd4: 00050000 00010000 "user-config"
root@OpenWrt:/#
```

### ls -la /

```
root@OpenWrt:/# ls -la /
drwxr-xr-x   16 root     root             0 Jan  1  1970 .
drwxr-xr-x   16 root     root             0 Jan  1  1970 ..
drwxr-xr-x    2 root     root             0 Jan  7 13:12 bin
drwxr-xr-x    5 root     root           800 Jan  7 13:09 dev
drwxr-xr-x   14 root     root             0 Jan  7 13:09 etc
-rwxr-xr-x    1 root     root            78 Jul 31 13:34 init
drwxr-xr-x   12 root     root             0 Jan  7 13:12 lib
drwxr-xr-x    2 root     root             0 Jan  7 13:12 mnt
drwxr-xr-x    2 root     root             0 Jan  7 13:12 overlay
dr-xr-xr-x   40 root     root             0 Jan  1  1970 proc
drwxr-xr-x    2 root     root             0 Jan  7 13:12 rom
drwxr-xr-x    2 root     root             0 Jan  7 13:12 root
drwxr-xr-x    2 root     root             0 Jan  7 13:12 sbin
dr-xr-xr-x   11 root     root             0 Jan  1  1970 sys
drwxrwxrwt   12 root     root           340 Jan  7 13:09 tmp
drwxr-xr-x    6 root     root             0 Jan  7 13:12 usr
lrwxrwxrwx    1 root     root             4 Jan  7 13:12 var -> /tmp
drwxr-xr-x    4 root     root             0 Jan  7 13:12 www
root@OpenWrt:/#
```

### ls -la /etc

```
root@OpenWrt:/# ls -la /etc
drwxr-xr-x   14 root     root             0 Jan  7 13:09 .
drwxr-xr-x   16 root     root             0 Jan  1  1970 ..
lrwxrwxrwx    1 root     root             7 Jan  7 13:12 TZ -> /tmp/TZ
-rw-r--r--    1 root     root           662 Jan  7 13:08 banner
-rw-r--r--    1 root     root           408 Oct 20 18:55 banner.failsafe
drwxr-xr-x    2 root     root             0 Jan  7 13:12 board.d
-rw-r--r--    1 root     root           338 Jan  7 13:09 board.json
drwxr-xr-x    2 root     root             0 Jan  7 13:09 config
drwxr-xr-x    2 root     root             0 Jan  7 13:12 crontabs
-rw-r--r--    1 root     root            76 Jan  7 13:08 device_info
-rwxr-xr-x    1 root     root          3927 Jan  5 22:37 diag.sh
-rw-r--r--    1 root     root          1368 Jan  7 13:08 dnsmasq.conf
drwx------    2 root     root             0 Jan  7 13:09 dropbear
-rw-r--r--    1 root     root            38 Jan  7 13:08 e2fsck.conf
-rw-r--r--    1 root     root             0 Jan  7 13:09 ethers
-rw-r--r--    1 root     root           352 Jan  7 13:08 firewall.user
lrwxrwxrwx    1 root     root            10 Jan  7 13:12 fstab -> /tmp/fstab
-rw-r--r--    1 root     root           123 Jul 31 13:34 group
-rw-r--r--    1 root     root            20 Jul 31 13:34 hosts
-rw-r--r--    1 root     root           326 Jan  7 13:08 hotplug-preinit.json
drwxr-xr-x    7 root     root             0 Jan  7 13:12 hotplug.d
-rw-r--r--    1 root     root          1657 Jan  7 13:08 hotplug.json
drwxr-xr-x    2 root     root             0 Jan  7 13:12 init.d
-rw-r--r--    1 root     root           101 Jul 31 13:34 inittab
-rw-------    1 root     root         10926 Jan  7 13:07 login.defs
drwxr-xr-x    2 root     root             0 Jan  7 13:12 modules-boot.d
drwxr-xr-x    2 root     root             0 Jan  7 13:12 modules.d
lrwxrwxrwx    1 root     root            12 Jan  7 13:12 mtab -> /proc/mounts
-rw-r--r--    1 root     root           225 Jan  7 13:08 openwrt_release
-rw-r--r--    1 root     root             7 Jan  7 13:08 openwrt_version
-rw-r--r--    1 root     root           873 Jan  7 13:08 opkg.conf
-rw-r--r--    1 root     root           190 Jul 31 13:34 passwd
drwxr-xr-x    2 root     root             0 Jan  7 13:12 ppp
-rwxr-xr-x    1 root     root           952 Jul 31 13:34 preinit
-rw-r--r--    1 root     root           530 Oct 20 18:55 profile
-rw-r--r--    1 root     root          2478 Jul 31 13:34 protocols
drwxr-xr-x    2 root     root             0 Jan  7 13:12 rc.button
-rwxr-xr-x    1 root     root          2354 Jul 31 13:34 rc.common
drwxr-xr-x    2 root     root             0 Jan  7 13:09 rc.d
-rw-r--r--    1 root     root           132 Jul 31 13:34 rc.local
lrwxrwxrwx    1 root     root            16 Jan  7 13:12 resolv.conf -> /tmp/resolv.conf
-rw-r--r--    1 root     root          3017 Jul 31 13:34 services
-rw-------    1 root     root           115 Jul 31 13:34 shadow
-rw-r--r--    1 root     root             9 Jul 31 13:34 shells
-rw-r--r--    1 root     root           913 Aug 20 20:37 sysctl.conf
-rw-r--r--    1 root     root           128 Jul 31 13:34 sysupgrade.conf
drwxr-xr-x    2 root     root             0 Jan  7 13:09 uci-defaults
-rw-------    1 root     root           818 Jan  7 13:08 vsftpd.conf
root@OpenWrt:/#
```

### cat /etc/inittab

```
root@OpenWrt:/# cat /etc/inittab
::sysinit:/etc/init.d/rcS S boot
::shutdown:/etc/init.d/rcS K shutdown
::askconsole:/bin/ash --login
root@OpenWrt:/#
```

### ps

```
root@OpenWrt:/# ps
  PID USER       VSZ STAT COMMAND
    1 root      1432 S    /sbin/procd
    2 root         0 SW   [kthreadd]
    3 root         0 SW   [ksoftirqd/0]
    4 root         0 SW   [kworker/0:0]
    5 root         0 SW<  [kworker/0:0H]
    6 root         0 SW   [kworker/u2:0]
    7 root         0 SW<  [khelper]
    8 root         0 SW   [kworker/u2:1]
   69 root         0 SW<  [writeback]
   72 root         0 SW<  [bioset]
   74 root         0 SW<  [kblockd]
  110 root         0 SW   [kswapd0]
  157 root         0 SW   [fsnotify_mark]
  184 root         0 SW   [spi32766]
  222 root         0 SW<  [deferwq]
  231 root         0 SW   [khubd]
  299 root         0 SW   [kworker/0:2]
  384 root       892 S    /sbin/ubusd
  385 root      1532 S    /bin/ash --login
  554 root         0 SW<  [ipv6_addrconf]
  639 root         0 SW<  [cfg80211]
  866 root      1052 S    /sbin/logd -S 16
  898 root      1552 S    /sbin/netifd
  920 root      1188 S    /usr/sbin/odhcpd
  972 root      1520 S    /usr/sbin/telnetd -F -l /bin/login.sh
  986 root      1536 S    /usr/sbin/uhttpd -f -h /www -r OpenWrt -x /cgi-bin -
  991 root      1012 S    /usr/sbin/vsftpd
 1055 root      1524 S    /usr/sbin/ntpd -n -S /usr/sbin/ntpd-hotplug -p 0.ope
 1092 nobody     972 S    /usr/sbin/dnsmasq -C /var/etc/dnsmasq.conf -k
 1183 root      1148 S    /usr/sbin/dropbear -F -P /var/run/dropbear.1.pid -p
 1244 root      1524 R    ps
root@OpenWrt:/#
```

Verify networking
-----------------

### ifconfig -a

```
root@OpenWrt:/# ifconfig -a
br-lan    Link encap:Ethernet  HWaddr 00:26:B7:08:E0:A2
          inet addr:192.168.1.1  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fd3c:cc8a:ebd0::1/60 Scope:Global
          inet6 addr: fe80::226:b7ff:fe08:e0a2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:1095 errors:0 dropped:0 overruns:0 frame:0
          TX packets:75 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:115531 (112.8 KiB)  TX bytes:8466 (8.2 KiB)

eth0      Link encap:Ethernet  HWaddr 00:26:B7:08:E0:A2
          inet6 addr: fe80::226:b7ff:fe08:e0a2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:1300 errors:0 dropped:0 overruns:0 frame:0
          TX packets:59 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:165186 (161.3 KiB)  TX bytes:8347 (8.1 KiB)
          Interrupt:5

eth0.1    Link encap:Ethernet  HWaddr 00:26:B7:08:E0:A2
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:1299 errors:0 dropped:11 overruns:0 frame:0
          TX packets:51 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:141567 (138.2 KiB)  TX bytes:6242 (6.0 KiB)

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:2606 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2606 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:179966 (175.7 KiB)  TX bytes:179966 (175.7 KiB)

wlan0     Link encap:Ethernet  HWaddr 00:26:B7:08:E0:A2
          BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

root@OpenWrt:/#
```

### cat /etc/config/network

```
root@OpenWrt:/# cat /etc/config/network

config interface 'loopback'
        option ifname 'lo'
        option proto 'static'
        option ipaddr '127.0.0.1'
        option netmask '255.0.0.0'

config globals 'globals'
        option ula_prefix 'fd3c:cc8a:ebd0::/48'

config interface 'lan'
        option ifname 'eth0.1'
        option force_link '1'
        option macaddr '00:26:b7:08:e0:a2'
        option type 'bridge'
        option proto 'static'
        option ipaddr '192.168.1.1'
        option netmask '255.255.255.0'
        option ip6assign '60'

root@OpenWrt:/#
```

### cat /etc/config/wireless

```
root@OpenWrt:/# cat /etc/config/wireless
config wifi-device  radio0
        option type     mac80211
        option channel  11
        option hwmode   11g
        option path     '10180000.wmac'
        option htmode   HT20
        # REMOVE THIS LINE TO ENABLE WIFI:
        option disabled 1

config wifi-iface
        option device   radio0
        option network  lan
        option mode     ap
        option ssid     OpenWrt
        option encryption none

root@OpenWrt:/#
```

### Reconfigure networking

From the serial console use the `uci` command to take a static
IP address in your local network and use Google DNS
(replace `x` and `y` appropriately)

```
$ uci set network.lan.netmask=255.255.255.0
$ uci set network.lan.ipaddr=192.168.x.y
$ uci set network.lan.gateway=192.168.x.z
$ uci set network.lan.broadcast=192.168.x.255
$ uci set network.lan.dns="8.8.4.4 8.8.8.8"
$ uci commit network
```

As an alternative, directly edit file `/etc/config/network`

```
$ vi /etc/config/network
```

Then restart networking

```
$ /etc/init.d/network restart
```

TODO: Configure WiFi

```
TODO: uci set wireless.@wifi-device[0].disabled=0
TODO: uci commit wireless
```

Verify that the network configuration has changed accordingly
(in this example we had `network.lan.ipaddr=192.168.12.50`)

```
root@OpenWrt:/# ifconfig
br-lan    Link encap:Ethernet  HWaddr 00:26:B7:08:E0:A2
          inet addr:192.168.12.50  Bcast:192.168.12.255  Mask:255.255.255.0
          inet6 addr: fdb9:de23:f3ae::1/60 Scope:Global
          inet6 addr: fe80::226:b7ff:fe08:e0a2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:23 errors:0 dropped:0 overruns:0 frame:0
          TX packets:12 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:2072 (2.0 KiB)  TX bytes:1520 (1.4 KiB)

eth0      Link encap:Ethernet  HWaddr 00:26:B7:08:E0:A2
          inet6 addr: fe80::226:b7ff:fe08:e0a2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:934 errors:0 dropped:1 overruns:0 frame:0
          TX packets:64 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000
          RX bytes:130692 (127.6 KiB)  TX bytes:9079 (8.8 KiB)
          Interrupt:5

eth0.1    Link encap:Ethernet  HWaddr 00:26:B7:08:E0:A2
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:24 errors:0 dropped:0 overruns:0 frame:0
          TX packets:13 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:2118 (2.0 KiB)  TX bytes:1566 (1.5 KiB)

lo        Link encap:Local Loopback
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:2126 errors:0 dropped:0 overruns:0 frame:0
          TX packets:2126 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0
          RX bytes:147326 (143.8 KiB)  TX bytes:147326 (143.8 KiB)

root@OpenWrt:/#
```

Perform some tests:
1. From the MLWG2, try pinging another host in the same subnet -
for instance, the TFTP server
```
# ping <tftp_server_ip>
```
2. Now try pinging a well known server - for instance, Google DNS
```
# ping 8.8.8.8
```
3. From the TFTP server do a port scan of the MLWG2
```
$ sudo nmap <device_ip>
```

Sample result (in this example we had `tftp_server_ip=192.168.12.20` and `device_ip=192.168.12.50`):

```
gmacario@kruk:~$ sudo nmap 192.168.12.50

Starting Nmap 6.40 ( http://nmap.org ) at 2015-01-09 15:21 CET
Nmap scan report for denerg12050.polito.it (192.168.12.50)
Host is up (0.00043s latency).
Not shown: 995 closed ports
PORT   STATE SERVICE
21/tcp open  ftp
22/tcp open  ssh
23/tcp open  telnet
53/tcp open  domain
80/tcp open  http
MAC Address: 00:26:B7:08:E0:A2 (Kingston Technology Company)

Nmap done: 1 IP address (1 host up) scanned in 90.79 seconds
gmacario@kruk:~$
```

Accessing OpenWrt web interface
-------------------------------

Prerequisites:
1. Ethernet networking properly setup.
2. Another machine on the same Ethernet segment with a recent web browser

From the other machine browse the device (example: http://129.168.12.50/)

> Authorization Required
>
> Please enter your usename and password.
>
> * Username: root
> * Password:

Note: the first time you power up the device there is no password and you can just select "Login".

You will be reminded

> No password set!
>
> There is no password set on this router.
> Please configure a root password to protect the web interface and enable SSH.
>
> Go to password configuration...

From LuCI: System > Administration

> Router Password
>
> Changes the administrator password for accessing the device
>
> * Password:
> * Confirmation:

Provide a new password, then select "Save & Apply".

Flashing OpenWrt image on the MLWG2
-----------------------------------

From LuCI: System > Backup / Flash Firmware

Flash new firmware image - Upload a sysupgrade-compatible image here to replace the running firmware. Check "Keep settings" to retain the current configuration (requires an OpenWrt compatible firmware image).

* Keep settings: Yes
* Image: .../20150107-1419-OpenWrt_CC_images/openwrt-ramips-mt7620-mlwg2-squashfs-sysupgrade.bin

Then select "Flash image..."

> Flash Firmware - Verify
>
> The flash image was uploaded.
> Below is the checksum and file size listed, compare them with the original
> file to ensure data integrity.
> Click "Proceed" below to start the flash procedure.
>
> * Checksum: 5e413331373e88978fde018724b723a0
> * Size: 6.75 MB (15.38 MB available)
> * Configuration files will be kept.

Verify that the displayed checksum matches the one returned by "md5sum _filename_".

Select "Proceed"

> DO NOT POWER OFF THE DEVICE

(optional) Verify running processes from the serial console

```
root@OpenWrt:/# ps
  PID USER       VSZ STAT COMMAND
    1 root      1496 S    /sbin/procd
    2 root         0 SW   [kthreadd]
    3 root         0 SW   [ksoftirqd/0]
    4 root         0 SW   [kworker/0:0]
    5 root         0 SW<  [kworker/0:0H]
    6 root         0 SW   [kworker/u2:0]
    7 root         0 SW<  [khelper]
    8 root         0 SW   [kworker/u2:1]
   69 root         0 SW<  [writeback]
   72 root         0 SW<  [bioset]
   74 root         0 SW<  [kblockd]
  110 root         0 SW   [kswapd0]
  157 root         0 SW   [fsnotify_mark]
  184 root         0 RW   [spi32766]
  222 root         0 SW<  [deferwq]
  231 root         0 SW   [khubd]
  384 root      1532 S    /bin/ash --login
  553 root         0 SW<  [ipv6_addrconf]
  638 root         0 SW<  [cfg80211]
  985 root      1520 S    /usr/sbin/telnetd -F -l /bin/login.sh
 3853 root         0 SW   [kworker/0:2]
 5377 root      1624 S    {sysupgrade} /bin/sh /sbin/sysupgrade /tmp/firmware.
 5414 root      1624 S    {sysupgrade} /bin/sh /sbin/sysupgrade /tmp/firmware.
 5415 root       960 R    mtd -j /tmp/sysupgrade.tgz write - firmware
 5421 root      1516 S    cat /tmp/firmware.img
 5423 root      1524 R    ps
root@OpenWrt:/#
```

FIXME: The system has rebooted and reverted to the factory RaLink firmware (WHY???)

```
root@OpenWrt:/#
root@OpenWrt:/#
root@OpenWrt:/#
root@OpenWrt:/# [  582.140000] reboot: Restarting system


U-Boot 1.1.3 (Dec 30 2013 - 10:32:24)

Board: Ralink APSoC DRAM:  64 MB
relocate_code Pointer at: 83fb4000
enable ephy clock...done. rf reg 29 = 5
SSC disabled.
******************************
Software System Reset Occurred
******************************
spi_wait_nsec: 29
```

TODO

Verify GPIO
-----------------

### TODO

```
TODO
```

<!-- EOF -->
