# Time
First, we need to fix the time on the server on mgmt01, to do that I used the following commands:

`w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org`\
`net stop w32time`\
`net start w32time`\
`w32tm /resync`\
`w32tm /query /source`

# Creating my domain (hasan.local)
* on mgmt01, I went to server manager,  and I slected add roles and features
* Before you begin: next
* installation type: role based
* server selection: mgmt01
* server roles: Active Directory Domain Sevices, DNS
* go with the reset of the settings and finish the install

* after install finishes, click the flag, and click promote this server to a domain controller
* Deployment Configuration: 
* Select Add a new forest
* Domain: Hasan.local
* Domain Controller Options: Password=Password
* go with the reset settings and finish the install
* after mgmt01 reloads open powershell.
* For thesting I typed:
* whoami
* hostname

Now we need to create Lan to mgmt firewall rule to allow 150.50 to 150.100, for that I used the fowlling commands:\
`set firewall name LAN-to-MGMT rule 20 action accept`\
`set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.11`\
`set firewall name LAN-to-MGMT rule 20 source address 172.16.150.50-172.16.150.100 `

`set firewall name MGMT-to-LAN rule 10 action accept`\
`set firewall name MGMT-to-LAN rule 10 state established enable`\
`commit`\
`save`

No we need to add the devices into the server in mgmgt01:

`First I went to mgmt01, server manager, DNS section, right click on MGMT01-HASAN, select DNS manager, right click reverse lookup zone, select new zone`
`New Zone Wizard`\
`Network ID = LAN=172.16.150, MGMT-172.16.200, DMZ=172.16.50`\
`TO add A records, select hasan.local on Forward Lookup Zones,  right. click, select new A record, select add accompanying PTR record`\
`web01: Name: web01-hasan, IP Addr: 172.16.50.3`\
`fw01: Name: fw01-hasan, IP Addr: 172.16.150.2`\
`fw01: Name: fw01-hasan, IP Addr: 172.16.50.2`\
`fw-mgmt: Name: fw-mgmt-hasan, IP Addr: 172.16.200.2`\
`fw-mgmt: Name: fw-mgmt-hasan, IP Addr: 172.16.150.3`\
`mgmt01 should be alread there`\
`wks01: Name: wks01-hasan, IP Addr: 172.16.150.50`\
`log01: Name: log01-hasan, IP Addr: 172.16.200.10`


Now it's time to join wks01 to our new domain:
`I went to the network settings:`\
`change adapter options`\
`ethernet0`\
`select properties`\
`double click Internet Protocol Version 4. (IPv4)`\
`Change the prefered DNS server to 172.16.200.11`

# Event Logs on graylog:

`On mgmt01, open chrome, type hasan-log01:9000.`/
`In graylog, In the up meanu I went system, inputs, beats, launch new inputs`\
`title:winlogbeat `

Now we need to to create token and save some where als:\
On mgmt01 I opened powershell and I used the following commands:\
`mkdir C:\SEC350`\
`cd C:\SEC350`\
`wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe`\
`./sidecar.exe /S -SERVERURL=http://log01-hasan:9000/api -APITOKEN=yourapitoken`\
`cd 'C:\Program Files\Graylog\sidecar\'`\
`./graylog-sidecar.exe -service install`\
`./graylog-sidecar.exe -service start`

Now we need to add firewall on log01 to allow 5044/tcp on it, to do that I used the follwing commands: 

`sudo firewall-cmd --zone=public --add-port=5044/tcp --permanent`\
`sudo firewall-cmd --reload`

next:
Sidecar wizard/
file explore, this pc, local disk, sec350, sidecar/
and I Changed URL to the wizard http://log01-sarah.sarah.local:9000/api
and paste api token into section/
Instal

# Reflection
* What went right and what went wrong for you in this lab?
I had hard time with firewall mangment and it was really bad and I spend a lot time working on that lab. I did not have any problems with ADDS/DNS all works fine.









