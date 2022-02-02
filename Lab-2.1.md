# how to turn on ssh and secure that ssh with rsa key-based authentication.
I used the following commands for that:
1. ssh-keygen -t RSA -C "sec350"
1. scp id_rsa.pub hasan@10.0.17.135:/home/hasan/.ssh/authorized_keys

I did that for both vyos and centos, I had some difficulties but in the end, I have done it correctly.

# Address how to log authpriv messages
To do that:
first I went to log01 and then I typed the following commands:
1. wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
and then I restart rsyslog:
1. systemctl restart rsyslog
On web01:
1. logger -t SEC350 Testing web01->log01 custom rsyslog configuration
and then coming back to log01:
1. ls -lR --color /var/log/remote-syslog/
now it's time to test it:
1. cat /var/log/remote-syslog/web01-miranda/2022.02.30.SEC350.log

# changing the forwarding authentication events:
in web01 I went to the /etc/rsyslog.d/sec350.conf to edit it.
in there I added a line in it to forward to our log01 system:
1. authpriv.* @172.16.50.5
