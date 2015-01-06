Prerequisite: create file "xxx" on root directory of USB pendrive (see [[Get a command shell on MLWG2]]), then

```
$ telnet 192.168.101.254
```
Login as admin to get a BusyBox shell.

#### cat /proc/version
Result
```
Linux version 2.6.36+ (root@CVS2) (gcc version 3.4.2) #5 Thu Jun 19 15:46:56 CST 2014
```

#### cat /proc/cmdline
Result
```
console=ttyS1,57600n8 root=/dev/ram0 console=ttyS0
```

#### cat /proc/cpuinfo
Result
```
system type             : Ralink SoC
processor               : 0
cpu model               : MIPS 24Kc V5.0
BogoMIPS                : 386.04
wait instruction        : yes
microsecond timers      : yes
tlb_entries             : 32
extra interrupt vector  : yes
hardware watchpoint     : yes, count: 4, address/irw mask: [0x0004, f8, 0x0e63]
ASEs implemented        : mips16 dsp
shadow register sets    : 1
core                    : 0
VCED exceptions         : not available
VCEI exceptions         : not available
```

#### cat /proc/filesystems
TODO

#### cat /proc/mounts
Result
```
rootfs / rootfs rw 0 0
proc /proc proc rw,relatime 0 0
none /var ramfs rw,relatime 0 0
none /tmp ramfs rw,relatime 0 0
none /media ramfs rw,relatime 0 0
none /sys sysfs rw,relatime 0 0
none /dev/pts devpts rw,relatime,mode=600 0 0
none /proc/bus/usb usbfs rw,relatime 0 0
none /etc ramfs rw,relatime 0 0
mdev /dev ramfs rw,relatime 0 0
devpts /dev/pts devpts rw,relatime,mode=600 0 0
/dev/mtdblock5 /etc/config jffs2 rw,relatime 0 0
/dev/sda1 /media/USB1 vfat rw,relatime,fmask=0000,dmask=0000,allow_utime=0022,codepage=cp950,iocharset=utf8,shortname=mixed,errors=remount-ro 0 0
```

#### cat /proc/mtd
Result
```
dev:    size   erasesize  name
mtd0: 00030000 00010000 "Bootloader"
mtd1: 00010000 00010000 "Config"
mtd2: 00010000 00010000 "Factory"
mtd3: 007b0000 00010000 "KernelA"
mtd4: 007b0000 00010000 "KernelB"
mtd5: 00050000 00010000 "User_CFG"
```

#### ls -la /etc
TODO

#### cat /etc/rcS
TODO

#### cat /etc/fstab
Result
```
proc            /proc           proc    defaults 0 0
none            /var            ramfs   defaults 0 0
none            /tmp            ramfs   defaults 0 0
none            /media          ramfs   defaults 0 0
none            /sys            sysfs   default  0 0
none            /dev/pts        devpts  default  0 0
none            /proc/bus/usb   usbfs   defaults 0 0
```

#### cat /etc/passwd
Result
```
admin::0:0:Adminstrator:/:/bin/sh
guest::501:501:guest:/:/media/sda1/home/guest
guest::501:501:guest:/:/media/sda1/home/guest
```

#### cat /etc/group
Result
```
admin:x:0:admin
guest:x:501:guest
guest:x:501:guest
```

#### cat /etc/services
Result
```
ftp     21/tcp
tftp    69/udp
telnet  23/tcp
ssh     22/tcp
httpd   80/tcp
udhcpd  67/udp
ntp     123/udp
```

#### cat /etc/mdev.conf
Result
```
sd[a-z][1-9] 0:0 0660 */sbin/automount.sh $MDEV
sd[a-z] 0:0 0660 */sbin/automount_basic.sh $MDEV
ttyUSB0 0:0 0660 @/sbin/autoconn3G.sh connect
```

#### cat /sbin/upgrade.sh
Result
```
#! /bin/sh
 
#FW_buf=`ls /media/*/Kingston_widrive_v*.*.*.bin`
FW_buf=`ls /media/*/mlw5200fw_v*.*.*.bin`
nvram upgrade $FW_buf
 
FW_buf2=`ls /media/*/mlwG2_v*.*.*.bin`
nvram upgrade $FW_buf2
 
exit 0
```

<!-- EOF -->