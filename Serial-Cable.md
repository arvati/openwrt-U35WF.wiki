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
ipaddr=10.10.10.123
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

References:
* https://forum.openwrt.org/viewtopic.php?id=61854
* https://forum.openwrt.org/viewtopic.php?id=56056
* https://forum.openwrt.org/viewtopic.php?pid=305747#p305747
* http://qpcb.buhost.ru/?page_id=87
* https://wiki.openwrt.org/toh/hwdata/blueendless/blueendless_u25awf
* https://forum.openwrt.org/viewtopic.php?id=66908
