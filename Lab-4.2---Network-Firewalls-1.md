**# FW01**
The first is to make the zone-strategy zones. It's critical to consider these zones and the accompanying firewall zone-strategies as one-way things. The commands I used are:
1. set zone-policy zone WAN interface eth0
1. set zone-policy zone DMZ interface eth1
1. set zone-policy zone LAN interface eth2
1. commit
1. save

and then
1. set firewall name WAN-to-DMZ default-action drop
1. set firewall name WAN-to-DMZ enable-default-log
1. set firewall name DMZ-to-WAN default-action drop
1. set firewall name DMZ-to-WAN enable-default-log
1. set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
1. set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
1. commit
1. save

and then

1. set firewall name WAN-to-DMZ rule 10 action accept
1. set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
1. set firewall name WAN-to-DMZ rule 10 destination port 80
1. set firewall name WAN-to-DMZ rule 10 protocol tcp
1. set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
1. commit
1. save

and then 
 * set firewall name DMZ-to-LAN default-action drop
*  set firewall name DMZ-to-LAN enable-default-log
*  set firewall name LAN-to-DMZ default-action drop
*  set firewall name LAN-to-DMZ enable-default-log
*  set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
*  set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
*  commit
*  save

and then 

 set firewall name DMZ-to-LAN rule 10 action accept
 set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
 set firewall name DMZ-to-LAN rule 10 destination port 514
 set firewall name DMZ-to-LAN rule 10 protocol udp
 set firewall name DMZ-to-LAN rule 10 description "Allow log messages from DMZ to Log01"
 commit
 save

and then 

1.  set firewall name LAN-to-DMZ rule 10 action accept
1.  set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
1.  set firewall name LAN-to-DMZ rule 10 destination port 80
1.  set firewall name LAN-to-DMZ rule 10 protocol tcp
1.  set firewall name LAN-to-DMZ rule 10 description "Allow LAN Access to Web01 HTTP"
1.  set firewall name DMZ-to-LAN rule 1 action accept
1.  set firewall name DMZ-to-LAN rule 1 state established enable
1.  commit
1.  save

and then 
1.  set firewall name LAN-to-WAN default-action drop
1.  set firewall name LAN-to-WAN enable-default-log
1.  set firewall name WAN-to-LAN default-action drop
1.  set firewall name WAN-to-LAN enable-default-log
1.  set zone-policy zone WAN from LAN firewall name LAN-to-WAN
1.  set zone-policy zone LAN from WAN firewall name WAN-to-LAN
1.  set firewall name LAN-to-WAN rule 1 action accept
1.  set firewall name WAN-to-LAN rule 1 action accept
1.  set firewall name WAN-to-LAN rule 1 state established enable
1. commit
1. save

# FW-MGMT
1.  set zone-policy zone LAN interface eth0
1.  set zone-policy zone MGMT interface eth1
1.  set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
1.  set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
1.  set firewall name LAN-to-MGMT rule 10 action accept
1.  set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
1.  set firewall name LAN-to-MGMT rule 10 destination port 514
1.  set firewall name LAN-to-MGMT rule 10 protocol udp
1.  set firewall name LAN-to-MGMT rule 10 description "Log messages from LAN to Log01"
1.  set firewall name LAN-to-MGMT rule 20 action accept
1.  set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
1.  set firewall name LAN-to-MGMT rule 20 protocol icmp
1.  set firewall name LAN-to-MGMT rule 1 action accept
1.  set firewall name LAN-to-MGMT rule 1 state established enable
1.  commit
1.  save

and then

1. set firewall name MGMT-to-LAN default-action drop
1.  set firewall name MGMT-to-LAN enable-default-log
1.  set firewall name MGMT-to-LAN rule 1 action accept
1.  commit
1.  save










