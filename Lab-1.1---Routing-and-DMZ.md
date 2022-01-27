First thing I set up RW01: 1.I made sure that the rw01 is on the correct network which is SEC350-WAN 2. I made a new user, the command for that is adduser hasan 3.In the top right corner, click on the network button, edit network connections, wired connection to a new ip 4. I changed the IPv4 settings and input the IP address, subnet mask, and gateway that were provided to me by the school.

Configuring FW01: 1. made sure that the 3 network adapters are configured as showen -NET1: WAN -NET2: DMZ -NET3: LAN 2. I then going to want to configure the hostname, to do that input the command configure 3. and then the command set system host-name fw1-hasan, then I entered commit, save and then exit is what to change the hostname 4.To set the eth0 address do the following commands I did this for eth1 and eth2 as well 5. then I set interfaces ethernet eth0 address [address/netmask] then commit and save 6.Then I want to set a description for all interfaces, to that you once again will go into configure, next I set interfaces ethernet eth0 description SEC350-WAN, commit, save, exit 6.Set the default gateway and DNS server to SEC-350-Gateway Firewall 7.To do that after entering configure use the command, set protocols static route 0.0.0.0/0 next-hop GATEWAY, then the command set system-name-server GATEWAy, commit and save.

WEB01 1. made sure that the network adapter is set to DMZ 2. and then I Set your hostname with the command, hostnamectl set-hostname web01-hasan 3. To create a sudo user use the commands, useradd hasan, passwd hasan and finally usermod -aG wheel hasan 4.To set IP information using NMTUI, have the IPv4 Address as the DMZ address, the gateway and DNS are that of the DMZ interface on fw01, and finally I made sure that the ens192 connection is activated.



To configure rsyslog on log01 
1. I used the command firewall-cmd --permanent --add-port=514/tcp and firewall-cmd --permanent --add-port=514/udp 2. Next I went to /etc/rsyslog.conf file and uncomment the lines "#provides udp syslog receptions" and "# provides tcp syslog reception" 3. I saved and exit and to make sure the rsyslog file is listening use the command sudo netstat -tupan | grep 514


I configured rsyslog on web01 1.First I created the file /etc/rsyslog.d/sec350.conf on web01 and within this file I typed user.notice @Ip address 2.The meaning of the line above: user=syslog facility notice=syslog priority @=UDP, @@ means TCP, I only went to send UDP IP address=Remote Syslog Server 3.Then  I tested it from web01 to log01 by using the command sudo systemctl restart rsyslog then logger -t test TestFromWeb01 on web01, on log01 I used the command sudo tail /var/log/messages to see the test that was just done

Finally from RW01 I SSH --> web01 --> SSH --> log01

















