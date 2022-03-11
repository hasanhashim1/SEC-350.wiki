* `set firewall name DMZ-TO-LAN default-action 'drop'`
* `set firewall name DMZ-TO-LAN enable-default-log`
* `set firewall name DMZ-TO-LAN rule 10 action 'accept'`
* `set firewall name DMZ-TO-LAN rule 10 state established 'enable'`
* `set firewall name DMZ-TO-LAN rule 20 action 'accept'`
* `set firewall name DMZ-TO-LAN rule 20 description 'udp/1514 allows to log01'`
* `set firewall name DMZ-TO-LAN rule 20 destination address '172.16.200.10'`
* `set firewall name DMZ-TO-LAN rule 20 destination port '1514'`
* `set firewall name DMZ-TO-LAN rule 20 protocol 'udp'`
* `set firewall name DMZ-TO-LAN rule 30 action 'accept'`
* `set firewall name DMZ-TO-LAN rule 30 protocol 'icmp'`
* `set firewall name DMZ-TO-WAN default-action 'drop'`
* `set firewall name DMZ-TO-WAN enable-default-log`
* `set firewall name DMZ-TO-WAN rule 10 action 'accept'`
* `set firewall name DMZ-TO-WAN rule 10 state established 'enable'`
* `set firewall name DMZ-TO-WAN rule 20 action 'accept'`
* `set firewall name DMZ-TO-WAN rule 20 description 'DMZ to WAN udp/123'`
* `set firewall name DMZ-TO-WAN rule 20 destination port '123'`
* `set firewall name DMZ-TO-WAN rule 20 protocol 'udp'`
* `set firewall name DMZ-TO-WAN rule 30 action 'accept'`
* `set firewall name DMZ-TO-WAN rule 30 description 'nginx can ping WAN'`
* `set firewall name DMZ-TO-WAN rule 30 protocol 'icmp'`
* `set firewall name DMZ-TO-WAN rule 30 source address '172.16.50.5'`
* `set firewall name DMZ-to-WAN default-action 'drop'`
* `set firewall name DMZ-to-WAN enable-default-log`
* `set firewall name DMZ-to-WAN rule 1 action 'accept'`
* `set firewall name DMZ-to-WAN rule 1 state established 'enable'`
* `set firewall name DMZ-to-WAN rule 10 action 'accept'`
* `set firewall name DMZ-to-WAN rule 10 description 'Allow nginx NTP requests'`
* `set firewall name DMZ-to-WAN rule 10 destination port '123'`
* `set firewall name DMZ-to-WAN rule 10 protocol 'udp'`
* `set firewall name DMZ-to-WAN rule 10 source address '172.16.50.4'`
* `set firewall name DMZ-to-WAN rule 20 action 'accept'`
* `set firewall name DMZ-to-WAN rule 20 description 'allow nginx01 to connect to the web'`
* `set firewall name DMZ-to-WAN rule 20 source address '172.16.50.4'`
* `set firewall name LAN-TO-DMZ default-action 'drop'`
* `set firewall name LAN-TO-DMZ enable-default-log`
* `set firewall name LAN-TO-DMZ rule 10 action 'accept'`
* `set firewall name LAN-TO-DMZ rule 10 state established 'enable'`
* `set firewall name LAN-TO-DMZ rule 20 action 'accept'`
* `set firewall name LAN-TO-DMZ rule 20 description 'tcp/80 to nginx'`
* `set firewall name LAN-TO-DMZ rule 20 destination address '172.16.50.5'`
* `set firewall name LAN-TO-DMZ rule 20 destination port '80'`
* `set firewall name LAN-TO-DMZ rule 20 protocol 'tcp'`
* `set firewall name LAN-TO-DMZ rule 30 action 'accept'`
* `set firewall name LAN-TO-DMZ rule 30 description 'tcp/22'`
* `set firewall name LAN-TO-DMZ rule 30 destination port '22'`
* `set firewall name LAN-TO-DMZ rule 30 protocol 'tcp'`
* `set firewall name LAN-TO-WAN default-action 'drop'`
* `set firewall name LAN-TO-WAN enable-default-log`
* `set firewall name LAN-TO-WAN rule 1 action 'accept'`
* `set firewall name LAN-to-DMZ rule 10 action 'accept'`
* `set firewall name LAN-to-DMZ rule 10 description 'allow LAN access to nginx01'`
* `set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.4'`
* `set firewall name LAN-to-DMZ rule 10 destination port '80'`
* `set firewall name LAN-to-DMZ rule 10 protocol 'tcp'`
* `set firewall name LAN-to-DMZ rule 20 action 'accept'`
* `set firewall name LAN-to-DMZ rule 20 description 'allow MGMT access to nginx01'`
* `set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.4'`
* `set firewall name LAN-to-DMZ rule 20 destination port '22'`
* `set firewall name LAN-to-DMZ rule 20 protocol 'tcp'`
* `set firewall name LAN-to-DMZ rule 20 source address '172.16.200.11'`
* `set firewall name LAN-to-DMZ rule 30 action 'accept'`
* `set firewall name LAN-to-DMZ rule 30 description 'allow icmp from nginx to log01'`
* `set firewall name LAN-to-DMZ rule 30 destination address '172.16.50.4'`
* `set firewall name LAN-to-DMZ rule 30 protocol 'icmp'`
* `set firewall name LAN-to-DMZ rule 30 source address '172.16.200.10'`
* `set firewall name WAN-TO-DMZ default-action 'drop'`
* `set firewall name WAN-TO-DMZ enable-default-log`
* `set firewall name WAN-TO-DMZ rule 10 action 'accept'`
* `set firewall name WAN-TO-DMZ rule 10 state established 'enable'`
* `set firewall name WAN-TO-DMZ rule 20 action 'accept'`
* `set firewall name WAN-TO-DMZ rule 20 description 'WAN to nginx tcp/80'`
* `set firewall name WAN-TO-DMZ rule 20 destination address '172.16.50.5'`
* `set firewall name WAN-TO-DMZ rule 20 destination port '80'`
* `set firewall name WAN-TO-DMZ rule 20 protocol 'tcp'`
* `set firewall name WAN-TO-DMZ rule 30 action 'accept'`
* `set firewall name WAN-TO-DMZ rule 30 description 'WAN to jump tcp/22'`
* `set firewall name WAN-TO-DMZ rule 30 destination address '172.16.50.4'`
* `set firewall name WAN-TO-DMZ rule 30 destination port '22'`
* `set firewall name WAN-TO-DMZ rule 30 protocol 'tcp'`
* `set firewall name WAN-TO-LAN default-action 'drop'`
* `set firewall name WAN-TO-LAN enable-default-log`
* `set firewall name WAN-TO-LAN rule 10 action 'accept'`
* `set firewall name WAN-TO-LAN rule 10 state established 'enable'`
* `set firewall name WAN-to-DMZ default-action 'drop'`
* `set firewall name WAN-to-DMZ enable-default-log`
* `set firewall name WAN-to-DMZ rule 1 action 'accept'`
* `set firewall name WAN-to-DMZ rule 1 state established 'enable'`
* `set firewall name WAN-to-DMZ rule 10 action 'accept'`
* `set firewall name WAN-to-DMZ rule 10 description 'Allow WAN Access to nginx HTTP'`
* `set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.5'`
* `set firewall name WAN-to-DMZ rule 10 destination port '80'`
* `set firewall name WAN-to-DMZ rule 10 protocol 'tcp'`
* `set firewall name WAN-to-DMZ rule 20 action 'accept'`
* `set firewall name WAN-to-DMZ rule 20 description 'allow established connections'`
* `set firewall name WAN-to-DMZ rule 20 state established 'enable'`
* `set firewall name WAN-to-DMZ rule 30 action 'accept'`
* `set firewall name WAN-to-DMZ rule 30 description 'Allow ssh into jump'`
* `set firewall name WAN-to-DMZ rule 30 destination port '22'`
* `set firewall name WAN-to-DMZ rule 30 protocol 'tcp'`
* `set interfaces ethernet eth0 address '10.0.17.135/24'`
* `set interfaces ethernet eth0 description 'SEC350-WAN'`
* `set interfaces ethernet eth1 address '172.16.50.2/29'`
* `set interfaces ethernet eth1 description 'Hasan-DMZ'`
* `set interfaces ethernet eth2 address '172.16.150.2/24'`
* `set interfaces ethernet eth2 description 'Hasan-LAN'`
* `set nat destination rule 10 description 'HTTP->WEB01'`
* `set nat destination rule 10 destination port '80'`
* `set nat destination rule 10 inbound-interface 'eth0'`
* `set nat destination rule 10 protocol 'tcp'`
* `set nat destination rule 10 translation address '172.16.50.3'`
* `set nat destination rule 10 translation port '80'`
* `set nat destination rule 20 inbound-interface 'eth0'`
* `set nat destination rule 20 protocol 'tcp'`
* `set nat destination rule 20 translation address '172.16.50.4'`
* `set nat destination rule 20 translation port '22'`
* `set nat source rule 10 description 'NAT FROM DMZ TO WAN'`
* `set nat source rule 10 outbound-interface 'eth0'`
* `set nat source rule 10 source address '172.16.50.0/29'`
* `set nat source rule 10 translation address 'masquerade'`
* `set nat source rule 15 description 'NAT FROM DMZ to LAN'`
* `set nat source rule 15 outbound-interface 'eth0'`
* `set nat source rule 15 source address '172.16.150.0/24'`
* `set nat source rule 15 translation address 'masquerade'`
* `set nat source rule 20 description 'NAT FROM MGMT to WAN'`
* `set nat source rule 20 outbound-interface 'eth0'`
* `set nat source rule 20 source address '172.16.200.0/28'`
* `set nat source rule 20 translation address 'masquerade'`
* `set protocols rip interface eth2`
* `set protocols rip network '172.16.50.0/29'`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set service dns forwarding allow-from '172.16.50.0/29'`
* `set service dns forwarding allow-from '172.16.150.0/24'`
* `set service dns forwarding allow-from '172.16.200.0/28'`
* `set service dns forwarding listen-address '172.16.50.2'`
* `set service dns forwarding listen-address '172.16.150.2'`
* `set service dns forwarding listen-address '172.16.200.2'`
* `set service dns forwarding system`
* `set service ssh listen-address '10.0.17.135'`
* `set service ssh listen-address '172.16.150.2'`
* `set service ssh loglevel 'verbose'`
* `set system host-name 'edge01-hasan'`
* `set system name-server '10.0.17.2'`
* `set system name-server '172.16.150.3'`
* `set system syslog host 172.16.50.5 facility authpriv level 'info'`
* `set system syslog host 172.16.200.10 facility authpriv level 'info'`
* `set system syslog host 172.16.200.10 facility kern level 'debug'`
* `set system syslog host 172.16.200.10 format octet-counted`
* `set system syslog host 172.16.200.10 port '1514'`
* `set zone-policy zone DMZ from LAN firewall name 'LAN-TO-DMZ'`
* `set zone-policy zone DMZ from WAN firewall name 'WAN-TO-DMZ'`
* `set zone-policy zone DMZ interface 'eth1'`
* `set zone-policy zone LAN from DMZ firewall name 'DMZ-TO-LAN'`
* `set zone-policy zone LAN from WAN firewall name 'WAN-TO-LAN'`
* `set zone-policy zone LAN interface 'eth2'`
* `set zone-policy zone WAN from DMZ firewall name 'DMZ-TO-WAN'`
* `set zone-policy zone WAN from LAN firewall name 'LAN-TO-WAN'`
* `set zone-policy zone WAN interface 'eth0'`