# We need to access the fw-01 with MGMT
First I went to fw01, and I ran the following commands:
`set service ssh listen-address 172.16.150.2`\
`set service ssh loglevel verbose`\
`commit`\
`save`

To test that I went to mgmt01 and ran the following commands:
`ssh vyos@172.16.150.2`
and it did work just fine.

# Logging
On fw01:\
`logger -n  172.16.200.10 -P 1514 -t testfromfw01 message in a bottle`\
To test that I went to the Graylog and I checked the messages it was there.\
To set the system Syslog in fw01 I ran the following commands:

`set system syslog host 172.16.200.10`\
`set system syslog host 172.16.200.10 facility kern level debug`\
`set system syslog host 172.16.200.10 format octet-counted`\
`set system syslog host 172.16.200.10 port 1514`\
`commit`\
`save`\
`sudo systemctl restart rsyslog`


Next, I tried to ssh from rw01 to web01 and that should not work:\
`ssh root@172.16.50.3`


Now I went to fw-mgmt to add the syslog, I ran the following commands:\
`set service ssh listen-address 172.16.200.2`\
`set service ssh loglevel verbose`\
`commit`\
`save`

`delete system syslog host`\
`set system syslog host 172.16.200.10`\
`set system syslog host 172.16.200.10 facility kern level debug`\
`set system syslog host 172.16.200.10 format octet-counted`\
`set system syslog host 172.16.200.10 port 1514`\
`commit`\
`save`\
`sudo systemctl restart rsyslog`


# Management traffic
Now we can't ssh from mgmt01 to web01 and if you try that it should fail.\
So next we need to fix that ( mgmt01 to the webserver).\
TO do that I went to fw-mgmt and I added the following commands:

`set firewall name MGMT-to-DMZ rule 10 action accept`\
`set firewall name MGMT-to-DMZ rule 10 source address 172.16.200.11`\
`set firewall name MGMT-to-DMZ rule 10 destination address 172.16.50.3`\
`set firewall name MGMT-to-DMZ rule 10 destination port 22`\
`set firewall name MGMT-to-DMZ rule 10 protocol tcp`\
`commit`\
`save`

`set firewall name DMZ-to-MGMT rule 1 action accept`\
`set firewall name DMZ-to-MGMT rule 1 state established enable`\
`commit`\
`save`
 * Now I ran the following commands on fw01:
`set firewall name LAN-to-DMZ rule 20 action accept`\
`set firewall name LAN-to-DMZ rule 20 source address 172.16.200.11`\
`set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.3`\
`set firewall name LAN-to-DMZ rule 20 destination port 22`\
`set firewall name LAN-to-DMZ rule 20 protocol tcp`\
`commit`\
`save`

Now if you try to ssh again it should work.

# Network Time Protocol
Now we need to create a firewall rule WAN-DMZ on fw-mgmt, to do that I ran the following commands:


`set firewall name DMZ-to-WAN rule 10 description "update network time"`\
`set firewall name DMZ-to-WAN rule 10 action accept`\
`set firewall name DMZ-to-WAN rule 10 destination address 172.16.50.3`\
`set firewall name DMZ-to-WAN rule 10 source port 123`\
`set firewall name DMZ-to-WAN rule 10 protocol udp`\
`set firewall name WAN-to-DMZ rule 1 action accept`\
`set firewall name WAN-to-DMZ rule 1 state established enable`\
`commit`\
`save`

On fw01:
`set firewall name DMZ-to-WAN rule 10 description "update network time"`\
`set firewall name DMZ-to-WAN rule 10 action accept`\
`set firewall name DMZ-to-WAN rule 10 source address 172.16.50.3`\
`set firewall name DMZ-to-WAN rule 10 destination port 123`\
`set firewall name DMZ-to-WAN rule 10 protocol udp`\
`set firewall name WAN-to-DMZ rule 20 action accept`\
`set firewall name WAN-to-DMZ rule 20 state established enable`\
`commit `\
`save`\
`sudo systemctl restart chronyd sudo chronyc.sources`

Not everything should be working as it should.
























