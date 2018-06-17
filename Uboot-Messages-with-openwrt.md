```bash
U-Boot 1.1.3 (Jan  7 2013 - 11:32:07)

Board: Ralink APSoC DRAM:  64 MB
relocate_code Pointer at: 83fb4000
enable ephy clock...done. rf reg 29 = 5
SSC disabled.
******************************
Software System Reset Occurred
******************************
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
 0 
   
3: System Boot system code via Flash.
## Booting image at bc050000 ...
raspi_read: from:50000 len:40 
   Image Name:   MIPS OpenWrt Linux-3.18.36
   Image Type:   MIPS Linux Kernel Image (lzma compressed)
   Data Size:    1139881 Bytes =  1.1 MB
   Load Address: 80000000
   Entry Point:  80000000
raspi_read: from:50040 len:1164a9 
   Verifying Checksum ... OK
   Uncompressing Kernel Image ... OK
No initrd
## Transferring control to Linux (at address 80000000) ...
## Giving linux memsize in MB, 64

Starting kernel ...

[    0.000000] Linux version 3.18.36 (orlando@orlando-VirtualBox) (gcc version 4.8.3 (OpenWrt/Linaro GCC 4.8-2014.04 r49404) ) #5 Fri Aug 26 19:48:30 AMT 2016
[    0.000000] Board has DDR1
[    0.000000] Analog PMU set to hw control
[    0.000000] Digital PMU set to hw control
[    0.000000] SoC Type: MediaTek MT7620N ver:2 eco:6
[    0.000000] bootconsole [early0] enabled
[    0.000000] CPU0 revision is: 00019650 (MIPS 24KEc)
[    0.000000] MIPS: machine is Kimax U-35WF
[    0.000000] Determined physical RAM map:
[    0.000000]  memory: 04000000 @ 00000000 (usable)
[    0.000000] Initrd not found or empty - disabling initrd
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x00000000-0x03ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x00000000-0x03ffffff]
[    0.000000] Initmem setup node 0 [mem 0x00000000-0x03ffffff]
[    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 4-way, PIPT, no aliases, linesize 32 bytes
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 16256
[    0.000000] Kernel command line: console=ttyS0,57600 rootfstype=squashfs,jffs2
[    0.000000] PID hash table entries: 256 (order: -2, 1024 bytes)
[    0.000000] Dentry cache hash table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Inode-cache hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Writing ErrCtl register=00000000
[    0.000000] Readback ErrCtl register=00000000
[    0.000000] Memory: 61372K/65536K available (2517K kernel code, 130K rwdata, 516K rodata, 156K init, 186K bss, 4164K reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] NR_IRQS:256
[    0.000000] CPU Clock: 580MHz
[    0.000000] systick: running - mult: 214748, shift: 32
[    0.010000] Calibrating delay loop... 385.84 BogoMIPS (lpj=1929216)
[    0.070000] pid_max: default: 32768 minimum: 301
[    0.070000] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.080000] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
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
[    0.210000] TCP established hash table entries: 1024 (order: 0, 4096 bytes)
[    0.230000] TCP bind hash table entries: 1024 (order: 0, 4096 bytes)
[    0.240000] TCP: Hash tables configured (established 1024 bind 1024)
[    0.250000] TCP: reno registered
[    0.260000] UDP hash table entries: 256 (order: 0, 4096 bytes)
[    0.270000] UDP-Lite hash table entries: 256 (order: 0, 4096 bytes)
[    0.280000] NET: Registered protocol family 1
[    0.290000] rt-timer 10000100.timer: maximum frequency is 2441Hz
[    0.310000] futex hash table entries: 256 (order: -1, 3072 bytes)
[    0.330000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.340000] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.360000] msgmni has been set to 119
[    0.370000] io scheduler noop registered
[    0.370000] io scheduler deadline registered (default)
[    0.380000] ralink-usb-phy usbphy: invalid resource
[    0.390000] Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
[    0.410000] console [ttyS0] disabled
[    0.420000] 10000c00.uartlite: ttyS0 at MMIO 0x10000c00 (irq = 20, base_baud = 2500000) is a 16550A
[    0.430000] console [ttyS0] enabled
[    0.430000] console [ttyS0] enabled
[    0.450000] bootconsole [early0] disabled
[    0.450000] bootconsole [early0] disabled
[    0.480000] m25p80 spi32766.0: mx25l12805d (16384 Kbytes)
[    0.490000] 4 ofpart partitions found on MTD device spi32766.0
[    0.500000] Creating 4 MTD partitions on "spi32766.0":
[    0.510000] 0x000000000000-0x000000030000 : "u-boot"
[    0.520000] 0x000000030000-0x000000040000 : "u-boot-env"
[    0.530000] 0x000000040000-0x000000050000 : "factory"
[    0.540000] 0x000000050000-0x000001000000 : "firmware"
[    0.670000] 2 uimage-fw partitions found on MTD device firmware
[    0.690000] 0x000000050000-0x0000001664e9 : "kernel"
[    0.700000] 0x0000001664e9-0x000001000000 : "rootfs"
[    0.710000] mtd: device 5 (rootfs) set to be root filesystem
[    0.720000] 1 squashfs-split partitions found on MTD device rootfs
[    0.730000] 0x000000710000-0x000001000000 : "rootfs_data"
[    0.750000] ralink_soc_eth 10100000.ethernet: loaded mt7620 driver
[    0.760000] ralink_soc_eth 10100000.ethernet eth0: ralink at 0xb0100000, irq 5
[    0.770000] rt2880_wdt 10000120.watchdog: Initialized
[    0.780000] TCP: cubic registered
[    0.790000] NET: Registered protocol family 17
[    0.800000] bridge: automatic filtering via arp/ip/ip6tables has been deprecated. Update your scripts to load br_netfilter if you need this.
[    0.820000] 8021q: 802.1Q VLAN Support v1.8
[    0.860000] VFS: Mounted root (squashfs filesystem) readonly on device 31:5.
[    0.870000] Freeing unused kernel memory: 156K (80319000 - 80340000)
[    3.360000] init: Console is alive
[    3.370000] init: - watchdog -
[    8.050000] usbcore: registered new interface driver usbfs
[    8.070000] usbcore: registered new interface driver hub
[    8.080000] usbcore: registered new device driver usb
[    8.090000] exFAT: Version 1.2.9
[    8.130000] SCSI subsystem initialized
[    8.150000] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    8.160000] ehci-platform: EHCI generic platform driver
[    8.180000] phy phy-usbphy.0: remote usb device wakeup disabled
[    8.200000] phy phy-usbphy.0: UTMI 16bit 30MHz
[    8.200000] ehci-platform 101c0000.ehci: EHCI Host Controller
[    8.220000] ehci-platform 101c0000.ehci: new USB bus registered, assigned bus number 1
[    8.230000] ehci-platform 101c0000.ehci: irq 26, io mem 0x101c0000
[    8.260000] ehci-platform 101c0000.ehci: USB 2.0 started, EHCI 1.00
[    8.270000] hub 1-0:1.0: USB hub found
[    8.280000] hub 1-0:1.0: 1 port detected
[    8.290000] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    8.300000] ohci-platform: OHCI generic platform driver
[    8.310000] ohci-platform 101c1000.ohci: Generic Platform OHCI controller
[    8.320000] ohci-platform 101c1000.ohci: new USB bus registered, assigned bus number 2
[    8.340000] ohci-platform 101c1000.ohci: irq 26, io mem 0x101c1000
[    8.410000] hub 2-0:1.0: USB hub found
[    8.420000] hub 2-0:1.0: 1 port detected
[    8.430000] usbcore: registered new interface driver usb-storage
[    8.600000] usb 1-1: new high-speed USB device number 2 using ehci-platform
[    8.760000] hub 1-1:1.0: USB hub found
[    8.770000] hub 1-1:1.0: 4 ports detected
[    9.060000] usb 1-1.1: new high-speed USB device number 3 using ehci-platform
[    9.180000] usb-storage 1-1.1:1.0: USB Mass Storage device detected
[    9.190000] scsi host0: usb-storage 1-1.1:1.0
[    9.390000] init: - preinit -
[   10.230000] scsi 0:0:0:0: Direct-Access     Generic  External         0205 PQ: 0 ANSI: 6
[   10.260000] sd 0:0:0:0: [sda] Attached SCSI removable disk
[   10.440000] 8021q: adding VLAN 0 to HW filter on device eth0
[   10.470000] random: procd urandom read with 18 bits of entropy available
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
[   13.730000] mount_root: loading kmods from internal overlay
[   14.710000] block: attempting to load /etc/config/fstab
[   14.720000] block: unable to load configuration (fstab: Entry not found)
[   14.730000] block: no usable configuration
[   14.740000] mount_root: jffs2 not ready yet, using temporary tmpfs overlay
[   14.770000] procd: - early -
[   14.780000] procd: - watchdog -
[   15.740000] procd: - ubus -
[   16.760000] procd: - init -
Please press Enter to activate this console.
[   18.100000] NET: Registered protocol family 10
[   18.150000] ntfs: driver 2.1.31 [Flags: R/O MODULE].
[   18.180000] ip6_tables: (C) 2000-2006 Netfilter Core Team
[   18.200000] fuse init (API version 7.23)
[   18.220000] Loading modules backported from Linux version v4.4-rc5-1913-gc8fdf68
[   18.230000] Backport generated by backports.git backports-20151218-0-g2f58d9d
[   18.250000] ip_tables: (C) 2000-2006 Netfilter Core Team
[   18.270000] nf_conntrack version 0.5.0 (961 buckets, 3844 max)
[   18.300000] usbcore: registered new interface driver ums-alauda
[   18.320000] usbcore: registered new interface driver ums-cypress
[   18.330000] usbcore: registered new interface driver ums-datafab
[   18.340000] usbcore: registered new interface driver ums-freecom
[   18.360000] usbcore: registered new interface driver ums-isd200
[   18.370000] usbcore: registered new interface driver ums-jumpshot
[   18.390000] usbcore: registered new interface driver ums-karma
[   18.400000] usbcore: registered new interface driver ums-sddr09
[   18.410000] usbcore: registered new interface driver ums-sddr55
[   18.430000] usbcore: registered new interface driver ums-usbat
[   18.460000] xt_time: kernel timezone is -0000
[   18.560000] PPP generic driver version 2.4.2
[   18.570000] NET: Registered protocol family 24
[   18.620000] ieee80211 phy0: rt2x00_set_rt: Info - RT chipset 5390, rev 0500 detected
[   18.630000] ieee80211 phy0: rt2x00_set_rf: Info - RF chipset 7620 detected
[   29.860000] 8021q: adding VLAN 0 to HW filter on device eth0
[   29.940000] device eth0.1 entered promiscuous mode
[   29.950000] device eth0 entered promiscuous mode
[   29.980000] br-lan: port 1(eth0.1) entered forwarding state
[   29.990000] br-lan: port 1(eth0.1) entered forwarding state
[   31.990000] br-lan: port 1(eth0.1) entered forwarding state
[   39.810000] jffs2_scan_eraseblock(): End of filesystem marker found at 0x0
[   39.830000] jffs2_build_filesystem(): unlocking the mtd device... done.
[   39.840000] jffs2_build_filesystem(): erasing all blocks after the end marker... 
[   73.110000] random: nonblocking pool is initialized
[  104.440000] done.
[  104.450000] jffs2: notice: (1580) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.


BusyBox v1.23.2 (2016-08-26 08:06:42 AMT) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 CHAOS CALMER (Chaos Calmer, r49404)
 -----------------------------------------------------
  * 1 1/2 oz Gin            Shake with a glassful
  * 1/4 oz Triple Sec       of broken ice and pour
  * 3/4 oz Lime Juice       unstrained into a goblet.
  * 1 1/2 oz Orange Juice
  * 1 tsp. Grenadine Syrup
 -----------------------------------------------------
root@OpenWrt:/# 

```