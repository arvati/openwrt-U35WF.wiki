result of dmesg command.
extroot is not working because btrfs is not compatible with fstools.

```bash
dmesg
[    0.000000] Linux version 3.18.45 (root@openwrt) (gcc version 4.8.3 (OpenWrt/Linaro GCC 4.8-2014.04 r49389) ) #2 Sun Mar 12 11:15:47 BRT 2017
[    0.000000] Board has DDR1
[    0.000000] Analog PMU set to hw control
[    0.000000] Digital PMU set to hw control
[    0.000000] SoC Type: MediaTek MT7620N ver:2 eco:6
[    0.000000] bootconsole [early0] enabled
[    0.000000] CPU0 revision is: 00019650 (MIPS 24KEc)
[    0.000000] MIPS: machine is U-35WF
[    0.000000] Determined physical RAM map:
[    0.000000]  memory: 04000000 @ 00000000 (usable)
[    0.000000] Initrd not found or empty - disabling initrd
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x00000000-0x03ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x00000000-0x03ffffff]
[    0.000000] Initmem setup node 0 [mem 0x00000000-0x03ffffff]
[    0.000000] On node 0 totalpages: 16384
[    0.000000] free_area_init_node: node 0, pgdat 803000d0, node_mem_map 81000000
[    0.000000]   Normal zone: 128 pages used for memmap
[    0.000000]   Normal zone: 0 pages reserved
[    0.000000]   Normal zone: 16384 pages, LIFO batch:3
[    0.000000] Primary instruction cache 64kB, VIPT, 4-way, linesize 32 bytes.
[    0.000000] Primary data cache 32kB, 4-way, PIPT, no aliases, linesize 32 bytes
[    0.000000] pcpu-alloc: s0 r0 d32768 u32768 alloc=1*32768
[    0.000000] pcpu-alloc: [0] 0 
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 16256
[    0.000000] Kernel command line: console=ttyS0,57600 rootfstype=squashfs,jffs2
[    0.000000] PID hash table entries: 256 (order: -2, 1024 bytes)
[    0.000000] Dentry cache hash table entries: 8192 (order: 3, 32768 bytes)
[    0.000000] Inode-cache hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Writing ErrCtl register=00000008
[    0.000000] Readback ErrCtl register=00000008
[    0.000000] Memory: 61372K/65536K available (2523K kernel code, 125K rwdata, 516K rodata, 156K init, 186K bss, 4164K reserved)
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
[    0.110000] rt2880-pinmux pinctrl: try to register 73 pins ...
[    0.110000] pinctrl core: registered pin 0 (io0) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 1 (io1) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 2 (io2) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 3 (io3) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 4 (io4) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 5 (io5) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 6 (io6) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 7 (io7) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 8 (io8) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 9 (io9) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 10 (io10) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 11 (io11) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 12 (io12) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 13 (io13) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 14 (io14) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 15 (io15) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 16 (io16) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 17 (io17) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 18 (io18) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 19 (io19) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 20 (io20) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 21 (io21) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 22 (io22) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 23 (io23) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 24 (io24) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 25 (io25) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 26 (io26) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 27 (io27) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 28 (io28) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 29 (io29) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 30 (io30) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 31 (io31) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 32 (io32) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 33 (io33) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 34 (io34) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 35 (io35) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 36 (io36) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 37 (io37) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 38 (io38) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 39 (io39) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 40 (io40) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 41 (io41) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 42 (io42) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 43 (io43) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 44 (io44) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 45 (io45) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 46 (io46) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 47 (io47) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 48 (io48) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 49 (io49) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 50 (io50) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 51 (io51) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 52 (io52) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 53 (io53) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 54 (io54) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 55 (io55) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 56 (io56) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 57 (io57) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 58 (io58) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 59 (io59) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 60 (io60) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 61 (io61) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 62 (io62) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 63 (io63) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 64 (io64) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 65 (io65) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 66 (io66) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 67 (io67) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 68 (io68) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 69 (io69) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 70 (io70) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 71 (io71) on rt2880-pinmux
[    0.110000] pinctrl core: registered pin 72 (io72) on rt2880-pinmux
[    0.110000] pinctrl core: add 2 pinmux maps
[    0.110000] rt2880-pinmux pinctrl: found group selector 11 for wled
[    0.110000] rt2880-pinmux pinctrl: found group selector 12 for ephy
[    0.110000] rt2880-pinmux pinctrl: request pin 72 (io72) for pinctrl
[    0.110000] rt2880-pinmux pinctrl: request pin 40 (io40) for pinctrl
[    0.110000] rt2880-pinmux pinctrl: request pin 41 (io41) for pinctrl
[    0.110000] rt2880-pinmux pinctrl: request pin 42 (io42) for pinctrl
[    0.110000] rt2880-pinmux pinctrl: request pin 43 (io43) for pinctrl
[    0.110000] rt2880-pinmux pinctrl: request pin 44 (io44) for pinctrl
[    0.110000] rt2880-pinmux pinctrl: failed to lookup the sleep state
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
[    0.290000] PCI: CLS 0 bytes, default 32
[    0.290000] rt-timer 10000100.timer: maximum frequency is 2441Hz
[    0.310000] alarmtimer alarmtimer: no of_node; not parsing pinctrl DT
[    0.310000] futex hash table entries: 256 (order: -1, 3072 bytes)
[    0.330000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.340000] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.360000] msgmni has been set to 119
[    0.370000] io scheduler noop registered
[    0.370000] io scheduler deadline registered (default)
[    0.380000] ralink-usb-phy usbphy: invalid resource
[    0.390000] Serial: 8250/16550 driver, 2 ports, IRQ sharing disabled
[    0.410000] serial8250 serial8250: no of_node; not parsing pinctrl DT
[    0.410000] pinctrl core: add 1 pinmux maps
[    0.410000] rt2880-pinmux pinctrl: found group selector 3 for uartlite
[    0.410000] rt2880-pinmux pinctrl: request pin 15 (io15) for 10000c00.uartlite
[    0.410000] rt2880-pinmux pinctrl: request pin 16 (io16) for 10000c00.uartlite
[    0.410000] console [ttyS0] disabled
[    0.420000] 10000c00.uartlite: ttyS0 at MMIO 0x10000c00 (irq = 20, base_baud = 2500000) is a 16550A
[    0.430000] console [ttyS0] enabled
[    0.450000] bootconsole [early0] disabled
[    0.460000] pinctrl core: add 1 pinmux maps
[    0.460000] rt2880-pinmux pinctrl: found group selector 2 for spi
[    0.460000] rt2880-pinmux pinctrl: request pin 3 (io3) for 10000b00.spi
[    0.460000] rt2880-pinmux pinctrl: request pin 4 (io4) for 10000b00.spi
[    0.460000] rt2880-pinmux pinctrl: request pin 5 (io5) for 10000b00.spi
[    0.460000] rt2880-pinmux pinctrl: request pin 6 (io6) for 10000b00.spi
[    0.480000] m25p80 spi32766.0: mx25l12805d (16384 Kbytes)
[    0.490000] 4 ofpart partitions found on MTD device spi32766.0
[    0.500000] Creating 4 MTD partitions on "spi32766.0":
[    0.510000] 0x000000000000-0x000000030000 : "u-boot"
[    0.520000] 0x000000030000-0x000000040000 : "u-boot-env"
[    0.530000] 0x000000040000-0x000000050000 : "factory"
[    0.540000] 0x000000050000-0x000001000000 : "firmware"
[    0.680000] 2 uimage-fw partitions found on MTD device firmware
[    0.690000] 0x000000050000-0x000000166a24 : "kernel"
[    0.700000] 0x000000166a24-0x000001000000 : "rootfs"
[    0.710000] mtd: device 5 (rootfs) set to be root filesystem
[    0.720000] 1 squashfs-split partitions found on MTD device rootfs
[    0.730000] 0x0000009c0000-0x000001000000 : "rootfs_data"
[    0.750000] ralink_soc_eth 10100000.ethernet: loaded mt7620 driver
[    0.760000] ralink_soc_eth 10100000.ethernet eth0: ralink at 0xb0100000, irq 5
[    0.770000] rt2880_wdt 10000120.watchdog: Initialized
[    0.790000] TCP: cubic registered
[    0.790000] NET: Registered protocol family 17
[    0.800000] bridge: automatic filtering via arp/ip/ip6tables has been deprecated. Update your scripts to load br_netfilter if you need this.
[    0.830000] 8021q: 802.1Q VLAN Support v1.8
[    0.850000] VFS: Mounted root (squashfs filesystem) readonly on device 31:5.
[    0.870000] Freeing unused kernel memory: 156K (80319000 - 80340000)
[   10.570000] init: Can't open /sys/block/zram0/disksize: No such file or directory
[   10.590000] init: Console is alive
[   10.600000] init: - watchdog -
[   10.710000] usbcore: registered new interface driver usbfs
[   10.720000] usbcore: registered new interface driver hub
[   10.730000] usbcore: registered new device driver usb
[   10.920000] raid6: int32x1     23 MB/s
[   11.090000] raid6: int32x2     44 MB/s
[   11.260000] raid6: int32x4     78 MB/s
[   11.430000] raid6: int32x8     78 MB/s
[   11.430000] raid6: using algorithm int32x4 (78 MB/s)
[   11.440000] raid6: using intx1 recovery algorithm
[   11.450000] xor: measuring software checksum speed
[   11.560000]    8regs     :   428.800 MB/sec
[   11.660000]    8regs_prefetch:   408.000 MB/sec
[   11.760000]    32regs    :   473.600 MB/sec
[   11.860000]    32regs_prefetch:   448.400 MB/sec
[   11.860000] xor: using function: 32regs (473.600 MB/sec)
[   12.270000] Btrfs loaded
[   12.280000] exFAT: Version 1.2.9
[   12.390000] SGI XFS with security attributes, no debug enabled
[   12.400000] rt2880-pinmux pinctrl: request pin 43 (io43) for pio:43
[   12.410000] SCSI subsystem initialized
[   12.430000] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[   12.440000] ehci-platform: EHCI generic platform driver
[   12.460000] phy phy-usbphy.0: remote usb device wakeup disabled
[   12.470000] phy phy-usbphy.0: UTMI 16bit 30MHz
[   12.480000] ehci-platform 101c0000.ehci: EHCI Host Controller
[   12.490000] ehci-platform 101c0000.ehci: new USB bus registered, assigned bus number 1
[   12.510000] ehci-platform 101c0000.ehci: irq 26, io mem 0x101c0000
[   12.540000] ehci-platform 101c0000.ehci: USB 2.0 started, EHCI 1.00
[   12.550000] usb usb1: no of_node; not parsing pinctrl DT
[   12.550000] hub 1-0:1.0: no of_node; not parsing pinctrl DT
[   12.550000] hub 1-0:1.0: USB hub found
[   12.560000] hub 1-0:1.0: 1 port detected
[   12.570000] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[   12.580000] ohci-platform: OHCI generic platform driver
[   12.590000] ohci-platform 101c1000.ohci: Generic Platform OHCI controller
[   12.610000] ohci-platform 101c1000.ohci: new USB bus registered, assigned bus number 2
[   12.620000] ohci-platform 101c1000.ohci: irq 26, io mem 0x101c1000
[   12.690000] usb usb2: no of_node; not parsing pinctrl DT
[   12.690000] hub 2-0:1.0: no of_node; not parsing pinctrl DT
[   12.690000] hub 2-0:1.0: USB hub found
[   12.700000] hub 2-0:1.0: 1 port detected
[   12.710000] rt2880-pinmux pinctrl: request pin 72 (io72) for pio:72
[   12.710000] rt2880-pinmux pinctrl: request pin 44 (io44) for pio:44
[   12.710000] usbcore: registered new interface driver usb-storage
[   12.880000] usb 1-1: new high-speed USB device number 2 using ehci-platform
[   12.890000] init: - preinit -
[   13.080000] usb 1-1: no of_node; not parsing pinctrl DT
[   13.080000] hub 1-1:1.0: no of_node; not parsing pinctrl DT
[   13.080000] hub 1-1:1.0: USB hub found
[   13.110000] hub 1-1:1.0: 4 ports detected
[   13.890000] 8021q: adding VLAN 0 to HW filter on device eth0
[   13.920000] random: procd urandom read with 22 bits of entropy available
[   13.980000] usb 1-1.1: new high-speed USB device number 3 using ehci-platform
[   14.110000] usb 1-1.1: no of_node; not parsing pinctrl DT
[   14.110000] usb-storage 1-1.1:1.0: no of_node; not parsing pinctrl DT
[   14.110000] usb-storage 1-1.1:1.0: USB Mass Storage device detected
[   14.120000] scsi host0: usb-storage 1-1.1:1.0
[   15.130000] scsi 0:0:0:0: Direct-Access     Generic  External         0205 PQ: 0 ANSI: 6
[   15.140000] sd 0:0:0:0: no of_node; not parsing pinctrl DT
[   15.140000] sd 0:0:0:0: [sda] 732566645 4096-byte logical blocks: (3.00 TB/2.72 TiB)
[   15.160000] sd 0:0:0:0: [sda] Write Protect is off
[   15.170000] sd 0:0:0:0: [sda] Mode Sense: 1f 00 10 08
[   15.170000] sd 0:0:0:0: [sda] Write cache: enabled, read cache: enabled, supports DPO and FUA
[   17.200000] mount_root: loading kmods from internal overlay
[   46.170000] usb 1-1.1: reset high-speed USB device number 3 using ehci-platform
[   69.310000] random: nonblocking pool is initialized
[  130.170000]  sda: unknown partition table
[  130.280000] sd 0:0:0:0: [sda] Attached SCSI disk
[  130.630000] jffs2: notice: (385) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[  130.660000] block: attempting to load /tmp/jffs_cfg/upper/etc/config/fstab
[  130.700000] block: extroot: unsupported filesystem btrfs, try ext4
[  131.060000] jffs2: notice: (382) jffs2_build_xattr_subsystem: complete building xattr subsystem, 0 of xdatum (0 unchecked, 0 orphan) and 0 of xref (0 dead, 0 orphan) found.
[  131.100000] mount_root: loading kmods from internal overlay
[  132.110000] block: attempting to load /tmp/jffs_cfg/upper/etc/config/fstab
[  132.140000] block: extroot: unsupported filesystem btrfs, try ext4
[  132.160000] mount_root: switching to jffs2 overlay
[  132.210000] procd: - early -
[  132.210000] procd: - watchdog -
[  133.000000] procd: - ubus -
[  134.020000] procd: - init -
[  135.450000] NET: Registered protocol family 10
[  135.510000] RPC: Registered named UNIX socket transport module.
[  135.520000] RPC: Registered udp transport module.
[  135.530000] RPC: Registered tcp transport module.
[  135.540000] RPC: Registered tcp NFSv4.1 backchannel transport module.
[  135.560000] ntfs: driver 2.1.31 [Flags: R/O MODULE].
[  135.610000] Installing knfsd (copyright (C) 1996 okir@monad.swb.de).
[  135.620000] ip6_tables: (C) 2000-2006 Netfilter Core Team
[  135.650000] fuse init (API version 7.23)
[  135.670000] Loading modules backported from Linux version v4.4-rc5-1913-gc8fdf68
[  135.680000] Backport generated by backports.git backports-20151218-0-g2f58d9d
[  135.700000] ip_tables: (C) 2000-2006 Netfilter Core Team
[  135.720000] nf_conntrack version 0.5.0 (961 buckets, 3844 max)
[  135.760000] usbcore: registered new interface driver ums-alauda
[  135.770000] usbcore: registered new interface driver ums-cypress
[  135.790000] usbcore: registered new interface driver ums-datafab
[  135.810000] usbcore: registered new interface driver ums-freecom
[  135.820000] usbcore: registered new interface driver ums-isd200
[  135.840000] usbcore: registered new interface driver ums-jumpshot
[  135.850000] usbcore: registered new interface driver ums-karma
[  135.870000] usbcore: registered new interface driver ums-sddr09
[  135.880000] usbcore: registered new interface driver ums-sddr55
[  135.900000] usbcore: registered new interface driver ums-usbat
[  135.920000] xt_time: kernel timezone is -0000
[  136.030000] PPP generic driver version 2.4.2
[  136.050000] NET: Registered protocol family 24
[  136.090000] ieee80211 phy0: rt2x00_set_rt: Info - RT chipset 5390, rev 0500 detected
[  136.110000] ieee80211 phy0: rt2x00_set_rf: Info - RF chipset 7620 detected
[  136.120000] ieee80211 phy0: Selected rate control algorithm 'minstrel_ht'
[  144.700000] BTRFS: device label extroot devid 1 transid 10 /dev/sda
[  148.890000] 8021q: adding VLAN 0 to HW filter on device eth0
[  148.910000] device eth0.1 entered promiscuous mode
[  148.920000] device eth0 entered promiscuous mode
[  148.940000] br-lan: port 1(eth0.1) entered forwarding state
[  148.960000] br-lan: port 1(eth0.1) entered forwarding state
[  150.960000] br-lan: port 1(eth0.1) entered forwarding state
[  151.790000] IPv6: ADDRCONF(NETDEV_UP): wlan0: link is not ready
[  153.210000] IPv6: ADDRCONF(NETDEV_CHANGE): wlan0: link becomes ready

```