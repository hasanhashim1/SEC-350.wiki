# First, we need to remove all of the static routes that rw01 has, to do that I used the following commands:\
`sudo ip route show`\
`sudo ip route del 172.16.50.0/29 via 10.0.17.117 dev ens160`

# Now we are going to add a NAT rule to forward any traffic coming to our firewalls, I used the following commands (fw01) for it:

`set nat destination rule 10 description "HTTP->WEB01"`\
`set nat destination rule 10 destination port 80`\
`set nat destination rule 10 inbound-interface eth0`\
`set nat destination rule 10 protocol tcp`\
`set nat destination rule 10 translation address 172.16.50.3`\
`set nat destination rule 10 translation port 80`\
`commit`\
`save`

# configure the jump box for the following:

`sudo nano /etc/netplan/00-installer-config.yaml`\
  `network:`\
    `version: 2`\
    `renderer: networkd`\
    `ethernets:`\
       `ens160:`\
          `dhcp4: false`\
          `addresses: [172.16.50.4/29]`\
          `gateway4: 172.16.50.2`\
          `nameservers: `\
            `addresses: [172.16.200.11]`\

`sudo netplan apply`\
`sudo passwd champuser`\
`ip a`\
`ping 172.16.50.2`\
`curl 172.16.50.3`


# Now we need to be able to ssh form mgmt01 to any device on DMZ, to do that I used the following commands:\
`show firewall name LAN-to-DMZ `/
`set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.1-172.16.50.6`/
`commit`/
`save`

`set firewall name LAN-to-DMZ rule 30 action accept`\
`set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.1-172.16.50.6`\
`set firewall name LAN-to-DMZ rule 30 port 22`\
`set firewall name LAN-to-DMZ rule 30 protocol tcp`\
`set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11`\
`commit`\
`save`


# Poasswordless on jump:

`sudo nano. /etc/ssh/sshd_config`\
`find the PasswordAuthentication yes line and change the yes to no`

# Now we need to forward port 22 to jump\
On the fw01 box, I used the following commands:

`set nat destination rule 30 description "ssh to jump"`\
`set nat destination rule 30 destination port 22`\
`set nat destination rule 30 inbound-interface eth0`\
`set nat destination rule 30 protocol tcp`\
`set nat destination rule 30 translation address 172.16.50.4`\
`set nat destination rule 30 translation port 22`\
`commit`
`save`


# Wan to DMZ on fw01:\
`set firewall name WAN-to-DMZ rule 30 action accept`\
`set firewall name WAN-to-DMZ rule 30 description "WAN to ssh to jump"`\
`set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4`\
`set firewall name WAN-to-DMZ rule 30 destination port 22`\
`set firewall name WAN-to-DMZ rule 30 protocol tcp`\
`commit`\
`save`

On rw01 we need to remove the invalid known_hosts, to do that I used the following command:\
`sudo rm /root/.ssh/known_hosts`

# Secnding events to Graylog:
on the jump box I used the following commands:\
`cd /etc/rsyslog.d`\
`sudo nano sec350.conf`\
`auth,authpriv.*@172.16.200.10:1514;RYSYLOG_SyslogProtocol23Format`\
`sudo systemctl restart rsyslog`

# Reflection:
Now we all done!
I had some issues with firewalls but in the end, I got them right. I did not add `set nat destination rule 30 translation address 172.16.50.4` with the rest of the nat rule and that got crazy.






