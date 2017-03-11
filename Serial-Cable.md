To connect to serial port of Kimax U35WF connect UART TTL cable at:
* Black Wire GND = ground
* Green Wire TX = pin 6
* White Wire RX = pin 7

Use may use a cable with PL2303 like this one= http://s.aliexpress.com/2Q3eu2Q7
And follow this picture also =  http://postimg.org/image/l6xt09hrj

Two types of serial connection:
Port setting: 57600 8n1
screen /dev/ttyUSB0 57600
To end the session, use Ctrl-A,Shift-K.
Port setting: 9600 8n1



References:
* https://forum.openwrt.org/viewtopic.php?id=61854
* https://forum.openwrt.org/viewtopic.php?id=56056
* https://forum.openwrt.org/viewtopic.php?pid=305747#p305747
* http://qpcb.buhost.ru/?page_id=87
* https://wiki.openwrt.org/toh/hwdata/blueendless/blueendless_u25awf
* https://forum.openwrt.org/viewtopic.php?id=66908
