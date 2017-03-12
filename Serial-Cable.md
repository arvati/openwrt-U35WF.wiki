To connect to serial port of Kimax U35WF connect UART TTL cable at:
* Black Wire GND = ground pin 11 (inside)
* Green Wire TX = pin 7 (outside)
* White Wire RX = pin 6 (outside)

Use may use a cable with PL2303 like this one= http://s.aliexpress.com/2Q3eu2Q7
And follow this picture also =  http://postimg.org/image/l6xt09hrj

Two types of serial connection:
Port setting: 57600 8n1
screen /dev/ttyUSB0 57600
To end the session, use Ctrl-A,Shift-K.
Another Port setting would be: 9600 8n1

```bash
U-Boot 1.1.3 (Jan  7 2013 - 11:32:07)
Board: Ralink APSoC DRAM:  64 MB
relocate_code Pointer at: 83fb4000
enable ephy clock...done. rf reg 29 = 5
SSC disabled.
spi_wait_nsec: 29 
spi device id: c2 20 18 c2 20 (2018c220)
find flash: MX25L12805D
raspi_read: from:30000 len:1000 
raspi_read: from:30000 len:1000 
============================================ 
Ralink UBoot Version: 4.1.0.0
-------------------------------------------- 
ASIC 7620_MP (Port5<->None)
DRAM component: 512 Mbits DDR, width 16
DRAM bus: 16 bit
Total memory: 64 MBytes
Flash component: SPI Flash
Date:Jan  7 2013  Time:11:32:07
============================================ 
icache: sets:512, ways:4, linesz:32 ,total:65536
dcache: sets:256, ways:4, linesz:32 ,total:32768 
 ##### The CPU freq = 580 MHZ #### 
 estimate memory size =64 Mbytes
Please choose the operation: 
   1: Load system code to SDRAM via TFTP. 
   2: Load system code then write to Flash via TFTP. 
   3: Boot system code via Flash (default).
   4: Entr boot command line interface.
   7: Load Boot Loader code then write to Flash via Serial. 
   9: Load Boot Loader code then write to Flash via TFTP.                                                              
You choosed 4
raspi_read: from:40028 len:6 
4: System Enter Boot Command Line Interface.
U-Boot 1.1.3 (Jan  7 2013 - 11:32:07)
MT7620 # printenv
bootcmd=tftp
bootdelay=5
baudrate=57600
ethaddr="00:AA:BB:CC:DD:10"
filesize=44a9f9
fileaddr=80A00000
ipaddr=10.10.10.123## Booting image at 81000000 ...
   Image Name:   MIPS OpenWrt Linux-3.18.36
   Image Type:   MIPS Linux Kernel Image (lzma compressed)
   Data Size:    1139881 Bytes =  1.1 MB
   Load Address: 80000000
   Entry Point:  80000000
   Verifying Checksum ... OK
   Uncompressing Kernel Image ... K
No initrd
## Transferring control to Linux (at address 80000000) ...
## Giving linux memsize inMB, 64

Starting kernel ...

[    0.000000] Linux version 3.18.36 (orlando@orlando-VirtualBox) (cc version 4.8.3 (OpenWrt/Linaro GCC 4.8-2014.04 r49404) ) #5 Fri Aug 26 19:48:30 AMT 2016
[    0.00000] Board has DDR1
[    0.000000] Analog PMU set to hw control
[    0.000000] Digital PMU set tohw control
[    0.000000] SoC Type: MediaTek MT7620N ver:2 eco:6
[    0.000000] bootconsole [early0] enabled
[    0.000000] CPU0 revision is: 00019650 (MIPS 24KEc)
[    0.000000] MIPS: machine is Kimax U-35WF
[    0.000000] Determined physical RAM map:
[    0.000000]  memory: 04000000 @ 0000000 (usable)
[    0.000000] Initrd not found or empty - disabling initrd
[    0.000000] Zone ranges:
                           [    0.000000]   Normal   [mem 0x00000000-0x03ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x00000000-0x03ffffff]
                                                      [    0.000000] Initmem setup node 0 [mem 0x00000000-0x03ffffff]
[    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 4-way, PIPT, n aliases, linesize 32 bytes
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  otal pages: 16256
[    0.000000] Kernel command line: console=ttyS0,57600 rootfstype=squashfs,jffs2
                                                                                 [    0.000000] PID hash table entries: 256 (order: -2, 1024 bytes)
[    0.000000] Dentry cache has table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Inode-cache hash table entries: 4096 (oer: 2, 16384 bytes)
[    0.000000] Writing ErrCtl register=00000008
[    0.000000] Readback ErrCtl register=00000008
[    0.000000] Memory: 61372K/65536K available (2517K kernel code, 130K rwdata, 16K rodata, 156K init, 186K bss, 4164K reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjcts=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS:256
[    0.000000] CPU Clock: 580MHz
[    0.000000]systick: running - mult: 214748, shift: 32
[    0.010000] Calibrating delay loop... 385.84 BogoMIPS(lpj=1929216)
[    0.070000] pid_max: default: 32768 minimum: 301
[    0.070000] Mount-cache hash able entries: 1024 (order: 0, 4096 bytes)
[    0.080000] Mountpoint-cache hash table entries: 1024 order: 0, 4096 bytes)
[    0.090000] pinctrl core: initialized pinctrl subsystem
[    0.100000] NET: Registered protocol family 16
[    0.120000] rt2880_gpio 10000600.gpio: registering 24 gpios
[    0.130000] rt2880_gpio 10000600.gpio: registering 24 irq handlers
[    0.140000] rt2880_gpio 10000638.gpio: registering 16 gpios
[    0.150000] rt2880_gpio 10000638.gpio: registering 16 irq handlers
[    0.160000] rt2880_gpio 10000660.gpio: registering 32 gpios
[    0.170000] rt2880_gpio 10000660.gpio: registering 32 irq handlers
[    0.180000] rt2880_gpio 10000688.gpio: registering 1 gpios
[    0.190000] rt2880_gpio 10000688.gpio: registering 1 irq handlers
[    0.200000] Switched to clocksource systick
[    0.210000] NET: Registered protocol family 2
[    0.210000] TCP establishedhash table entries: 1024 (order: 0, 4096 bytes)
[    0.230000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.240000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.250000] TCP: reno registered
[    0.260000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.270000 UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.280000] NET: Registered protocol faily 1
[    0.290000] rt-timer 10000100.timer: maximum frequency is 2441Hz
[    0.310000] futex hash table entries: 256 (order: -1, 3072 bytes)
[    0.330000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.340000] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 001-2006 Red Hat, Inc.
[    0.360000] msgmni has been set to 119
[    0.370000] io scheduler noop registered
[    0.370000] io scheduler deadline registered (default)
[    0.380000] ralink-usb-phyusbphy: invalid resource
[    0.390000] Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
[   0.410000] console [ttyS0] disabled
[    0.420000] 10000c00.uartlite: ttyS0 at MMIO 0x10000c00 (irq = 20, base_baud = 2500000) is a 16550A
[    0.430000] console [ttyS0] enabled
[    0.430000] console [ttyS0] enabled
[    0.450000] bootconsole [early0] disabled
[    0.450000] bootconsole [early0] disabled
[    0.480000] m25p80 spi32766.0: mx25l12805d (16384 Kbytes)
[    0.490000] 4 ofpartpartitions found on MTD device spi32766.0
[    0.500000] Creating 4 MTD partitions on "spi32766.0":
                                                         [    0.510000] 0x000000000000-0x000000030000 : "u-boot"
[    0.520000] 0x000000030000-0x000000040000 : "u-boot-env"
[    0.530000] 0x000000040000-0x000000050000 : "factory"
[    0.540000] 0x00000050000-0x000001000000 : "firmware"
[    0.670000] 2 uimage-fw partitions found on MTD device firmware
[    0.690000] 0x000000050000-0x000000177087 : "kernel"
[    0.700000] 0x000000177087-0x00000100000 : "rootfs"
[    0.710000] mtd: device 5 (rootfs) set to be root filesystem
[    0.720000] 1 squashfs-split partitions found on MTD device rootfs
[    0.730000] 0x000000cf0000-0x000001000000 : "rootfs_data"
[    0.750000] ralink_soc_eth 10100000.ethernet: loaded mt7620 driver
[    0.760000] alink_soc_eth 10100000.ethernet eth0: ralink at 0xb0100000, irq 5
[    0.770000] rt2880_wdt 1000012.watchdog: Initialized
[    0.780000] TCP: cubic registered
[    0.790000] NET: Registered protocol family 17
[    0.800000] bridge: automatic filtering via arp/ip/ip6tables has been deprecated. Update your scripts to load br_netfilter if you need this.
[    0.820000] 8021q: 802.1Q VLAN Support 1.8
[    0.860000] VFS: Mounted root (squashfs filesystem) readonly on device 31:5.
[    0.870000] Freeing unused kernel memory: 156K (80319000 - 80340000)
[    4.320000] init: Can't open /sys/block/zram0/disksize: No such file or directory
[    4.340000]init: Console is alive
[    4.340000] init: - watchdog -
[    5.350000] init: - preinit -
   6.940000] 8021q: adding VLAN 0 to HW filter on device eth0
[    7.000000] random: mktemp urandomread with 10 bits of entropy available
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
[   10.280000] mount_root: loading kmods from internal overlay
[   10.300000] mount_root: failed to launch kmodloader from internal overlay
[   11.340000] block: attempting to load /etc/config/fstab
[   11.430000] block: extroot: device not present, retrying in 3 seconds
  14.440000] block: extroot: cannot find device with UUID 05d615b3-bef8-460c-9a23-52db8d09e000
[   4.460000] mount_root: jffs2 not ready yet, using temporary tmpfs overlay
   14.890000] procd: - early -
[   14.900000] procd: - watchdog -
[   15.770000] procd: - ubus -
[   16.850000] procd: - init -
Please press Enter to activate this console.


BusyBox v1.23.2 (2017-03-05 19:07:00 BRT) built-in shell (ash)

  _______                     _______        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 CHAOS CALMER (15.049389)
 -----------------------------------------------------
  * 1 1/2 oz Gin            Shake wih a glassful
  * 1/4 oz Triple Sec       of broken ice and pour
  * 3/4 oz Lime Juice       unstrained into a goblet.
  * 1 1/2 oz Orange Juice
  * 1 tsp. Grenadine Syrup
 -----------------------------------------------------
root@(none):/# root@(none):/# 
root@(none):/#   28.700000] 8021q: adding VLAN 0 to HW filter on device eth0
[   28.800000] device eth0.1 entered romiscuous mode
[   28.810000] device eth0 entered promiscuous mode
[   28.840000] br-lan: port 1(eth0.1) entered forwarding state
[   28.850000] br-lan: port 1(eth0.1) entered forwarding state
[   30.850000] br-lan: port 1(eth0.1) entered forwarding state
root@OpenWrt:/# [   43.200000] jffs2_scan_eraseblock(): End of filesystem marker found at 0x0
[   43.220000] jffs2_build_filesystem(): unlocking the mtd device... done.
[   43.230000] jffs2_build_filesystem(): erasing all blocks after the end marker... done.
[   69.620000] jffs2: notice: (1228) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[   79.340000] random: nonblocking pool is initialized
serverip=10.10.10.3
autostart=no
bootfile=ap-mt7620n-v11.linux
stdin=serial
stdout=serial
stderr=serial
MT7620 # help
?       - alias for 'help'
bootm   - boot application image from memory
cp      - memory copy
erase   - erase SPI FLASH memory
go      - start application at address 'addr'
help    - print online help
loadb   - load binary file over serial line (kermit mode)
md      - memory display
mdio   - Ralink PHY register R/W command !!
mm      - memory modify (auto-incrementing)
nm      - memory modify (constant address)
printenv- print environment variables
reset   - Perform RESET of the CPU
rf      - read/write rf register
saveenv - save environment variables to persistent storage
setenv  - set environment variables
tftpboot- boot image via network using TFTP protocol
version - print monitor version

```

Copy boot file to a tftp server: Config tftp server dir /var/lib/tftpboot at cat /etc/default/tftpd-hpa
cp ~/Downloads/openwrt-ramips-mt7620-u35wf-full-squashfs-sysupgrade.bin /var/lib/tftpboot

```bash
setenv serverip 192.168.1.31
setenv ipaddr 192.168.1.150
tftpboot 0x81000000 openwrt-ramips-mt7620-u35wf-full-squashfs-sysupgrade.bin
bootm 0x81000000
```

Using kermit

At uboot console:
```bash
loadb 0x81000000
```

At linux machine (after loadb):
sudo apt-get install ckermit    
cp /var/lib/tftpboot/openwrt-ramips-mt7620-u35wf-full-squashfs-sysupgrade.bin ~/code.bin    
cd ~/    
nano ~/.kermrc    
```bash
set speed 57600
set line /dev/ttyUSB0 # Just make sure you got the right USB interface
set carrier-watch off
set handshake none
set flow-control none
robust
set file type bin
set file name lit
set rec pack 1000
set send pack 1000
set window 5
send code.bin # Make sure you include a proper path to the file. That's why I just kept it in /home/$user
```
kermit -c

At uboot console again:
```bash
bootm 0x81000000
```

```bash
## Booting image at 81000000 ...
   Image Name:   MIPS OpenWrt Linux-3.18.36
   Image Type:   MIPS Linux Kernel Image (lzma compressed)
   Data Size:    1139881 Bytes =  1.1 MB
   Load Address: 80000000
   Entry Point:  80000000
   Verifying Checksum ... OK
   Uncompressing Kernel Image ... K
No initrd
## Transferring control to Linux (at address 80000000) ...
## Giving linux memsize inMB, 64

Starting kernel ...

[    0.000000] Linux version 3.18.36 (orlando@orlando-VirtualBox) (cc version 4.8.3 (OpenWrt/Linaro GCC 4.8-2014.04 r49404) ) #5 Fri Aug 26 19:48:30 AMT 2016
[    0.00000] Board has DDR1
[    0.000000] Analog PMU set to hw control
[    0.000000] Digital PMU set tohw control
[    0.000000] SoC Type: MediaTek MT7620N ver:2 eco:6
[    0.000000] bootconsole [early0] enabled
[    0.000000] CPU0 revision is: 00019650 (MIPS 24KEc)
[    0.000000] MIPS: machine is Kimax U-35WF
[    0.000000] Determined physical RAM map:
[    0.000000]  memory: 04000000 @ 0000000 (usable)
[    0.000000] Initrd not found or empty - disabling initrd
[    0.000000] Zone ranges:
                           [    0.000000]   Normal   [mem 0x00000000-0x03ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x00000000-0x03ffffff]
                                                      [    0.000000] Initmem setup node 0 [mem 0x00000000-0x03ffffff]
[    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 4-way, PIPT, n aliases, linesize 32 bytes
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  otal pages: 16256
[    0.000000] Kernel command line: console=ttyS0,57600 rootfstype=squashfs,jffs2
                                                                                 [    0.000000] PID hash table entries: 256 (order: -2, 1024 bytes)
[    0.000000] Dentry cache has table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Inode-cache hash table entries: 4096 (oer: 2, 16384 bytes)
[    0.000000] Writing ErrCtl register=00000008
[    0.000000] Readback ErrCtl register=00000008
[    0.000000] Memory: 61372K/65536K available (2517K kernel code, 130K rwdata, 16K rodata, 156K init, 186K bss, 4164K reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjcts=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS:256
[    0.000000] CPU Clock: 580MHz
[    0.000000]systick: running - mult: 214748, shift: 32
[    0.010000] Calibrating delay loop... 385.84 BogoMIPS(lpj=1929216)
[    0.070000] pid_max: default: 32768 minimum: 301
[    0.070000] Mount-cache hash able entries: 1024 (order: 0, 4096 bytes)
[    0.080000] Mountpoint-cache hash table entries: 1024 order: 0, 4096 bytes)
[    0.090000] pinctrl core: initialized pinctrl subsystem
[    0.100000] NET: Registered protocol family 16
[    0.120000] rt2880_gpio 10000600.gpio: registering 24 gpios
[    0.130000] rt2880_gpio 10000600.gpio: registering 24 irq handlers
[    0.140000] rt2880_gpio 10000638.gpio: registering 16 gpios
[    0.150000] rt2880_gpio 10000638.gpio: registering 16 irq handlers
[    0.160000] rt2880_gpio 10000660.gpio: registering 32 gpios
[    0.170000] rt2880_gpio 10000660.gpio: registering 32 irq handlers
[    0.180000] rt2880_gpio 10000688.gpio: registering 1 gpios
[    0.190000] rt2880_gpio 10000688.gpio: registering 1 irq handlers
[    0.200000] Switched to clocksource systick
[    0.210000] NET: Registered protocol family 2
[    0.210000] TCP establishedhash table entries: 1024 (order: 0, 4096 bytes)
[    0.230000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.240000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.250000] TCP: reno registered
[    0.260000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.270000 UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.280000] NET: Registered protocol faily 1
[    0.290000] rt-timer 10000100.timer: maximum frequency is 2441Hz
[    0.310000] futex hash table entries: 256 (order: -1, 3072 bytes)
[    0.330000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.340000] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 001-2006 Red Hat, Inc.
[    0.360000] msgmni has been set to 119
[    0.370000] io scheduler noop registered
[    0.370000] io scheduler deadline registered (default)
[    0.380000] ralink-usb-phyusbphy: invalid resource
[    0.390000] Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
[   0.410000] console [ttyS0] disabled
[    0.420000] 10000c00.uartlite: ttyS0 at MMIO 0x10000c00 (irq = 20, base_baud = 2500000) is a 16550A
[    0.430000] console [ttyS0] enabled
[    0.430000] console [ttyS0] enabled
[    0.450000] bootconsole [early0] disabled
[    0.450000] bootconsole [early0] disabled
[    0.480000] m25p80 spi32766.0: mx25l12805d (16384 Kbytes)
[    0.490000] 4 ofpartpartitions found on MTD device spi32766.0
[    0.500000] Creating 4 MTD partitions on "spi32766.0":
[    0.510000] 0x000000000000-0x000000030000 : "u-boot"
[    0.520000] 0x000000030000-0x000000040000 : "u-boot-env"
[    0.530000] 0x000000040000-0x000000050000 : "factory"
[    0.540000] 0x00000050000-0x000001000000 : "firmware"
[    0.670000] 2 uimage-fw partitions found on MTD device firmware
[    0.690000] 0x000000050000-0x000000177087 : "kernel"
[    0.700000] 0x000000177087-0x00000100000 : "rootfs"
[    0.710000] mtd: device 5 (rootfs) set to be root filesystem
[    0.720000] 1 squashfs-split partitions found on MTD device rootfs
[    0.730000] 0x000000cf0000-0x000001000000 : "rootfs_data"
[    0.750000] ralink_soc_eth 10100000.ethernet: loaded mt7620 driver
[    0.760000] alink_soc_eth 10100000.ethernet eth0: ralink at 0xb0100000, irq 5
[    0.770000] rt2880_wdt 1000012.watchdog: Initialized
[    0.780000] TCP: cubic registered
[    0.790000] NET: Registered protocol family 17
[    0.800000] bridge: automatic filtering via arp/ip/ip6tables has been deprecated. Update your scripts to load r_netfilter if you need this.
[    0.820000] 8021q: 802.1Q VLAN Support 1.8
[    0.860000] VFS: Mounted root (squashfs filesystem) readonly on device 31:5.
[    0.870000] Freeing unused kernel memory: 156K (80319000 - 80340000)
[    4.320000] init: Can't open /sys/block/zram0/disksize: No such file or directory
[    4.340000]init: Console is alive
[    4.340000] init: - watchdog -
[    5.350000] init: - preinit -
[    6.940000] 8021q: adding VLAN 0 to HW filter on device eth0
[    7.000000] random: mktemp urandomread with 10 bits of entropy available
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
[   10.280000] mount_root: loading kmods from internal overlay
[   10.300000] mount_root: failed to launch kmodloader from internal overlay
[   11.340000] block: attempting to load /etc/config/fstab
[   11.430000] block: extroot: device not present, retrying in 3 seconds
[   14.440000] block: extroot: cannot find device with UUID 05d615b3-bef8-460c-9a23-52db8d09e000
[   4.460000] mount_root: jffs2 not ready yet, using temporary tmpfs overlay
[   14.890000] procd: - early -
[   14.900000] procd: - watchdog -
[   15.770000] procd: - ubus -
[   16.850000] procd: - init -
[   28.700000] 8021q: adding VLAN 0 to HW filter on device eth0
[   28.800000] device eth0.1 entered romiscuous mode
[   28.810000] device eth0 entered promiscuous mode
[   28.840000] br-lan: port 1(eth0.1) entered forwarding state
[   28.850000] br-lan: port 1(eth0.1) entered forwarding state
[   30.850000] br-lan: port 1(eth0.1) entered forwarding state
[   43.200000] jffs2_scan_eraseblock(): End of filesystem marker found at 0x0
[   43.220000] jffs2_build_filesystem(): unlocking the mtd device... done.
[   43.230000] jffs2_build_filesystem(): erasing all blocks after the end marker... done.
[   69.620000] jffs2: notice: (1228) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[   79.340000] random: nonblocking pool is initialized
Please press Enter to activate this console.


BusyBox v1.23.2 (2017-03-05 19:07:00 BRT) built-in shell (ash)

  _______                     _______        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 CHAOS CALMER (15.049389)
 -----------------------------------------------------
  * 1 1/2 oz Gin            Shake wih a glassful
  * 1/4 oz Triple Sec       of broken ice and pour
  * 3/4 oz Lime Juice       unstrained into a goblet.
  * 1 1/2 oz Orange Juice
  * 1 tsp. Grenadine Syrup
 -----------------------------------------------------
root@(none):/#
```

References:
* https://forum.openwrt.org/viewtopic.php?id=61854
* https://forum.openwrt.org/viewtopic.php?id=56056
* https://forum.openwrt.org/viewtopic.php?pid=305747#p305747
* http://qpcb.buhost.ru/?page_id=87
* https://wiki.openwrt.org/toh/hwdata/blueendless/blueendless_u25awf
* https://forum.openwrt.org/viewtopic.php?id=66908
