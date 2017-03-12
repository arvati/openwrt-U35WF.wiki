cat /etc/config/network
```bash
config interface 'loopback'
	option ifname 'lo'
	option proto 'static'
	option ipaddr '127.0.0.1'
	option netmask '255.0.0.0'
config globals 'globals'
	option ula_prefix 'fd4f:79e6:b44c::/48'
config interface 'lan'
	option ifname 'eth0.1'
	option force_link '1'
	option macaddr '20:0a:8e:db:7a:ac'
	option type 'bridge'
        #option proto 'dhcp'
        option proto 'static'
        option ipaddr '192.168.1.14'
        option netmask '255.255.255.0'
        option ip6assign '60'
        option dns 192.168.1.1
        option gateway 192.168.1.1
config interface 'service'
        option proto 'static'
        option ipaddr '192.168.169.1'
        option netmask '255.255.255.0'
config interface 'lan6'
        option proto 'dhcpv6'
        option ifname '@lan'
        option reqprefix no
config switch
	option name 'switch0'
	option reset '1'
	option enable_vlan '1'
config switch_vlan
	option device 'switch0'
	option vlan '1'
	option ports '0 1 2 3 4 6t'
```

cat /etc/config/dhcp
```bash
config dnsmasq
	option domainneeded '1'
	option boguspriv '1'
	option filterwin2k '0'
	option localise_queries '1'
	option rebind_protection '1'
	option rebind_localhost '1'
	option local '/lan/'
	option domain 'lan'
	option expandhosts '1'
	option nonegcache '0'
	option authoritative '1'
	option readethers '1'
	option leasefile '/tmp/dhcp.leases'
	option resolvfile '/tmp/resolv.conf.auto'
	option localservice '1'
config dhcp 'lan'
  option interface 'lan'
  option ignore '1'
  option start '100'
  option limit '150'
  option leasetime '12h'
  option dhcpv6 'disabled'
  option ra 'disabled'
config dhcp 'service'
  option interface 'service'
  option start '10'
  option limit '15'
  option leasetime '1h'
  option dhcpv6 'disabled'
  option ra 'disabled'
  option ignore '0'
config odhcpd 'odhcpd'
	option maindhcp '0'
	option leasefile '/tmp/hosts/odhcpd'
	option leasetrigger '/usr/sbin/odhcpd-update'
```

cat /etc/config/wireless
```bash
config wifi-device  radio0
	option type     mac80211
	option channel  11
	option hwmode	11g
	option path	'10180000.wmac'
	option channel 1
	option htmode HT40
	option country '00'
	option txpower '17'
	option distance '30'
config wifi-iface
	option device radio0
	option network lan
	option ssid 'casa'
	option mode 'sta'
	option wds '1'
	#option bssid '90:F6:52:D4:F2:50'
	option bssid '90:F6:52:57:57:F0'
	option encryption 'psk-mixed+tkip+ccmp'
	option disabled '0'
	option key 'wifipassword'
config wifi-iface
	option device radio0
	option network lan
	option ssid 'casa'
	option mode 'ap'
	option wds '0'
	option encryption 'psk-mixed+tkip+ccmp'
	option hidden '1'
	option key 'wifipassword'
config wifi-iface
	option device radio0
	option network service
	option mode ap
	option ssid kimax-u35wf
	option encryption none
	option isolate 1
	option hidden '0'
```

cat /etc/config/uhttpd
```bash
config uhttpd 'main'
	list listen_http '0.0.0.0:80'
	list listen_http '[::]:80'
	list listen_https '0.0.0.0:443'
	list listen_https '[::]:443'
	option redirect_https '1'
	option home '/www'
	option rfc1918_filter '1'
	option max_requests '3'
	option max_connections '100'
	option cert '/etc/uhttpd.crt'
	option key '/etc/uhttpd.key'
	option cgi_prefix '/cgi-bin'
	option script_timeout '60'
	option network_timeout '30'
	option http_keepalive '20'
	option tcp_keepalive '1'
	option ubus_prefix '/ubus'
config cert 'px5g'
	option days '730'
	option bits '1024'
	option country 'BR'
	option state 'Sao Paulo'
	option location 'Sao Jose do Rio Preto'
	option commonname 'OpenWrt'
```

cat /etc/config/fstab
```bash
config 'global'
	option	anon_swap	'0'
	option	anon_mount	'0'
	option	auto_swap	'1'
	option	auto_mount	'1'
	option	delay_root	'5'
	option	check_fs	'0'
```

cat /etc/config/firewall
```bash
config defaults
	option syn_flood	1
	option input		ACCEPT
	option output		ACCEPT
	option forward		REJECT
	option disable_ipv6	1
        option drop_invalid '1'
config zone
	option name		lan
	list   network		'lan'
        list network 'lan6'
	option input		ACCEPT
	option output		ACCEPT
	option forward		ACCEPT
# include a file with users custom iptables rules
config include
	option path /etc/firewall.user
config zone
        option name 'service'
        list network 'service'
        option forward 'REJECT'
        option family 'ipv4'
        list masq_dest '192.168.8.1/255.255.255.255'
        option input 'REJECT'
        option output 'ACCEPT'
config rule
        option src 'service'
        option src_port '67-68'
        option dest_port '67-68'
        option proto 'udp'
        option target 'ACCEPT'
        option name 'Allow DHCP request'
config rule
        option name 'Allow Ping'
        option src 'service'
        option proto 'icmp'
        option icmp_type 'echo-request'
        option target 'ACCEPT'
config rule
        option name 'Allow IGMP'
        option src 'service'
        option proto 'igmp'
        option target 'ACCEPT'
config rule                                         
        option src 'service'    
        option dest_port '53'                       
        option proto 'tcpudp' 
        option target 'ACCEPT'         
        option name 'Allow DNS Queries'
config rule                                    
        option enabled '1'    
        option target 'ACCEPT'                  
        option name 'Allow SSH'
        option proto 'tcp'     
        option dest_port '22'
        option src 'service'                       
config rule                     
        option src 'service'            
        option name 'Allow service -> http LAN'
        option proto 'tcp'              
        option dest_port '80'   
        option target 'ACCEPT'       
config rule                                    
        option target 'ACCEPT'
        option src 'service'           
        option name 'Allow service -> https LAN'
        option proto 'tcp'             
        option dest_port '443'              
config rule                   
        option src 'service'                    
        option name 'Deny service -> Other LAN'
        option proto 'all'    
        option target 'DROP'  
        option dest '*' 
```

cat /etc/config/system
```bash
config system
    option hostname 'kimax-u35wf'
    option zonename 'America/Sao Paulo'
    option timezone 'BRT3BRST,M10.3.0/0,M2.3.0/0'
config timeserver 'ntp'
 list server 'c.st1.ntp.br'
 list server 'b.st1.ntp.br'
 list server 'd.st1.ntp.br'
 list server 'a.ntp.br'
 list server 'a.st1.ntp.br'
 list server 'gps.ntp.br'
 list server 'b.ntp.br'
 list server 'c.ntp.br'
 option enabled '1'
 option enable_server '0'
config led 'led_wifi_led'
	option name 'wifi'
	option sysfs 'u35wf:red:wifi'
	option dev 'wlan0'
	option trigger 'netdev'
	option mode 'link tx rx'
config led 'led_eth'
	option name 'eth'
	option sysfs 'u35wf:green:lan'
	option dev 'eth0'
	option trigger 'netdev'
	option mode 'link tx rx'
```

